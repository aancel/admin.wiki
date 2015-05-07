Welcome to the admin wiki!

Here are a few tips for random administration tasks. 

### Kernel

- List all modules: `find /lib/modules/$(uname -r) -type f -name "*.ko"`
- List param available for a kernel module: `modinfo <module> | grep param`

### Web
- [Enable/Disable PHPMyAdmin](http://hajimu.org/?p=3112)

### NFS
- [NFS Mount shows ownership as nobody/nobody](https://github.com/aancel/admin/wiki/NFS-mount-shows-ownership-as-nobody-nobody)   
- [NFS: Cannot access shared directory when owning group is not the primary for the user](https://github.com/aancel/admin/wiki/NFS-mount)