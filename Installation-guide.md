### Assumptions

  - This will be an all-in-one installation. All services and endpoints will reside on one node. This node will not be reservable by users. The controller node should:
    - be provisioned with a fresh install of CentOS 7
    - have an FQDN (`hostname`) configured that resolves to the desired Public/API address.
    - have SSH access to the switch or switches connecting the compute nodes, for multi-tenant networking
    - provide at least two network interfaces. 10GbE is recommended.
      - **em1**: Private (Rabbitmq, MariaDB, OpenStack internals, Neutron, IPMI)
      - **em2**: Public (OpenStack APIs via HTTPS proxy, Horizon, Neutron external bridge)
    - have a private IP address assigned on e.g. `em1`
  - Switches have been configured with appropriate VLAN settings (trunking of VLAN ranges)
  - Reservable nodes have IPMI-capable out of band (OOB) baseboard management controller (BMC). E.g. Dell iDRAC
  - At least 2 free IPv4 addresses are available on the control subnet (the same subnet the existing private IP for the controller node is on.)
  - At least 2 free IPv4 addresses are available on the public subnet. In practice, many more are desired, as you will want users to be able to remotely connect to their nodes via Floating IPs, which are tied to a specific node.

## Step-by-step

The following steps assume an installation on a clean CentOS 7 machine, preferably with a private IP network address assigned (i.e. the way OpenStack is often set up.)

1. Install puppet and r10k:

  ```shell
  yum install epel-release -y
  yum install centos-release-openstack-ocata.noarch -y
  yum install crudini git puppet puppet-server -y
  yum update selinux-* nss curl libcurl -y
  systemctl enable puppetmaster
  systemctl start puppetmaster
  gem install --no-rdoc --no-ri r10k -v 2.6.4
  ```

2. Determine your private ip address and fqdn:

  ```shell
  PRIVATE_IP=$(facter ipaddress)
  FQDN=$(facter fqdn)
  ```

3. Add your private ip to `/etc/hosts` with the alias 'puppet'. One way to do this is:

  ```shell
  echo "$(facter ipaddress) puppet" >> /etc/hosts
  ```

4. Copy `manifest/settings.pp.example` to `manifests/settings.pp`. At minimum you'll need to specify the public and private network subnets for your controller node.

5. Run `gensettings` script to (re-)populate `manifests/settings.pp` with randomized secrets.

6. Use r10k to download puppet modules:

  ```shell
  r10k puppetfile install --puppetfile Puppetfile -v info
  ```

7. Run puppet agent via the `./puppet` wrapper script to install and configure the infrastructure pieces:

  ```shell
  ./puppet agent --test
  ```

### Node enrollment

To enroll your nodes, we have provided a bootstrap script you can run against a configuration of nodes. To use this, first prepare some information about your nodes. You will need to pick a name for the node, know its (existing) IPMI address on the network (and be able to connect to this from the controller node already), its (existing) IPMI password, the MAC address for its NIC, the name of the switch it is connected to (which you have defined in `$neutron_ngs_switches` in your `settings.pp` file), and which switch port it is connected to. An example is:

```
[node01]
ipmi_username = root
ipmi_password = hopefully_not_default
ipmi_address = 10.10.10.1
ipmi_port = 623 # Optional, defaults to this value.
# Arbitrary terminal port; this is used to plumb a socat process to allow
# reading and writing to a virtual console. It is just important that it does
# not conflict with another node or host process.
ipmi_terminal_port = 30133
switch_name = LeafSwitch01
switch_port_id = Te 1/10/1
mac_address = 00:00:de:ad:be:ef

# .. repeat for more nodes.
```

Once you have this file (let's call it `nodes.conf`), you can kick off the bootstrap script:

```shell
./scripts/bootstrap.sh nodes.conf
```

This script will do many things, namely:

  * Perform sanity checks that your environment is set up properly
  * Download kernel and ramdisk images and add them to Glance (used for Ironic provisioning)
  * Create a `baremetal` Nova flavor used for baremetal provisioning with Ironic
  * Create a `freepool` Nova aggregate for use by the Blazar reservation system
  * Enroll each node into Ironic and register its network port (so Neutron can hook it up to networks later)
  * Add the node to Blazar to make it reservable
  * Download Chameleon base images and add to your local Glance registry.

Once all of this has completed successfully, you should have a working setup capable of performing baremetal provisioning.

This bootstrap script is designed to be run multiple times in case you encounter failures; it should be safe to re-run.