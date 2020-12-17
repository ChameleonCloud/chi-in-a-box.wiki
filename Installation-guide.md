### Assumptions

  - This will be an all-in-one installation. All services and endpoints will reside on one node, called the _controller node_. This node will not be reservable by users. The controller node should:
    - be provisioned with a fresh install of CentOS 8 or Ubuntu 18.04 (Bionic) or 20.04 (Focal).
    - have an FQDN (`hostname`) configured that resolves to the desired Public/API address.
    - have SSH access to the switch or switches connecting the compute nodes, for multi-tenant networking
    - provide at least two network interfaces. 10GbE is recommended.
      - **eno1**: Private (Rabbitmq, MariaDB, OpenStack internals, Neutron, IPMI)
      - **eno2**: Public (OpenStack APIs via HTTPS proxy, Horizon, Neutron external bridge)
    - have a private IP address assigned on e.g. `eno1`
  - Switches have been configured with appropriate VLAN settings (trunking of VLAN ranges)
  - Reservable nodes have IPMI-capable out of band (OOB) baseboard management controller (BMC). E.g. Dell iDRAC
  - At least 2 free IPv4 addresses are available on the control subnet (the same subnet the existing private IP for the controller node is on.)
  - At least 2 free IPv4 addresses are available on the public subnet. In practice, many more are desired, as you will want users to be able to remotely connect to their nodes via Floating IPs, which are tied to a specific node.

## Step-by-step

The following steps assume an installation on a clean CentOS 8 machine, preferably with a private IP network address assigned (i.e. the way OpenStack is often set up.) You can choose to run the Ansible deployment from the same node that you are installing Chameleon to, or you can run it from a dedicated deployment node somewhere else. The deployment node requires Ansible and some other Python libraries; these will be installed for you automatically inside a virtualenv directory relative to the chi-in-a-box repo.

> **Note**: it should be possible to install using Ubuntu 18.04 or 20.04 as well, but that is not actively tested by the Chameleon operations team at this time. If you try this, please report any issues to this repo so we can have a look! 🙇🏻 

### 1. Set up host environment

A few base dependencies are needed to get going, namely [jq](https://stedolan.github.io/jq/), Git, Python and pip, and the [virtualenv](https://packaging.python.org/key_projects/#virtualenv) package.

```shell
dnf install -y epel-release
dnf install -y jq git python3 python3-pip
```

If you plan to run the provisioning tools as a non-root user, you will need to allow access to Docker in some way. One easy way is to add the user to the `docker` group, though this effectively gives the user root access anyways. `sudoers` hacking is possible, though unsupported. You may simply need to allow `sudo` access and run all the following `./cc-ansible` commands via `sudo`.

```shell
sudo usermod -a -G docker $USER
```

### 2. Initialize site configuration

1. Initialize your [site configuration](./The-site-configuration) with `./cc-ansible init`. This will by default place the site configuration in `./site-config`. You can specify a different location with `--site <path>`.

2. Set the `CC_ANSIBLE_SITE` env var to point to this site configuration path, for convenience. This will set a default for the `--site` parameter when running `cc-ansible` in the rest of the steps. Example:

```
# Consider adding this to your deploy user's login script
export CC_ANSIBLE_SITE=/opt/config
```

3. Edit the [Ansible inventory](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html) in the `inventory` folder of your site configuration folder to include the hostname of the node you are installing to. (If you used `./cc-ansible init` this may have been done automatically for you.)

4. Update the "[host_vars](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html#organizing-host-and-group-variables)" file for your host to include the correct names of the network interfaces you want to use. One interface should logically be connected to a private network; the other to the public Internet. Typically `eno1` is the former and `eno2` is the latter, but you can also set up dedicated devices for this. Example:

```yaml
# for host with hostname "chihost"
# file: inventory/host_vars/chihost.yml
---
network_interface: eno1
kolla_external_vip_interface: eno2
```

5. Install a TLS certificate chain. This will be used by HAProxy to serve traffic on Chameleon/OpenStack APIs over HTTPS. An HAProxy PEM file is a concatenation of the certificate, any intermediate certificates in the chain, and then the private key:

```shell
cat certificate.crt intermediates.pem private.key > /etc/kolla/certificates/haproxy.pem
```

### 3. Bootstrap nodes

Bootstrap your controller node with `./cc-ansible bootstrap-servers`. This will install Docker on your target node and put SELinux into permissive mode (currently [Kolla containers do not have working SELinux profiles.](https://bugs.launchpad.net/kolla-ansible/+bug/1797277)).

### 4. Pull container images

All Chameleon services are packaged as Docker containers and they need to be downloaded to your host machine(s) as a first step. This will take a while depending on your connection.

```shell
./cc-ansible pull
```

> **Note**: the Chameleon Docker registry requires authentication. You can use any existing Chameleon account for this. Set the `docker_registry_username` to your Chameleon username and add your password as `docker_registry_password` by editing the passwords file with `./cc-ansible edit_passwords`

### 5. Deploy container images

Once the images are pulled, you can run the "deploy" phase, which sets up all the configuration for all the services and deploys them piece by piece.

```shell
./cc-ansible deploy
```

> **Note**: if you encounter errors and need to re-run the deploy step, which is expensive, you can skip parts you know have already succeeded. You can watch the Ansible output to see which "role" (service) it is updating. If you know a certain role has completed successfully, you can try skipping it on the next run with the `--skip-tags` option, e.g. `--skip-tags keystone,nova` to skip the Keystone and Nova provisioning.

### 6. Run post-deployment configuration

Once the deployment is complete, there should be a more or less functional OpenStack deployment that you can log in to. However, much of the bare metal functionality will not work, as there are a few special entities necessary, namely:

 - A provisioning network on its own VLAN, which Ironic must know about
 - Access on that VLAN to the Ironic TFTP server
 - A "baremetal" Nova flavor that is used to allow users to schedule bare metal deployments
 - Ironic deploy images available in Glance that hold the deployment ramdisk/kernel
 - A special "freepool" Nova aggregate used by Blazar to manage node reservations

All of these will be provisioned by running the post-deploy script:

```shell
./cc-ansible post-deploy
```

### 7. Enroll bare metal nodes

To enroll your nodes, we have provided an enrollment script you can run against a configuration of nodes. To use this, first prepare some information about your nodes. You will need to pick a name for the node, know its (existing) IPMI address on the network (and be able to connect to this from the controller node already), its (existing) IPMI password, the MAC address for its NIC, the name of the switch it is connected to (which you have defined in `switch_configs` in your `globals.yml` file), and which switch port it is connected to. An example is:

```
[node01]
ipmi_username = root
ipmi_password = hopefully_not_default
ipmi_address = 10.10.10.1
# Optional, defaults to this value.
ipmi_port = 623
# Arbitrary terminal port; this is used to plumb a socat process to allow
# reading and writing to a virtual console. It is just important that it does
# not conflict with another node or host process.
ipmi_terminal_port = 30133
[node01.ports.eno1]
switch_name = LeafSwitch01
switch_port_id = Te 1/10/1
mac_address = 00:00:de:ad:be:ef

# .. repeat for more nodes.
```

Once you have this file (let's call it `nodes.conf`), you can kick off the bootstrap script:

```shell
chameleon node enroll --node-conf nodes.conf
```

This script will enroll each node into Ironic and register its network port(s) (so Neutron can hook it up to networks later), as well as add the node to Blazar to make it reservable.

Once all of this has completed successfully, you should have a working setup capable of performing baremetal provisioning.

> **Note**: This enrollment script is designed to be run multiple times in case you encounter failures; it should be safe to re-run.