Chameleon sites can support a wide variety of hardware. Here's how to manage each type for a given site.

## Bare metal

Bare metal nodes can be registered via Doni, the registration and inventory service. Doni is enabled by default for all CHI-in-a-Box sites since 2021/04; if you have a pre-existing deployment, you can deploy Doni by checking out the latest version of CHI-in-a-Box and deploying it manually:

```shell
./cc-ansible pull --tags doni && ./cc-ansible deploy --tags doni
```

A Python client is in active development, but for the mean time, you can interact with the service directly.
First, obtain an authentication token:

```shell
token=$(openstack token issue -f value -c id)
endpoint=$(openstack endpoint list --service doni --interface internal -f value -c URL)
```

Then, you can use the token to make requests via, e.g., cURL.

```shell
# List all enrolled hardware
curl -H"x-auth-token: $token" "$endpoint/v1/hardware/"
```

### Enrolling a bare metal node

You can enroll a bare metal hardware item by POSTing to the enroll endpoint with a JSON payload describing the hardware.
Enrolling the hardware will (1) configure the hardware for bare metal provisioning in the Ironic provisioning system and (2) make the node reservable by users in the Blazar reservation system.

```shell
curl -XPOST --data-binary @- -H"x-auth-token: $token" "$endpoint/v1/hardware/" <<JSON
{
  "name": "node01",
  "hardware_type": "baremetal",
  "properties": {
    "management_address": "$IPMI_ADDRESS",
    "ipmi_username": "$IPMI_USERNAME",
    "ipmi_password": "$IPMI_PASSWORD",
    "interfaces": [
      {"name": "eno1", "mac_address": "$ENO1_MAC_ADDRESS"}
    ]
  }
}
JSON
```

## Hypervisor

⏳ Coming soon!

