**Target Version**: pycloud 0.4.0+

There are two levels of security provided by a cloudlet: Wi-Fi-level authentication, authorization and encryption; and API-level authentication, authorization and encryption. Both require the Bootstrapping and Pairing processes to be followed in order to work properly (see TODO). 

Cloudlet Manager also has the possibility of requiring authentication to work.

# 1. Setting Credential and Key Generation Algorithms

By default, the system is set to use Secret Key Encryption (SKE) for the generation of credential and keys to be used in the Wi-Fi- and API-level authentication, authorization and encryption. SKE is a library based on OpenSSL. 

An alternative is to use Identity-Based Encryption (IBE). In IBE, public keys are based on arbitrary identifiers such as (1) any personal information, such as an email address, photo, phone number, postal address, (2) any terms and conditions, such as a policy, time, role, (3) anything relative to a particular entity such as domain name or IP address. Corresponding private keys are derived, at any time, by a trusted private key generator (PKG) or Key Generation Center (KGC). In summary, the public key is derived from an arbitrary data string, and the corresponding private key is created by binding this string with with the PKG private key (also called master secret). 

The advantage of using IBE with cloudlets is that it is a better fit for key generation and exchange in disconnected environments because (1) it does not require prior exchange of credentials, and (2) the the Android ID for the device can be used as the arbitrary data string in the IBE process. This also facilitates identity migration as Service VMs migrate to other cloudlets.

Because the IBE code falls under a different license agreement it cannot be distributed with the KD-Cloudlet code. If you are interested in using IBE you will have to download and build the IBE according to the instructions in [IBE Library Setup](https://github.com/SEI-AMS/pycloud/wiki/IBE-Library-Setup).

# 2. Wi-Fi Authentication, Authorization and Encryption

These configurations need to be performed BEFORE the Bootstrapping and Pairing processes are executed.

## Configuring the Router

The first step in configuring the network is to set up the router properly.

1. Enable WPA2-Enterprise security. The exact way of doing this depends on the router's web interface.

2. While enabling WPA2-Enterprise, parameters to configure the RADIUS server will be presented. The following is the way to configure these parameters:

   * **RADIUS Server IP address**: IP address of the Cloudlet Host machine.
   * **RADIUS Server port**: you can accept the default port, which is 1812.
   * **RADIUS shared secret**: you can choose any password you like, but you have to remember it because it has to be used as the password to configure the FreeRADIUS server as well. 

3. Reboot the router to ensure that the configuration is applied.

Keep in mind that setting Wi-Fi security to something other than WPA2-Enterprise will disable this type of authentication.

## Configuring FreeRADIUS to work with the Router

The following configuration must be done manually on the Cloudlet Host for the FreeRADIUS server.

1. Open the /etc/freeradius/clients.conf file for editing.

2. Add the following configuration entry anywhere in the file:

```
    client ROUTER_IP {
        secret	        = RADIUS_SHARED_SECRET
        shortname	= cloudlet-router
    }
```

   where you must change:

   * ROUTER_IP for the IP of the router.
   * RADIUS_SHARED_SECRET for the password you set up in the router's configuration as the RADIUS shared secret.
   * \t for a tab.

3. Restart FreeRADIUS with ``sudo restart freeradius`` .

## Configure Pycloud Manager

1. Open the Pycloud Manager configuration file (/etc/pycloud_manager.ini in the deployment environment or ./development_manager.ini in a development environment).

2. In the line with the key ``pycloud.pairing.ssid`` set the value to the SSID of the router.

3. If Pycloud Manager was running, restart it.

# 3. API Authentication, Authorization and Encryption

## Configure Pycloud API

API encryption is disabled by default. In order for it to work, the Bootstrapping and Pairing processes have to be followed first to set up the encryption keys (see TODO). To enable it, do the following:

1. Open the Pycloud API configuration file (/etc/pycloud_api.ini in a deployment environment, or ./development_api.ini in a development environment).

1. In the line with the key ``pycloud.api.encrypted`` set the value to ``true``.

1. Open the cloudlet.service file located at /etc/avahi/services folder.

1. Modify the ``encryption=disabled`` value to be ``encryption=enabled``

1. If Pycloud API was running, restart it.

## Configure Cloudlet Client or Cloudlet Ready Apps

Cloudlet Client and Cloudlet Ready Apps that use the latest (2.x+) client-lib library support API security but they have it disabled by default. In order to enable API security on these applications, find and click on a menu option called "Enable API encryption". The menu option will change to "Disable API encryption" when this is done, and can therefore be used to disable API security again.

# 4. Cloudlet Manager Authentication

To enable authentication for the Cloudlet Manager, which is disabled by default, do the following:

1. Open the Pycloud Cloudlet Manager configuration file (/etc/pycloud_manager.ini in a deployment environment, or ./development_manager.ini in a development environment).

2. In the line with the key ``pycloud.auth.enabled`` set the value to ``true``.

3. If Pycloud Cloudlet Manager was running, restart it.
