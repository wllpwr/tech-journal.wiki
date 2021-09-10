# Wireshark

## Summary

In this lab, we learned the basics of Wireshark to capture and analyze network traffic.

## Commands

The commands used in this lab were <code>ping</code>,<code>nslookup</code>, and <code>ip addr</code>.

## Problems

No problems were encountered in this lab. Everything was quite straightforward and simple. 

## Lab Specific Information

### What is a MAC address? What are its components?

A MAC address is a unique identifier that is assigned to your network device, whether that be your wireless card, your Ethernet adapter, etc. It has two components: the vendor ID, and your identifier.

The last three sections indicate the vendor ID, which tells you which manufacturer developed the device. These can indicate many different companies such as Intel, ASUS, or Apple. The other half of the address is the unique identifier, which differs from device to device. 

### Obtaining a MAC address

On Linux, you can use <code>ip addr</code> to obtain the MAC address for every interface on your machine. Using a tool like Wireshark, it's possible for you to obtain the MAC address of the router your network is using. 

### What is Wireshark?

Wireshark is a network packet analyzer. It allows you to capture packet data from a network, and view its data within its GUI. Simply open Wireshark, select the interface you want to capture data on, and watch as the packet data flows in. From there, you can filter out protocols you don't want to see, which comes in handy if you're only looking for one of a specific type. 

### Finding a protocol in Wireshark

In order to filter for a specific protocol in Wireshark, you can type the name of the protocol in the text bar at the top of the program.
