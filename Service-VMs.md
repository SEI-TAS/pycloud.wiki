# Services

## Services and Service VMs

Services are defined as capabilities that are remotely available to cloudlet-ready apps through a predefined port on a host machine (cloudlet). Each service has its own communication protocol and will typically be implemented as a server program that is listening on the predefined port. A service is uniquely identified by a Service ID that is used by cloudlet-ready apps when selecting the service that contains the capabilities that they require. The cloudlet-ready app has the responsibility of being able to understand the communication protocol used by the service as well as its interface.

A Guest VM that provides a Service is called a Service VM. Clients can query for available Services on cloudlets without having to know that it is provided by a Service VM.

## Service Repository and VM Images

Services are stored in a repository inside a Cloudlet so that they are available to clients that request access to them. When a mobile device wants to access a Service from a Cloudlet, it will first query nearby cloudlets to see if the Service is available. If found, the Cloudlet Server will then start the corresponding Service VM to provide the service to the client.

A Service in the repository is composed of:

* **Service Metadata:** Information describing the service that is stored in an internal database managed by the Cloudlet Manager.

    * There are two mandatory fields for a Service that are required in the Service Creation process: 

        * **Service ID (string):** unique identifier for the service; a recommendation is to use a reversed-URL string, similar to the ID used to identify Java packages

        * **Service Port (integer):** port on which the server, inside the VM, will be listening for connections

    * There are several optional fields:

        * **Version (string):** version number of the service

        * **Description (string):** text description of the service

        * **Tags (string):** tags that describe the service that are used by the service query capability

        * **Number of Clients Supported (integer):** number of clients that the server designed to support. If this is more than one, a Cloudlet server may use running Service VMs to serve multiple clients. Otherwise, it will spawn a separate Service VM for each client.

        * **Minimum Memory (MB) (decimal):** minimum amount of RAM that the Service requires in order to run properly

        * **Ideal Memory (MB) (decimal):** ideal amount of RAM space for this Service to run properly

* **VM Image:** corresponds to two image files – one for the disk image and one for the state/memory image – that contain a suspended Service VM. This VM Image is used to create a Service VM that provides access to the Service. In particular:

    * **Disk Image file (.qcow2):** qcow2 file containing an image of the hard drive of a Service VM. It contains the installed server files of the program that provides the service.

    * **VM State Image file (.lqs):** VM state image in the format that libvirt.save() generates when saving a memory image. The format is called Libvirt Qemu Saved (lqs) and includes both the description of the VM that was suspended, as well as the memory state of the VM. That memory state includes the running server listening on the defined port to provide the required service.

A VM Image contains a Service VM that is suspended in a state in which the server is running and waiting for connections. VM Images in the repository are read-only. A copy of the disk and saved state images are created each time a client wants access to the service (if there is no shareable running Service VM available). A running Service VM is loaded from this copy which provides the service defined in its metadata. When a Service VM is created from a VM Image, it is immediately started and ready to accept incoming Service requests.
