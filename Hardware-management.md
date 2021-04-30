Chameleon sites can support a wide variety of hardware. Here's how to manage each type for a given site.

## Bare metal

Bare metal nodes can be registered via Doni, the registration and inventory service. Doni is enabled by default for all CHI-in-a-Box sites since 2021/04; if you have a pre-existing deployment, you can deploy Doni by checking out the latest version of CHI-in-a-Box and deploying it manually:

```shell
./cc-ansible pull --tags doni && ./cc-ansible deploy --tags doni
```

The client, python-doniclient, integrates with the openstack commandline interface.
Some commands must be run as an admin user, due to the possibility of exposing sensitive information.

```shell-session
# List all enrolled hardware
openstack hardware list --max-width=120
+------+-------------------------------+---------------+-------------------------------+-------------------------------+
| name | project_id                    | hardware_type | properties                    | uuid                          |
+------+-------------------------------+---------------+-------------------------------+-------------------------------+
| c14  | b735ed5531514429af940ab12cb1c | baremetal     | {'baremetal_driver': 'ipmi',  | d168805d-5aff-4ac6-a881-31fac |
|      | 51b                           |               | 'baremetal_resource_class':   | 6be1912                       |
|      |                               |               | 'baremetal', 'ipmi_password': |                               |
|      |                               |               | '************',               |                               |
|      |                               |               | 'ipmi_terminal_port': 30114,  |                               |
|      |                               |               | 'ipmi_username': 'root',      |                               |
|      |                               |               | 'management_address':         |                               |
|      |                               |               | '172.29.0.114'}               |                               |
| c01  | b735ed5531514429af940ab12cb1c | baremetal     | {'baremetal_driver': 'ipmi',  | 1aaeeb0d-3c49-4921-9c24-d7b9f |
|      | 51b                           |               | 'baremetal_resource_class':   | 5bc2022                       |
|      |                               |               | 'baremetal', 'ipmi_password': |                               |
|      |                               |               | '************',               |                               |
|      |                               |               | 'ipmi_terminal_port':         |                               |
|      |                               |               | '30101', 'ipmi_username':     |                               |
|      |                               |               | 'root', 'management_address': |                               |
|      |                               |               | '172.29.0.101'}               |                               |
+------+-------------------------------+---------------+-------------------------------+-------------------------------+
```

### Enrolling a bare metal node

You can enroll a bare metal hardware item by POSTing to the enroll endpoint with a JSON payload describing the hardware.
Enrolling the hardware will (1) configure the hardware for bare metal provisioning in the Ironic provisioning system and (2) make the node reservable by users in the Blazar reservation system.

```shell
openstack hardware create \
--name node01 --hardware_type baremetal --mgmt_addr $IPMI_ADDRESS \
--ipmi_username $IPMI_USERNAME --ipmi_password $IPMI_PASSWORD \
--iface_add "name=eno1,mac=$ENO1_MAC_ADDRESS"
```

### Updating a node's availability

It's possible to "block out" a period of time for a bare metal node so that users cannot reserve it. This can be useful for performing maintenance or managing/accessing the hardware outside of Chameleon. You can update a node's availability by PATCHing its /availability subresource.

For each availability window, a maintenance lease is created in the reservation system. This lease will show up in the host calendar so that users can see when the node will be available once again.

> **Note**: avoid manually updating the maintenance leases or deleting them! Instead, manage them via the inventory service.

```shell
# Note: obtain the hardware's $UUID by, e.g., GET /v1/hardware/
curl -XPATCH --data-binary @- -H"x-auth-token: $token" "$endpoint/v1/hardware/$UUID" <<JSON
[
  {
    "path": "/availability/-", 
    "op": "add", 
    "value": {
      "start": "2021-05-01T00:00:00Z", 
      "end": "2021-06-01T00:00:00Z"
    }
  }
]
JSON
```

To remove a previously-added window:
```shell
# Remove availability window at slot 0 (i.e., the first one in the list)
curl -XPATCH --data-binary @- -H"x-auth-token: $token" "$endpoint/v1/hardware/$UUID" <<JSON
[
  {
    "path": "/availability/0", 
    "op": "remove"
  }
]
JSON
```

To update an existing window:
```shell
# Remove availability window at slot 0 (i.e., the first one in the list)
curl -XPATCH --data-binary @- -H"x-auth-token: $token" "$endpoint/v1/hardware/$UUID" <<JSON
[
  {
    "path": "/availability/1/start", 
    "op": "replace",
    "value": "2021-05-07T00:00:00Z"
  }
]
JSON
```

## Hypervisor

⏳ Coming soon!

