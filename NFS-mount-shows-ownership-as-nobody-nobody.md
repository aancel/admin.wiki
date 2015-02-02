Reference for solving: https://www.novell.com/support/kb/doc.php?id=7005060

"the NFS v4 server must have knowledge of the same user and group accounts", meaning you have to create the user with the same UID/GID on the client for which data will be mounted, otherwise you will end up with nobody/nobody as permissions