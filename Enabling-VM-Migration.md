**Target Version**: pycloud 0.4.0+

# 1. Organization-Specific Steps

These configuration steps need to be performed once for each organization that will be using cloudlets.

1. Copy the `/pycloud/tls` folder from the repository to a secure server (not a cloudlet host).

2. Install certtool on the secure server:

      `sudo apt-get install gnutls-bin`

3. From the copied folder, execute the script to create a network-specific Certificate Authority (CA): 

      `bash mkca.sh <org_name> <country> <state> <locality>`

   * org_name: name to identify the organization, usually a domain name, e.g., sei.cmu.edu
   * country: country of the organization, e.g., USA.
   * state: state of the organization, e.g., PA.
   * locality: city of the organization, e.g., Pittsburgh.

   This step will generate a certificate (and an organization info file) in the "certs" subfolder, and a private key in the "ca_key" subfolder for the CA. Both will be needed in the [Cloudlet Specific Steps](https://github.com/SEI-AMS/pycloud/wiki/Enabling-VM-Migration#cloudlet-specific-steps). The private key must be kept secure.

# 2. Cloudlet-Specific Bridge Steps 

**NOTE**: this is only needed for versions 0.4.0 and lower. **For versions 3.0.0+, skip this section.**

These configuration steps have to be performed on each Cloudlet Server to enable migration:

1. Set up a bridge on the Cloudlet Server using instructions for [[Network Bridge (Shared Network Device) Setup]].

2. Ensure that the user that will be running the Cloudlet Manager is part of the `sudo` group.

3. The user that will run the Cloudlet Manager has to be able to `sudo` commands without entering a password. Configuring the user to run `sudo` without a password can be done in different ways. The simplest (but less secure) way is to modify the `%sudo...` line in `/etc/sudoers` to add `NOPASSWD: ` before the final ALL in that line. This is needed for two reasons:

    * So that nmap can run correctly (to enable an ARP ping sweep)

    * So that the Cloudlet Manager can take control of VM Images (in particular the saved state file) created by libvirtd (which runs under root to make the bridge networking work)

4. Configure the Cloudlet Server to use the bridge and nmap. Modify `/etc/pycloud.ini` (or `development.ini` if developing).

    * `pycloud.network.bridge_enabled` has to be set to `true` 

    * `pycloud.network.adapter` has to be set to the name of the bridge created in step 1, usually `br0`

5. Restart the Cloudlet Server, if it was running, to ensure that it uses the new configuration.

6. Log out and log back in so that the group membership changes take effect. 

# 3. Cloudlet-Specific libvirt Setup Steps 

**NOTE**: this is only needed for version 0.4.0. **For versions 3.0.0+, skip this section.**

These configuration steps have to be performed on each Cloudlet Server to enable migration. In the steps below, `<CLOUDLET_USER>` is whatever user the cloudlet API and Manager will be running under, and `<CLOUDLET_GROUP>` is its corresponding main group (usually the same).

1. Open for editing the file `/etc/libvirt/qemu.conf`

2. On that file, uncomment the line `#user = "root"`, and change it to `user = "<CLOUDLET_USER>"`

3. On that file, uncomment the line `#group= "root"`, and change it to `group= "<CLOUDLET_GROUP>"`

4. On that file, uncomment the line `#dynamic_ownership = 1`, and change it to `#dynamic_ownership = 0`

5. Save the changes to the file.

6. Stop libvirtd with `sudo stop libvirt-bin`

7. Restart libvirtd with `sudo stat libvirt-bin`

# 4. Cloudlet-Specific Certificate Setup Steps 

These configuration steps have to be performed on the secure server where the CA files were generated (see [Organization-Specific Steps](https://github.com/SEI-AMS/pycloud/wiki/Enabling-VM-Migration#organization-specific-steps)) and for each cloudlet. 

Certificates have to be installed on each Cloudlet Server to allow for migration. Details are in [libvirt TLS Setup](http://wiki.libvirt.org/page/TLSSetup), but scripts are provided in the repository to facilitate this process.

1. Ensure that pycloud is instaled in the same absolute path on both cloudlets. For example, if it is in /home/cloudlet/pycloud in one cloudlet, it has to be on the same path on the other cloudlet. This is currently a limitation of the system due to how libvirtd handles the path of a disk image file after migrating a VM.

2. Ensure that you have completed the [Organization-Specific Steps](https://github.com/SEI-AMS/pycloud/wiki/Enabling-VM-Migration#organization-specific-steps) and are in the `tls` folder used in those steps.

3. If there are any non-CA certificates (generated for another cloudlet) inside the "certs" subfolder, delete them. I.e., `rm ./certs/<otherhost>.*`.

4. Execute the certificate creation script which will generate several certificates and key files in the `certs` subfolder 

    `bash mkcerts.sh <hostname>`

  where hostname is the fully-qualified domain name of the cloudlet host.

5. Copy the `certs` folder and the deployment script to the cloudlet. There are two options for this:

    * Option A: Execute the script

        `bash upload_certs.sh <hostname> <host_user> <remote_location>` 

        where hostname, host_user and remote_location are the cloudlet, user, and the folder (any folder will work) to copy these files to.

    * Option B: The `certs` subfolder can be manually copied over to a temporary folder on the cloudlet, along with the `deploy_certs.sh` script.

6. ON THE CLOUDLET HOST, access the folder where the files and folder were copied over, and execute the certificate deployment script

    `sudo bash deploy_certs.sh`

    The certificates should be moved to the correct folder and with correct permissions for libvirtd to use them. The `certs` folder used in the cloudlet host can now be deleted.

7. ON THE CLOUDLET HOST, ensure the libvirtd daemon is listening for external TLS connections. Edit /etc/init/libvirt-bin.conf, and on the last lines, where the "exec" command is called, ensure that there is a "-l" param passed to the bin (without quotes), and it is not there, add it. The line should read something like: `exec /usr/sbin/libvirtd $libvirtd_opts -l`. After that, restart the libvirt daemon with `sudo service libvirtd-bin restart`.

8. ON THE CLOUDLET HOST, if the Cloudlet Manager and API was running, restart it.

# 5. DNS Setup

**NOTE**: this is only available for version 3.0.0+.

For Cloudlet-Ready Apps to properly continue working after a migration, when cloudlets are in different networks, DNS must be enabled, so that they can refer to its server by a domain name, instead of IP. In this way, even if the IP changes after a migration, the Apps can still send requests to the domain name. For this to work, the following steps are needed:

1. **In Router**: Configure the DNS address of the Access Point's DHCP server to be the ethernet IP address of the Cloudlet Server, in order to reach the BIND server running on it.
1. **In Cloudlet**: Configure the Cloudlet Server's ethernet IP address in BIND's zone config file.
 1. Edit `/var/lib/bind/db.svm.cloudlet.local` with sudo permissions
 1. Replace the keyword `CLOUDLET_PUBLIC_IP` with the actual IP of the ethernet NIC of the Cloudlet.
 1. Restart the BIND server: `sudo service bind9 restart`
1. **In Cloudlet**: enable DNS in Pycloud, by changing the `pycloud.dns.enabled` value to True, for both the API and Manager (in both .ini files).

# Appendices

* Strictly speaking, nmap does not need to run as root to work. However, if it doesn't, it has less chance of actually finding the IP of the VM that it is looking for, as it uses a technique more prone to firewall or network blocks. The ARP technique used when running as root is guaranteed to work almost any time (and when it doesn't, it is usually because the VM is booting up too slowly, or it has other network issues, not because of nmap failing).
* The `/etc/libvirt/qemu.conf` file has several interesting configuration values which should be useful in our scenario, but which have not been that useful.
    * The "dynamic_ownership" parameter, which by default is on, allows libvirt-qemu to take over ownership of the disk image files it is running. If it is turned off, however, migration fails due to a permission error.
    * There are parameters to configure under which user and group qemu runs when started by the system (root) libvirtd. However, this does not seem to have any effect on the ownership of the image files created through that libvirtd instance.
    * In theory, it is possible to run qemu under the session libvirtd and set up a bridged mode. However, the configuration is obscure and we have not been able to make it work. 