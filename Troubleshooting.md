## Endless loop waiting for servers to come up 

In a recent version a check was introduced to flag a server as "up" only when all the os packages have been upgraded, additional packages you installed (packages you specify in the config file), and the server rebooted.

Because of this, if you upgrade a cluster created with an old version of the tool it may get stuck at "waiting for server x to be up...".

To fix this you need to SSH into each node and run this command manually:

```bash
echo "true" > /etc/ready
```

This is only required once due to the aforementioned changed. It's not required when migrating between more recent versions of the tool.