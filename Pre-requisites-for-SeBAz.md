# Pre-requisites for SeBAz
<div align="justify">

This page explains what is required in the system to be tested in order for SeBAz to work

## glibc 2.17
With the way SeBAz is [compiled](https://github.com/Deepak710/SeBAz/wiki/Compiling-SeBAz-using-PyInstaller "Compiling SeBAz using PyInstaller"),  glibc is dynamically linked to the system's installed version. It is forward compatible. Hence, a minimum version of 2.17 is expected.

To check which version of glibc is installed, run the following command

```
ls /lib/x86_64-linux-gnu/libc-*
```

The result will be something like `/lib/x86_64-linux-gnu/libc-2.30.so` where `2.30` signifies the glibc version

## System arch
Make sure you are using the appropriate version of SeBAz based on the architecture of the system. This can be determined using the following command

```
uname -r
```

The result would be something like `5.4.0-kali4-amd64` where `amd64` signifies the architecture


Hence, for such a system, use SeBAz-amd64

Supported architectures are

* amd64
* i686
</div>