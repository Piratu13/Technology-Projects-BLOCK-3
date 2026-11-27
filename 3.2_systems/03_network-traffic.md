# Observing Network Traffic on Rapsberry Pi

## Task 1 --- Install tcpdump

Run:

    sudo apt install tcpdump

### Screenshot

<img width="1045" height="460" alt="image" src="https://github.com/user-attachments/assets/4fed1c91-be5a-40aa-8e41-3e419d1edd85" />


------------------------------------------------------------------------

## Task 2 --- Capture Network Traffic

Run:

    sudo tcpdump

Let the capture run for about 20 seconds.

### Screenshot


<img width="929" height="398" alt="image" src="https://github.com/user-attachments/assets/40e820d6-4940-4073-bae0-51f1bd16c14d" />


### Questions

1.  What types of traffic do you observe?

I observed NTPv4 client requests and server replies, which support
clock synchronisation. I also observed ARP requests and replies,
which map local IPv4 addresses to MAC addresses.


2.  Can you identify IP addresses?

Yes. My WSL interface used 192.168.63.199. Another local device
used 192.168.48.1. NTP traffic was exchanged with 91.189.91.113,
185.125.190.122, 185.125.190.121, and 91.189.91.112 on UDP port 123.

3.  Do you see DNS queries?

No DNS queries appeared in this capture. The packets shown were
NTP and ARP traffic.

### Reflection

Explain what network monitoring can reveal about system activity.

Network monitoring revealed background activity while I was not
actively browsing. I could see clock synchronisation requests,
responses, and local address discovery. The capture showed source
and destination addresses, ports, protocols, and packet timing.

------------------------------------------------------------------------

## Task 3 --- Security Discussion

### Questions

1.  Could sensitive information appear in network traffic?

Yes. Unencrypted traffic can expose information such as messages
or credentials. Even encrypted traffic can reveal metadata,
including IP addresses, timing, and packet sizes.

2.  Why is HTTPS important for protecting communications?

HTTPS encrypts HTTP communication, protects it against modification
in transit, and authenticates the server through certificate checks.

### Reflection

Describe what you learned about network visibility and security.

I learned that packet captures reveal communication patterns and
help identify the protocols a system uses. Encryption protects
application content while some network metadata remains visible.
