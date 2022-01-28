## PAN Python SDK Installation

PAN-OS SDK for python is a package to help interact with the Palo Alto Networks devices without the need to understand the XML schema used to store configuration objects. The SDK mimics the CLI and GUI functionality.

To use the SDK you will first need to install it: `pip install pan-os-python`

Verify the SDK is installed by running the command: `pip freeze`. If successfully installed you will see similar entries:
 *  **pan-os-python==1.6.0**
 *  **pan-python==0.16.0**.    

Note our version number might be different from the ones shown.

Once the SDK is installed it's ready to use. Now let's move to actually using it!

## Firewall Authentication

### Login into a Firewall Using Username and Password

    from panos import firewall

    # Instantiate a firewall specifying the hostname and credentials; this also initiates a connection to the firewall
    fw = firewall.Firewall(hostname="192.168.0.1", api_username="admin", api_password="admin")

### Login into a Firewall VSYS Using Username and Password

    from panos import firewall

    # Instantiate a firewall specifying the hostname and credentials; this also initiates a connection to the firewall
    vsys = firewall.Firewall(hostname="192.168.0.1", api_username="admin", api_password="admin", vsys="vsys4")

### Login into a Firewall Using API Key

    from panos import firewall

    # Instantiate a firewall specifying the hostname and credentials; this also initiates a connection to the firewall
    fw = firewall.Firewall(hostname="192.168.0.1", api_key="APIKEY")

## Panorama Authentication

### Login into Panorama Using Username and Password

    from panos import panorama

    # Instantiate a panorama specifying the hostname and credentials; this also initiates a connection to the panorama
    pano = panorama.Panorama(hostname="172.16.0.1", api_username="admin", api_password="admin")


### Login into Panorama Using API Key

    from panos import panorama

    # Instantiate a panorama specifying the hostname and credentials; this also initiates a connection to the panorama
    pano = panorama.Panorama(hostname="172.16.0.1", api_key="APIKEY")
 

TIP: Once you have logged into the firewall it's best practice to run a command just to test that all is well. For example: 
    print(fw.op('show system info', xml=True))

