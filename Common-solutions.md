## Restoring Docker networking rules

If iptables rules are flushed while the Docker daemon is running, several chains required by Docker to function are wiped out. This can cause problems where containers do not have external connectivity or cannot restart. This seems to only affect containers running on their own network (not using `--net=host`).

If you are able to restart the Docker daemon safely, a `systemctl restart docker` should do the trick. However, this will stop all containers on the machine and that's often not what we want to do. Another solution is to re-add some Docker iptables chains manually:

```
iptables -N DOCKER
iptables -N DOCKER-ISOLATION-STAGE-1
iptables -N DOCKER-ISOLATION-STAGE-2
iptables -t nat -N DOCKER
```