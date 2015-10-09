There are two levels of security provided by a cloudlet: Wi-Fi level authentication, authorization and encryption; and API level authentication, authorization and encryption. Both require the Bootstrapping and Pairing processes to be followed in order to work properly (see TODO). 

# Wi-Fi Authentication, Authorization and Encryption

These configurations need to be performed BEFORE the Bootstrapping and Pairing processes are executed.

## Configuring the Router

The first step in configuring the network is to set up the router properly.

1. Enable WPA2-Enterprise security. The exact way of doing this depends on the router's web interface.

2. While enabling WPA2-Enterprise, parameters to configure the RADIUS server will be presented. The following is the way to configure said parameters:

   * **RADIUS Server IP address**: input here the IP address of the Cloudlet Host machine.
   * **RADIUS Server port**: you can leave the default port, which is 1812.
   * **RADIUS shared secret**: you can choose any password you like, but remember it since this is a password that has to be configured on the FreeRADIUS server as well. 

3. Reboot the router to ensure the configuration is applied.

Conversely, setting Wi-Fi security to something other than WPA2-Enterprise will disable this type of authentication.

## Configuring FreeRADIUS to work with the Router

The following configuration must be manually done on the Cludlet Host for the FreeRADIUS server.

1. Open the /etc/freeradius/clients.conf file for editing.

2. Add anywhere on the file the following configuration entry:

   ```
client ROUTER_IP {
\t secret		= RADIUS_SHARED_SECRET
\t shortname	= cloudlet-router
}
```

   where you must change:

   * ROUTER_IP for the IP of the router.
   * RADIUS_SHARED_SECRET for the password you set up in the router's configuration as the RADIUS shared secret.
   * \t for a tab.

3. Restart FreeRADIUS with ``sudo restart freeradius`` .

# Configure Pycloud Manager

1. Open the Pycloud Manager configuration file (/etc/pycloud_manager.ini in a deployment, ./development_manager.ini in a development environment).

2. In the line with the key ``pycloud.pairing.ssid`` set the value to the SSID of the router.

3. If Pycloud Manager was running, restart it.

# API Authentication, Authorization and Encryption

## Configure Pycloud API

1. Open the Pycloud API configuration file (/etc/pycloud_api.ini in a deployment, ./development_api.ini in a development environment).

2. Ensure that the line with the key ``pycloud.api.encrypted`` has the value ``true``.

3. If Pycloud API was running, restart it.

Conversely, changing the value of the indicated parameter to ``false`` will disable API authentication, authorization and encryption on the cloudlet.

## Configure Cloudlet Client or Cloudlet Ready Apps

Cloudlet Client and Cloudlet Ready Apps that use the latest client-lib library have API security enabled by default. In order to disable API security on these applications, find and click on a menu option called "Disable API encryption". The menu option will change to "Enable API encryption" when this is done, and can therefore be used to re-enable API security.