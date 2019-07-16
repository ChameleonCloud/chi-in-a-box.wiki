# Runbooks

## `MySQLReplicationError`

**Summary**: This error occurs when the MySQL slave server for some reason cannot replicate changes made to the master database.

**Consequences**: While there is any error, replication will not take place. This means that projects and users will not be mirrored to a secondary site, so users who registered after the replication stopped may find that they cannot properly log in to those sites (because their accounts are not in the secondary site's Keystone database.)

### Possible causes

**Network connectivity broken between sites**: Try pinging the address of the master host (`show slave status\G`). If network works, it could have been broken temporarily. This has in the past caused the slave to stop and not recover. Restarting the slave process can often fix this: `stop slave; start slave;`. Use `show slave status\G` to verify any fix.

**Data mistakenly written to slave Keystone database**: In this case, data was accidentally added to the Keystone database, which can often cause a duplicate key problem when the master database tries to replicate over a row that already exists. To solve this problem you must reset the replication. You will need access to both the MySQL master and the slave to accomplish this.

1. On a node with access to the master database, run [`scripts/mysql_replication_snapshot`](https://github.com/ChameleonCloud/ansible-playbooks/blob/master/scripts/mysql_replication_snapshot). The script should write out a copy of the Keystone database to the working directory and also print the binlog position; take note of this position as you will need it later.
1. Copy the Keystone database file to a node with access to the slave database.
  > *Tip*: Use `scp -3 hostA:mysql_keystone_master-*.sql.gz hostB:` if there is no remote authentication set up between two sites; the `-3` flag instructs scp to use your local credentials to first download from hostA, then upload to hostB.
1. On the node with access to the slave database, run [`scripts/mysql_replication_restore`](https://github.com/ChameleonCloud/ansible-playbooks/blob/master/scripts/mysql_replication_restore). This script takes in a path to the Keystone database snapshot and a binlog position. It will wipe away the slave Keystone database tables and replace it with values from the master, and then set up replication starting from the binlog position at which the snapshot was taken. Once this completes, the databases should be in sync again.
1. Check `show slave status\G` on the slave to verify replication is working again.

## `OpenStackAPIDown`

**Summary**: One of the OpenStack APIs is returning a different HTTP code than expected, OR we are failing to get any response from it.

**Consequences**: If one of the OpenStack APIs is indeed down, or returning error codes, it will affect the reliability of the cluster as a whole, and large portions of the testbed may not be working.

### Possible causes

**Failure of monitoring to contact cluster**: this alert depends on metrics that are gathered by an external source (a Prometheus OpenStack metric exporter), and if the exporter fails to authenticate or otherwise cannot reach the cluster, this alert can fire, though nothing is really on 🔥.

**Recent upgrade changed default HTTP codes**: If an OpenStack API is returning a weird code, it could be an unexpected side effect of a deploy, where a service used to return a code 200 on the root (`/`) endpoint, and now it's returning 204 (for example.)

1. What happens when you `curl -i $endpoint/` for the service? See what code is returned, and if it makes sense to return that code.
1. If this is indeed an instance of bad alerting, make an update to the [monitoring code](https://github.com/ChameleonCloud/prometheus-openstack-exporter/blob/master/exporter/check_os_api.py#L28-L56) to look for the updated return code.

**Service failure**: It could be that the OpenStack service is actually not healthy. Try the following if this is the case:

1. Verify that the service appears healthy; usually a smoke test through the system is enough.
1. If not, is the service running? Check the running Docker containers for any containers in a restart loop.
1. Examine the logs for the service for errors: `docker run --rm -v kolla_logs:/logs centos:7 grep -i ERROR /logs/$service/$component`. This can usually tell you what's wrong.


