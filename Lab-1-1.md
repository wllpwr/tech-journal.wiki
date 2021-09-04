# Tech Journal Lab 1-1

## Summary

In this lab, we came to understand how to use basic networking tools to interact with various networks, servers, and interfaces.

## Commands

Refer to Command Info.

## Problems

I wasn't able to ping the default gateway in the lab since I wasn't on the lab's Ethernet. The way I went about doing it was correct, but my setup was just a little different. 

## Lab Specific Information

### Command Info

#### ip / ifconfig

The <code>ip</code> and <code>ifconfig</code> tools are the Unix versions of the Windows command <code>ipconfig</code>. Both of these commands are used to show and manipulate network devices and interfaces within the system. <code>ip</code> was created to replace the <code>ifconfig</code>, and as such contains many more features and is overall more powerful.

For the sake of simplicity, we're just covering <code>ip</code>. In this lab, I was able to use ip to fetch IP address, physical address, gateway, subnet, and routing info. Most of this info is available through <code>ip addr</code>, while things like the routing info can be found using <code>ip route</code>.

#### ping

The <code>ping</code> tool is primarily used to check the connectivity between your local machine and an external address. Basic usage of <code>ping</code> is extremely simple -- just type <code>ping \<address\></code>. Pinging an online external address will return a handshake result, signifying that the target machine is online and functioning. In addition, you can also use <code>ping</code> to check if a machine is dropping packets, which may lead to an unstable connection.

#### traceroute

<code>traceroute</code> does exactly what the name describes: it traces the route from your machine to the destination address. Giving traceroute an address will cause it to print back each server it hit before finally reaching the final server address.

#### nslookup

<code>nslookup</code> queries for DNS server information, and can get an IP address from a domain name. 


### Opening a terminal

#### Linux

On Linux, I have Ctrl+Alt+T set to open a new terminal window.

#### Windows

My favorite way to open a command prompt window is Win+R, then typing cmd, and pressing enter. No mouse needed.