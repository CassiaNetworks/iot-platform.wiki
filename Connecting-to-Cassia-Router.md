### Obtaining IP address
Please connect router to network(Local/Internet), to ensure you computer can access the router via IP addr.

### Use SSH connect to Cassia Router
Use ssh to login router, the default password is `cassia`.
```
ssh -p20022 cassia@X.X.X.X
``` 
Root privilege is supported. type `su` for switching, and password is `cassia` also.


### Copy file to Cassia Router
Use SCP to copy file form your development environment to Router.
```
scp -P 20022 FILENAME cassia@X.X.X.X:~/
```

### Configuration Tips
- Make sure the DNS in `/etc/resolv.conf` is correct.
- Please append your application script to `/root/start.sh` file, as a service to start with the OS.
