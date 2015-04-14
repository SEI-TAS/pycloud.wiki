In order for the Guest VMs to be able to communicate directly with the network that the Cloudlet Host is in, a virtual network bridge has to be configured in the system. The exact process to do this depends on the operating system and distribution. Specifics are available at [libvirt Wiki: Networking](http://wiki.libvirt.org/page/Networking).

The basic idea is to create a basic virtual network bridge/switch (br0) which is initially attached to the physical network card (usually eth0). When new Guest VMs are created, qemu-kvm will automatically connect them to this virtual bridge in order for them to be in the same network as the Cloudlet Host.

To accomplish this, it may be enough to do the following in Ubuntu:

1. Open the `/etc/network/interfaces` configuration file.

2. Comment out the definition of `iface eth0` if it is there.

3. Add the lines below which create the virtual bridge `br0` and link the physical interface `eth0` to it.

    ```
     auto br0
    
     iface br0 inet dhcp
            
         bridge_ports eth0
       
         bridge_stp off

         bridge_fd 0
       
          bridge_maxwait 0
    ```

4. These next two steps are only necessary for some versions of Ubuntu**. In some versions of Ubuntu (e,g, 12.10) and of qemu-kvm (e.g., 1.2.0), a script is required to start up networking for the VMs. This script is not always automatically created. To ensure that the bridge will work with the VMs in any setup, do the following:

    a. If it doesn't exist, create a script file called `/etc/kvm/kvm-ifup`. If it does exist, skip the rest of these steps.

    b. Write the lines below in the new file (this will link a VM to the br0 bridge previously created):

        ```
        #!/bin/sh
 
        sudo /sbin/ip link set dev "$1" up

        sudo /sbin/brctl addif br0 $1
 
        exit 0
        ```
    c. Change the permissions of this file to make it executable
    
        `$sudo chmod a+rx /etc/kvm/kvm-ifup`

5. Finally, restart the computer.

General information about networking in qemu-kvm can be found at [QEMU Networking Documentation](http://wiki.qemu.org/Documentation/Networking), but this should not be necessary unless the Cloudlet HTTP Server is changed to start the Guest VM with different parameters. The Cloudlet HTTP Server already has the correct parameters set up to link each new Guest VM to the network bridge.
