Welcome to the admin wiki!

Here are a few tips for random administration tasks. 

### Research

### Events

#### CEMRACS

- 2016 - Practical sessions: [link](https://github.com/aancel/admin/wiki/%5BCEMRACS-2016%5D-Practical-sessions)
- 2016 - General information: [link](https://github.com/aancel/admin/wiki/CEMRACS-2016)
- Marseille Mésocenter: [link](https://github.com/aancel/admin/wiki/Marseille-m%C3%A9socentre)

### Kernel

- List all modules: `find /lib/modules/$(uname -r) -type f -name "*.ko"`
- List param available for a kernel module: `modinfo <module> | grep parm`

### Web
- [Enable/Disable PHPMyAdmin](http://hajimu.org/?p=3112)

### NFS
- [NFS Mount shows ownership as nobody/nobody](https://github.com/aancel/admin/wiki/NFS-mount-shows-ownership-as-nobody-nobody)   
- [NFS: Cannot access shared directory when owning group is not the primary for the user](https://github.com/aancel/admin/wiki/NFS-mount)