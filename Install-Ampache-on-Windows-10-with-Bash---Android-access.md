### Installation

In the Windows 10 bash shell (Launch it as administrator otherwise problem with network),
use the following commands:
* sudo apt-get update
* sudo apt-get dist-upgrade
* sudo apt-get install ampache
* sudo apt-get install mysql-server

If apache doesn't launch: add 
```
AcceptFilter http none
```
To
```
/etc/apache2/apache2.conf
```
See [this link](https://stackoverflow.com/questions/36469527/installing-apache-on-windows-subsystem-for-linux for more info)

### Configuration
#### Ampache
Go to the configuration url: [http://localhost/ampache](http://localhost/ampache)
Until the creation of the ampache.cfg.php file.
Configure it and download it then copy it to /etc/ampache/ampache.cfg.php from the shell
Finish the installation and use ampache

#### Windows Firewall
If ampache is not accessible on other computer of the same LAN, allow access to 80 port in the windows firewall.

### Starting Ampache
To start ampache (Launch the shell as administrator otherwise problem with network):
sudo /etc/init.d/apache2 start
sudo /etc/init.d/mysql start

### Access from Andoid (and probably iOS)
To enable access from an android application:
GO into the admin settings, then edit the access control section to add a right.
Add a right for your user from `0.0.0.0` to `255.255.255.255` (tune it for more security) with the type `API/RPC`
