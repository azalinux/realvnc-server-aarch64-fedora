![Archived](https://img.shields.io/badge/status-archived-red?style=for-the-badge)

# realvnc-server-aarch64-fedora

RealVNC Server Version:    7.12.0

This repository is for installing RealVNC Server ARM64 edition on Fedora 33+ Workstation or Server for your Raspberry Pi device. Has been tested using a Pi4 with 8gb RAM and on multiple desktop environments including XFCE, GNOME, LXQT & Plasma.

**INSTALLATION**

To install, clone the git respository, remove tigervnc (if it has been installed by default) and use the included install script:
```
$ sudo dnf remove tigervnc-server-minimal
$ sudo dnf install git
$ git clone https://github.com/azalinux/realvnc-server-aarch64-fedora
$ cd realvnc-server-aarch64-fedora
$ ./install.sh
```
OR use my world first RPM binary installer for aarch64 Fedora of RealVNC server:

```
$ wget https://github.com/azalinux/realvnc-server-aarch64-fedora/releases/download/v7.11.0/realvnc-vnc-server-7.11.0-1.aarch64.rpm
$ sudo dnf install realvnc-vnc-server-7.11.0-1.aarch64.rpm

```
No activation key is needed if using on a Raspberry Pi device. ** This is intended for Personal Use only! **

**Please note - This free Raspberry Pi edition of RealVnc Server will let clients connect via TCP direct mode rather than UDP direct mode. You need an Enterprise License to connect via UDP!**

I may produce a RPM binary at some point in the future however at this stage a manual install script will suffice.

**Known Issues**

I recommend you disable SElinux as it will interfer with some operational parts of RealVNC server.  If you feel the need to have SELinux enabled, you will need to run this command to setup the SElinux exceptions for RealVNC:
```
$ sudo ./vncinitconfig -register-SELinux
```
