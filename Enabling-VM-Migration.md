# Organization-Specific Steps

These configuration need to be performed once for each organization that will be using cloudlets.

1. Copy the `/pycloud/server/tls` folder from the repository to a secure server (not a cloudlet host).

2. Install certtool on the secure server:

      `sudo apt-get install gnutls-bin`

3. From the copied folder, execute the script to create a network-specific Certificate Authority (CA): 

      `bash mkca.sh <org_name> <country> <state> <locality>`

   * org_name: name to identify the organization, usually a domain name, e.g., sei.cmu.edu
   * country: country of the organization, e.g., USA.
   * state: state of the organization, e.g., PA.
   * locality: city of the organization, e.g., Pittsburgh.

   This step will generate a certificate (and an organization info file) in the "certs" subfolder, and a private key in the "ca_key" subfolder for the CA. Both will be needed in the cloudlet-specific steps. The private key must be kept secure.

# Cloudlet-Specific Steps 

These configuration steps have to be performed on each Cloudlet Server to enable migration:

1. Set up a bridge on the Cloudlet Server. See Standard VM Synthesis Prototype - Cloudlet Host Setup, Section II.4, for basic instructions to configure a bridge in Ubuntu.

2. In /etc/group, add the user that will run the Cloudlet Manager to the sudo group, and it has to be able to sudo commands without inputting a password. Configuring the user to run sudo without a password can be done in different ways. The simplest (but less secure) one is to modify the "%sudo.." line in /etc/sudoers to add "NOPASSWD: " before the final ALL in that line. (NOTE: This is needed for two reasons:
    * So that nmap can run correctly (to enable an ARP ping sweep).
    * So that the Cloudlet Manager can take control of VM Images (in particular the saved state file) created by libvirtd (which runs under root to make the bridge networking work).

3. Configure Cloudlet Server to use the bridge and nmap. Modify /etc/pycloud.ini (or development.ini if developing) for the following (note that the values indicated below are also the current default values in the file):  
    * pycloud.migration.enabled has to be set to "true" 
    * pycloud.migration.adapter has to be set to the name of the bridge created in step 1, usually "br0"

4. Restart the Cloudlet Server, if it was running, to ensure that it uses the new configuration.

5. Log out and log back in so that the group membership changes take effect. 

These configuration steps have to be performed on the secure server where the CA files were generated (see [Organization-Specific Steps](https://github.com/SEI-AMS/pycloud/wiki/Enabling-VM-Migration#organization-specific-steps)). These steps need to be performed for each cloudlet. Certificates have to be created on each Cloudlet Server to allow for migration. Details are in  http://wiki.libvirt.org/page/TLSSetup, but scripts are provided in the repository to facilitate this process:
Ensure that you have completed the customer-specific steps (see previous section) and are on the "tls" folder used for those steps.
If there are any non-CA certificates (generated for another cloudlet) inside the "certs" subfolder, delete them.
In the command line, change into this folder.
Execute the certificate creation script which will generate several certificates and key files in the subfolder "certs:  "sudo bash mkcerts.sh <hostname>" The following are the parameters you have to give to the script: 
hostname: the fully-qualified domain name of the cloudlet host.
Copy the "certs" folder and the deployment script to the cloudlet. There are two options for this:
Option A: Execute the script "sudo bash upload_certs.sh <hostname> <host_user> <remote_location>", passing as parameters the hostname of the cloudlet, the user, and the folder (any folder will do) to copy these files to.
Option B: Alternatively, the "certs" subfolder can be manually copied over to a temporary folder on the cloudlet, along with the "deploy_certs.sh" script.
ON THE CLOUDLET HOST, access the folder where the files and folder were copied over, and execute the certificate deployment script. Execute "sudo bash deploy_certs.sh", and the certificates should be moved to the correct folder and with correct permissions for libvirtd to use them. The "certs" folder used in the cloudlet host can now be deleted.
If the Cloudlet Server was running, restart it.
Notes:
Strictly speaking, nmap does not need to run as root to work. However, if it doesn't, it has less chance of actually finding the IP of the VM that it is looking for, as it uses a technique more prone to firewall or network blocks. The ARP technique used when running as root is guaranteed to work almost any time (and when it doesn't, it is usually because the VM is booting up too slowly, or it has other network issues, not because of nmap failing).
The /etc/libvirt/qemu.conf file has several interesting configuration values which should be useful in our scenario, but which have not been that useful.
The "dynamic_ownership" parameter, which by default is on, allows libvirt-qemu to take over ownership of the disk image files it is running. If it is turned off, however, migration fails due to a permission error.
There are parameters to configure under which user and group qemu runs when started by the system (root) libvirtd. However, this does not seem to have any effect on the ownership of the image files created through that libvirtd instance.
In theory, it is possible to run qemu under the session libvirtd and set up a bridged mode. However, the configuration is obscure and we have not been able to make it work. 