Rincron-mini is distributed in two formats: deb and tar.xz

# deb file

Just install with dpkg with the command:

```
dpkg -i rincron-mini.deb
```

The system service will start automatically after installation.

# tar.xz file

_(You can also use these instructions to build a package for your favorite distribution)_

 * Copy the main executable `bin/rincron-mini` in the directory of your choice. Please make sure this directory is in the PATH.
 * Copy the system service `service/system/rincron-mini.service` in `/etc/systemd/system/`
 * Copy the user service `service/user/rincron-mini.service` in `/etc/systemd/user`
