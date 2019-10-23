### Assumptions

  - This will be an all-in-one installation. All services and endpoints will reside on one node, called the _controller node_. This node will not be reservable by users. The controller node should:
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

The following steps assume an installation on a clean CentOS 7 machine, preferably with a private IP network address assigned (i.e. the way OpenStack is often set up.) You can choose to run the Ansible deployment from the same node that you are installing Chameleon to, or you can run it from a dedicated deployment node somewhere else. The deployment node requires Ansible and some other Python libraries; these will be installed for you automatically inside a virtualenv directory relative to the chi-in-a-box repo.

1. Initialize your [site configuration](./The-site-configuration) with `./cc-ansible init`. This will by default place the site configuration in `./site-config`. You can specify a different location with `--site <path>`.

2. Set the `CC_ANSIBLE_SITE` env var to point to this _site configuration_ path, for convenience. This will set a default for the `--site` parameter when running `cc-ansible` in the rest of the steps. Example:

```
# Consider adding this to your deploy user's login script
export CC_ANSIBLE_SITE=/opt/config
```

3. Edit the `hosts` [Ansible inventory](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html) in your site configuration folder to include a hostname for the node you are installing to. (If you used `./cc-ansible init` this may have been done automatically for you.)

```shell
# Enter hostname of your target node
target=yourhost
# Replace references in hosts inventory
sed -i.bak "s/node1/$target/g" hosts
# Replace host_vars
mv host_vars/{node1,$target}
```

4. Update your `host_vars` file to include the correct names of the network interfaces you want to use. One interface should logically be connected to a private network; the other to the public Internet. Typically `em1` is the former and `em2` is the latter, but you can also set up dedicated devices for this.

5. Bootstrap your controller node with `./cc-ansible bootstrap-servers`. This will install Docker on your target node and put SELinux into permissive mode (currently [Kolla containers do not have working SELinux profiles.](https://bugs.launchpad.net/kolla-ansible/+bug/1797277))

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