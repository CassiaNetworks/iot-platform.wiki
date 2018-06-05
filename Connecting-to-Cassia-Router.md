### Obtaining IP address
Please connect your router to a network(Local/Internet). Connect your computer to the same network. Make sure that your computer can access the router via its IP address X.X.X.X.

### Use SSH to connect to Cassia Router
Use ssh to login Cassia router.
```
ssh -p 20022 cassia@X.X.X.X
``` 
Root privilege is supported. Type `su` to switch to root. 


### Copy file to Cassia Router
Use SCP to copy file form your development environment to Cassia Router.
```
scp -p 20022 FILENAME cassia@X.X.X.X:~/
```

### Configuration Tips
- Make sure the DNS settings in `/etc/resolv.conf` is correct.
- The Ubuntu container's startup script is /root/start.sh, and the file is not modifiable to ensure that relevant functionalities are working well. Users can add your own startup script. Please place it under /root/apps directory. This script will start together with the OS boots.
- Package your application in the way described in section 6 to be supported by Cassia AC for remote upgrade, monitor and troubleshoot .
- Do not change the container IP 10.10.10.253, otherwise you may lose connection.
