# ARP
## Summary
In this lab, we analyzed ARP packets to discern their function and use.

## Commands
<code>arp -d</code> was used to delete entries from the ARP cache, so our machines would regrab the requests, and its packets could be analyzed. 

## Problems
No problems were encountered during this lab.

## Lab Specific Notes

# Linux
Wiping ARP cache is a little bit more in-depth. You cannot simply just <code>arp -d</code>, as it will ask for a hostname to remove. At this point, use the bare <code>arp</code> command to check the cache, and delete the entries one by one. 

# Windows