NitroShare uses IPv4 broadcast to send UDP packets to other devices on the local network. These packets include connection information, allowing the other devices to initiate transfers.

By default, all UDP packets are broadcast on port 40816 of every active network interface with an IPv4 broadcast address. Each packet is a JSON encoded object that resembles the following:

    {
        "uuid": "{9709d588-c1d0-4258-b55f-cc4eaea120e7}",
        "name": "MyMachine",
        "operating_system": "windows",
        "port": "40818",
        "uses_tls": false
    }