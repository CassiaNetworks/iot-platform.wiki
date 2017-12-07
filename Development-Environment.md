### Installing SSH
To get started, you will need a computer with an SSH client. `SCP` is usually included with an SSH installation and is often used to copy files between Cassia Router and your development system.

##### Linux & Mac
Generally, `ssh` is build-in on most of linux OS, you can get it via Terminal application.

##### Windows
We suggest you install a native `Git` client which will provide `ssh`.
Here are some of tools:

- https://gitextensions.github.io
- https://desktop.github.com

Other tools like Putty, Puttyman are recommended also.

### Physical Environment
A 32bits Raspberry Pi 2 (Model B v1.1, armv7hl, Ubuntu 16.04, kernel 4.4.38) is recommended, you can compile your code on the Physical Environment, and then use `SCP` copy binary to Cassia Router.

If you use the Pi as development environment, please use `lsb_release -a` for get more detail to ensure consistency between Pi and Cassia Router.
