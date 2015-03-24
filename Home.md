# KD-Cloudlet (KVM-based Discoverable Cloudlets)
# pycloud (Cloudlet Server)

Cloudlets are discoverable, generic, stateless servers located in single-hop proximity of mobile devices, that can operate in disconnected mode and are virtual-machine (VM) based to promote flexibility, mobility, scalability, and elasticity. In our implementation of cloudlets, applications are statically partitioned into a very thin client that runs on the mobile device and a computation-intensive Server that runs inside a Service VM. Read more about cloudlets at [http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/](http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/).

KD-Cloudlet comprises a total of 7 GitHub projects:
- [pycloud](https://github.com/SEI-AMS/pycloud) (Cloudlet Server)
- cloudlet-client (Cloudlet Client)
- client-lib
- client-lib-android
- slf-4j-android-logger
- speech-server (Speech Recognition Server for testing based on [Sphinx](http://cmusphinx.sourceforge.net/))
- speech-client (Speech Recognition Client for testing)

# pycloud

pycloud is the Cloudlet Server component of KD-Cloudlet. The three main components of pycloud are:
- Cloudlet Server: runtime component that manages computation offload requests from mobile devices
- Cloudlet Manager: web-based application for visualizing and managing Service VMs on a cloudlet
- Discovery Service: cloudlet broadcast mechanism based on [zeroconf](http://www.zeroconf.org) 

 Packaging
1.1 Dependencies
Prerequisites for the machine where this software will be built/installed:
You must be on an Ubuntu system with Virtualization enabled in the BIOS.
The computer must have Internet access, both for building and installing the package.
To build Pycloud you must have devscripts, dh-virtualenv, debhelper, python-dev, python-setuptools, python-virtualenv, and python-pip installed. The command for installing dependencies is:
1
$ sudo apt-get install devscripts dh-virtualenv debhelper python-dev python-setuptools python-virtualenv python-pip
 You will also need the Pycloud source code which can be checked out from git if you have the correct permissions. The command below will check out the code into your current directory. NOTE: you should always use a clean clone of the repository. If you use a clone that has information, all the data inside, including VMs, will be put inside the debian package.
1
$ git clone ssh://git@git.ssdlab.sei.cmu.edu:~/ams/pycloud.git pycloud
 If the source code is on a drive or CD, simply unzip the file into a directory which will create a pycloud subdirectory.
Finally, the devpi server has to be installed and it has to be running when the build is executed. The following command will install it.
1
$ sudo pip install -q -U devpi-server
1.2 Building the Package
First ensure that the devpi server is running in the background.
1
$ devpi-server --start
 The next thing you need to do is create a GPG key to sign the package. Accept the default values when creating the key and add a real name, email address and password that will be used in later steps.
1
2
$ sudo mv /dev/random /dev/chaos && sudo ln -s /dev/urandom /dev/random
$ gpg --gen-key
Once your gpg key has been created, modify the pycloud/server/debian/changelog file to change the email address from "James Root <jdroot@sei.cmu.edu>" to the name/email you used to generate the GPG key.
To build the package, you must execute “debuild” in the server’s directory (pycloud/server). Towards the end of the process it will ask for the passphrase that was used to generate the GPG key.
NOTE: If the script stalls at "signfile" command, hit the Enter key in order to be prompted for your passphrase.
1
$ debuild
The compiled Debian package will then exist at pycloud/python-pycloud_0.1_all.deb
2. Installation
2.1 Installing the Package 
To install the package, you need to run from the pycloud directory:
1
$ sudo dpkg –i python-pycloud_0.1_all.deb
If you do not have all of the required dependencies, you will get an error message indicating missing packages. To resolve this problem, execute the following command and then re-run the installation.
1
$ sudo apt-get -f install
If migration is to be used, additional configuration steps are necessary. See Live VM Migration between Cloudlets, Section 1.5: Configuration for more details.
2.2 Post Installation
The installation should create files/folders in four different places:
/etc/pycloud.ini – Main configuration file for pycloud. This file specifies storage directories, MongoDB connection information, and logging.
/usr/share/python/python-pycloud/ - Installation directory for the pycloud runtime environment. It contains the pycloud executable script (bin/pycloud) as well as all of the necessary python dependencies.
/var/pycloud – Default directory for storing the pycloud VMs and APKs.
/usr/bin/pycloud – Symlink to the pycloud enviroment’s pycloud executable. Placing a symlink here allows the user to simply run “$ pycloud” to start the server.
2.3 Testing the Installation
 Execute the command pycloud from any directory. The message should indicate that the server is started, along with a PID and the URL for the cloudlet (e.g. http://127.0.0.1:9999).
Open a browser window and go to the cloudlet manager URL which is the URL from the previous step (e.g., http://127.0.0.1:9999). 
 