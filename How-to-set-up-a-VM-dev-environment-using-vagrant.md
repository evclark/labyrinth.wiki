## Process

We will use the Vagrant base box "bento/ubuntu-16.04"

In your project folder containing the vagrant file:

```
vagrant up
```

This should boot you into the virtual machine ubuntu gui, and provision the machine if it hasn't been already.  

## Troubleshooting

If the boot process seems to time out on "SSH auth method: private key", you may have a conflict with your virtual box version. In the base box virtual box .ovf file ```~/.vagrant.d/boxes/bento-VAGRANTSLASH-ubuntu-16.04/2.3.1/virtualbox``` change the line 

```
<Adapter slot="0" enabled="true" MACAddress="080027B55B5E" type="82540EM">
```

to
```
<Adapter slot="0" enabled="true" MACAddress="080027B55B5E" cable="true" type="82540EM">
```
