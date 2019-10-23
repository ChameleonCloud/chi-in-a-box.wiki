Every CHI-in-a-Box deployment is highly configurable, though many settings are defaulted to what Chameleon considers the most useful or likely scenario. Some configuration values like hostnames or private IP addresses do not have defaults and must be specified by the operator. These settings are specified as part of a _site configuration_, which is a folder containing a few important files:

- an [Ansible inventory](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html)
- an [Ansible Vault](https://docs.ansible.com/ansible/latest/user_guide/vault.html) password file
- an (encrypted) [passwords](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html#kolla-passwords) YAML file
- a [globals](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html#kolla-globals-yml) YAML file, used to configure most settings
- an (optional) post-deploy YAML file, which is an Ansible playbook that can be run after normal post-deploy steps via `cc-ansible post-deploy`. This is a useful place to put additional settings that need to be invoked via Ansible, such as setting up tagged VLAN interfaces or custom firewall rules.

An example configuration is located in the CHI-in-a-Box repo at `./site-config.example`.