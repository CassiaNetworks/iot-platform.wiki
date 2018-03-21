### Obtaining IP address
Please connect your router to a network(Local/Internet). Connect your computer to the same network. Make sure that your computer can access the router via its IP address X.X.X.X.

### Use SSH to connect to Cassia Router
Use ssh to login Cassia router, the default password is `cassia`.
```
ssh -p 20022 cassia@X.X.X.X
``` 
Root privilege is supported. Type `su` to switch to root. The username and password are both `cassia`.


### Copy file to Cassia Router
Use SCP to copy file form your development environment to Cassia Router.
```
scp -p 20022 FILENAME cassia@X.X.X.X:~/
```

### Configuration Tips
- Make sure the DNS settings in `/etc/resolv.conf` is correct.
- Please append your application script to `/root/start.sh` file, as a service to start together with the OS boots.
- Do not change the container IP 10.10.10.253, otherwise you may lose connection.
