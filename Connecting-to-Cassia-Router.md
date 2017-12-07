### Obtaining IP address
Please connect router to network(Local/Internet), to ensure you computer can access the router via IP addr.

### Use SSH connect to Cassia Router
Use ssh to login router, the default password is `cassia`.
```
ssh -P 20022 cassia@IP_ADDR
``` 
Root privilege is supported. type `su` for switching, and password is `cassia` also.

### Configuration Tips
- Make sure the DNS in `/etc/resolv.conf` is correct.
- Please append your application script to `/root/start.sh` file, as a service to start with the OS.
