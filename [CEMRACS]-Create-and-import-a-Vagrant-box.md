## Create a vagrant box

* Write the required Vagrantfile to build the virtual machine and build it
* Create the box using the following command:
```
vagrant package --base "CEMRACS-2016"
```
with --base specifies the virtual machine name (e.g. for VirtualBox, the name that has been set with vb.name or the one displayed in the interface of VirtualBox)

## Import the vagrant box

* Import the image from the box file and name it:
```
vagrant box add CEMRACS-2016 ./package.box
```
* Check if the image has been correctly imported:
```
vagrant box list
```
* Create a base Vagrantfile for the image to launch
vagrant init CEMRACS-2016; vagrant up