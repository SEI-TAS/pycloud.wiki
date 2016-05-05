# KD-Cloudlet (KVM-based Discoverable Cloudlets)

Cloudlets are discoverable, generic, stateless servers located in single-hop proximity of mobile devices, that can operate in disconnected mode and are virtual-machine (VM) based to promote flexibility, mobility, scalability, and elasticity. In our implementation of cloudlets, applications are statically partitioned into a very thin client that runs on the mobile device and a computation-intensive Server that runs inside a Service VM. Read more about cloudlets at [http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/](http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/).

KD-Cloudlet comprises a total of 7 GitHub projects:
- [pycloud](https://github.com/SEI-AMS/pycloud) (Cloudlet Server)
- [cloudlet-client] (https://github.com/SEI-AMS/cloudlet-client) (Cloudlet Client)
- [client-lib-android](https://github.com/SEI-AMS/client-lib-android) (Library for Cloudlet-Ready Apps)
- [client-lib](https://github.com/SEI-AMS/client-lib) (Java REST Client Library)
- [android-logger](https://github.com/SEI-AMS/android-logger) ([SLF4J](http://slf4j.org/) Logger for Android)
- [speech-server](https://github.com/SEI-AMS/speech-server) (Test server: Speech Recognition Server based on [Sphinx](http://cmusphinx.sourceforge.net/))
- [speech-android](https://github.com/SEI-AMS/speech-android) (Test client: Speech Recognition Client)

[Release Information](https://github.com/SEI-AMS/pycloud/wiki/Release-Information)

# pycloud

pycloud is the Cloudlet Server component of KD-Cloudlet. The three main components of pycloud are:
- Cloudlet Server: runtime component that manages computation offload requests from mobile devices. It includes capabilities to provide cloudlet metadata to cloudlet clients for use in cloudlet selection algorithms. It also provides app store capabilities for the [Cloudlet Client](https://github.com/SEI-AMS/cloudlet-client) app.
- Cloudlet Manager: web-based application for visualizing and managing [Service VMs](https://github.com/SEI-AMS/pycloud/wiki/Service-VMs) on a cloudlet
    - Service VM creation, edit and deletion
    - Service VM import and export
    - Service VM instance start, stop and migration
    - Cloudlet-ready app repository (i.e., app store)
- Discovery Service: cloudlet broadcast mechanism based on [zeroconf](http://www.zeroconf.org) 

# Prerequisites

The prerequisites for the machine where pycloud will be run in are:
- It must be running Ubuntu 14.04 or higher
- Virtualization must be enabled in the BIOS

# 1. Development Environment Setup

When modifying Pycloud's code, it is easier to set up a development enviornment to work on, where all the required libraries are set up, and where changes to the code do not require recreating a package and reinstalling it. In this case, instead of following the Packaging and Installation processes below, the following process can be performed:

1. Change to the user that will be used for development and running pycloud.
1. Clone the repo from GitHub into a folder. All paths below are relative to this folder.
1. From the command line, change folders into the `./scripts` folder
1. Execute the command `bash full_dev_setup.sh`
1. Log out from your Linux user, and log back in (or restart the computer if this doesn't work)

Running this script will achieve the following:
* Install all required debian packages on the system
* Set up a Python Virtual Environment on a new `./env` subfolder, with all the required Python packages
* Set up the discovery service
* Set up all required permissions for the user running the script, including adding the user to groups it will need to be in to properly run pycloud (this is what requires the log-out and log-in)

To start the system in the foreground, execute the following commands from the root repo folder:
* `bash start_dev_manager.sh` to start the Pycloud Cloudlet Manager
* `bash start_dev_api.sh` to start the Pycloud API

When running in development mode, all data with be stored in a new the `./data` subfolder. Also, the configuration files used in this mode are `./development_manager.ini` for the Manager, and `./development_api.ini` for the API.

To enable migration, the additional configuration steps indicated in  [Enabling VM Migration](https://github.com/SEI-AMS/pycloud/wiki/Enabling-VM-Migration) are required.

To enable security, the additional configuration steps indicated in [Enabling Cloudlet Security](https://github.com/SEI-AMS/pycloud/wiki/Enabling-Cloudlet-Security) are required.

# 2. Production Setup

## Packaging pycloud

NOTE: this section and the following are intended to be used when setting up a production cloudlet. If you just want to test running the pycloud server, you can follow the instructions in the "Development Environment Setup" section above.

Last tested on March 10, 2015 with Ubuntu 14.04.2 (trusty). Building and running the system requires at least Ubuntu version 14.04.

### Dependencies
The prerequisites for the machine where pycloud will be built/installed are:
- The computer must have Internet access, both for building and installing the package.

To build pycloud you must have severeal packages installed, which can be achieved with the following commands:

`$ sudo apt-get update`

`$ sudo apt-get install -y devscripts dh-virtualenv debhelper python-dev python-setuptools python-virtualenv swig libssl-dev libbluetooth-dev`

Pip also needs to be installed. However, the default version provided by apt-get will most likely have conflicts with other installed packages, since it tends to be out of date. Therefore, it is recommended to install pip this way:

`$ wget https://bootstrap.pypa.io/get-pip.py `

`$ sudo -H -E python get-pip.py`

Finally, the devpi server has to be installed (it is used to avoid potential proxy issues):

`$ sudo -E pip install -q -U devpi-server`

### Building the Package
If a new version of the package is being built, its version information should be updated. This should be done in the following files:

* `./debian/changelog`: Add a new entry with a format similar to the existing ones detailing the new version number and changes. (See details about this format in [changelog manual](https://www.debian.org/doc/manuals/maint-guide/dreq.en.html#changelog)).
* `./setup.py`: change the value of the parameter `version` inside the call to `setup()`.

First ensure that the devpi server is running in the background.

`$ devpi-server --start`

The next step is to create a GPG key to sign the package. Accept the default values when creating the key and add a real name, email address and password that will be used in later steps. (NOTE: alternatively to the two commands below, you can use your already existing GPG keys if you have them. Some tips on exporting and exporting these keys: [Phil's PGP Docs](https://www.phildev.net/pgp/gpg_moving_keys.html).)

`$ sudo mv /dev/random /dev/chaos && sudo ln -s /dev/urandom /dev/random`

`$ gpg --gen-key`

Once your gpg key has been created, modify the pycloud/debian/changelog file to change the email address from the existing one to the name/email you used to generate the GPG key.

To build the package, you must execute “debuild” in the server’s directory (pycloud). Towards the end of the process it will ask for the passphrase that was used to generate the GPG key.

NOTE: If the script stalls at "signfile" command, hit the Enter key in order to be prompted for your passphrase.

`$ debuild`

The compiled Debian package will then exist at ../python-pycloud_0.x_all.deb (just outside the repo folder).

Thought this is not mandatory, the devpi server can be stopped now:

`$ devpi-server --stop`

If you want to modify the packaging process, you can check the following external resources for details on how to do it:
* [Introduction to Debian Packaging](https://wiki.debian.org/IntroDebianPackaging)
* [Required Debian Packaging Files](https://www.debian.org/doc/manuals/maint-guide/dreq.en.html)
* [Optional Debian Packaging Files](https://www.debian.org/doc/manuals/maint-guide/dother.en.html)
* [Creating a Python Package](https://docs.python.org/2/distutils/setupscript.html)

## Installation

To install the package you need to run the following command from the directory containing the deb package:

`$ sudo dpkg --force-overwrite -i python-pycloud_0.2.0_all.deb`

(Change the version number to whatever the current version is).

If you do not have all of the required dependencies, you will get an error message indicating missing packages. To resolve this problem, execute the following command and then re-run the install command.

`$ sudo apt-get update`

`$ sudo apt-get -f install -o Dpkg::Options::="--force-overwrite"`

If Service VM migration is going to be enabled additional configuration steps are necessary: [Enabling VM Migration](https://github.com/SEI-AMS/pycloud/wiki/Enabling-VM-Migration).

To enable security, the additional configuration steps indicated in [Enabling Cloudlet Security](https://github.com/SEI-AMS/pycloud/wiki/Enabling-Cloudlet-Security) are required. 

Finally, if the adapter being used to connect to the network is not "eth0", the .ini files have to be modified (see location below), and the parameter "pycloud.network.adapter" has to be set to the adapter that is going to be connected to the network.

Pycloud can be later uninstalled running `sudo dpkg --remove python-pycloud`.

## Post-Installation Files and Folders

The installation process creates a new user called `pycloud` that is going to be running all pycloud processes.

The installation should create files/folders in the following places:
* `/etc/pycloud_manager.ini` – Main configuration file for pycloud Cloudlet Manager. This file specifies storage directories, MongoDB connection information, logging, and other parameters.
* `/etc/pycloud_api.ini` – Main configuration file for pycloud API. This file specifies storage directories, MongoDB connection information, logging, and other parameters.
* `/usr/share/python/python-pycloud/` - Installation directory for the pycloud runtime environment. It contains the pycloud executable scripts (`bin/pycloud-api` and `bin/pycloud-manager`) as well as all of the necessary python dependencies.
* `/var/pycloud` – Default directory for storing the pycloud VMs and APKs.
* `/usr/bin/pycloud` – Symlink to the pycloud enviroment’s pycloud executables. Placing a symlink here allows the user to simply run `$ pycloud-api` to start the API, or `$ pycloud-manager` to start the Manager.
* `/var/log/upstart/pycloud-manager.log` and `pycloud-api.log` – Log files where the console output of both apps is stored. 

## Starting Pycloud

Pycloud Cloudlet Manager and API start by default as a service (Upstart job). To start them, type `sudo start pycloud-manager` or `sudo start pycloud-api` (to start the Manager and API, respectively). These services will start automatically after each boot. In order to watch the console ouput of both apps, the log can be loaded with a command like `tail -f /var/log/upstart/pycloud-manager.log` .

It is possible, **though not recommended**, to run both apps in the foreground. First you have to ensure the service is not running with `sudo stop pycloud-manager` or `sudo stop pycloud-api`, and start it with `pycloud-manager` or `pycloud-manager` to start the API or the Manager, respectively. However, for this to work the user starting the apps has to be added to the kvm, libvirtd, freerad and plugdev groups. This can be done with the command `$ sudo adduser <username> <groupname>`. The user that is going to run pycloud will need to log-out and relog-in in order for the groups permission to take effect. If the system has been started as a service before, it may also be necessary to change the ownership of the /var/pycloud folder and its subfolders and files to the user executing the apps (which would be needed to be turned back to the pycloud user to start the apps again as services).

# 3. Using Pycloud

* Pycloud Cloudlet Manager: Open a browser window and go to http://127.0.0.1:9998 to access the Cloudlet Manager. The Cloudlet Manager will only be accessible locally (that is, from the same computer it is installed on).
* Pycloud API: the HTTP API will be available on port 9999. This will be used by the Cloudlet Client app, or another cloudlet-ready app.

In order to actually use a cloudlet, Service VMs must be created on the host. Please see [Service VMs](https://github.com/SEI-AMS/pycloud/wiki/Service-VMs) for more information on this.


