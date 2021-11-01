It is possible to configure CHI-in-a-Box to support bare metal provisioning on both x86- and ARM-based bare metal hardware. There are a few steps, namely configuring support for iPXE, which when combined with UEFI boot can provide different EFI images to the pre-boot environment depending on the target host architecture.

The following assumes your Site Configuration is stored at `$site_config`.

## Configuration changes

**`$site_config/defaults.yml`**:
```yaml
# When set to 'yes', a new ipxe server container is deployed on the 
# Ironic conductor node(s).
enable_ironic_ipxe: yes
```

You must additionally provide a custom ironic.conf file that enables the iPXE plugin:

**`$site_config/node_custom_config/ironic.conf`**:
```ini
[DEFAULT]
enabled_boot_interfaces = ipxe,pxe

[pxe]
ipxe_bootfile_name_by_arch = aarch64:aarch64/snponly.efi
```

## Apply changes

```shell
./cc-ansible --site $site_config upgrade --tags ironic
```

## Post-config

Copy the iPXE binary from the latest CHI-in-a-Box releases.

```shell
tar xf $ipxe_tarball aarch64/snponly.efi
docker cp aarch64/. ironic_conductor/tftpboot/aarch64/
```