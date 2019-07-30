#### No internet (or disconnect) when executing the `openvswitch`/`neutron` role

During the course of provisioning the IP addresses on the interfaces will move to the OVS bridges created by Neutron; this causes remote connections to terminate. Try running the initial run in a `tmux` or `screen` session (or via an IPMI console.) If there are still issues:

    - Ensure the physical interface is added as a port on `br-ex` using `ovs-vsctl show`. This should be performed during the application of the `openvswitch`. If not, to manually add, try doing `docker exec openvswitch_db ovs-vsctl add-port br-ex <public_interface>`
    - Modify `/etc/sysconfig/network-script/ifcfg-<public_interface>` to make this persist on boot.

#### Serial console doesn't work.

Check if those serial console bitrate match with each other: Serial-Over-LAN (BMC), OS setting, and Ironic's configuration.

#### Horizon displays “No valid host was found” error

This can happen for _many_ reasons. Check a few things:

    - Are there errors in the `/var/log/ironic/ironic-conductor.log`?
    - Is the node in maintenance mode? (It must be set to the "available" status for Nova to consider it.)
    - Does the node have enough space on the file system? It must have more than the space defined in the `baremetal` Nova flavor (we set this to a low value on purpose; 20Gb).

#### Drucut refuse to continue because PXE sets both static IP and DHCP(BOOTIF) when booting deploy ramdisk

This looks like this:

    ```
    dracut: FATAL: For argument 'ip=10.20.30.9:10.20.30.254:10.20.30.254:255.255.255.0'
    Sorry, setting client-ip does not make sense for 'dhcp'           
    dracut: Refusing to continue
    ```

    - Modify `/usr/lib/python2.7/site-packages/ironic/drivers/modules/pxe_config.template`; modify line 6 (`ipappend 3`) to `ipappend 2` ([reference](https://www.syslinux.org/wiki/index.php?title=SYSLINUX#SYSAPPEND_bitmask)).

#### Can't connect to Docker containers over published ports

If iptables rules are flushed while the Docker daemon is running, several chains required by Docker to function are wiped out. This can cause problems where containers do not have external connectivity or cannot restart. This seems to only affect containers running on their own network (not using `--net=host`).

If you are able to restart the Docker daemon safely, a `systemctl restart docker` should do the trick. However, this will stop all containers on the machine and that's often not what we want to do. Another solution is to re-add some Docker iptables chains manually:

```
iptables -N DOCKER
iptables -N DOCKER-ISOLATION-STAGE-1
iptables -N DOCKER-ISOLATION-STAGE-2
iptables -t nat -N DOCKER
```