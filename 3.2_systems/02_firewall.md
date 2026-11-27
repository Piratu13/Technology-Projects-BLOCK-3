# Basic Firewall Configuration

## Task 1 --- Install the Firewall

Run:

    sudo apt install ufw

### Screenshot

<img width="1053" height="440" alt="image" src="https://github.com/user-attachments/assets/60f48ed1-64ce-425e-ac22-ec0a721d9d0e" />


------------------------------------------------------------------------

## Task 2 --- Enable the Firewall

Run:

    sudo ufw enable

### Screenshot

<img width="857" height="101" alt="image" src="https://github.com/user-attachments/assets/2b214293-40a8-437b-9572-049bef281064" />

    sudo ufw status verbose

### Screenshot

<img width="848" height="208" alt="image" src="https://github.com/user-attachments/assets/c51af09a-ddb8-4d65-ad9e-5fe306625023" />

    
### Questions

1.  What message appears after enabling the firewall?

UFW reports "Status: active" when I check its status.

2.  Why are firewalls important?

Firewalls control network traffic using rules. They help restrict
unwanted connections while allowing access to required services.

------------------------------------------------------------------------

## Task 3 --- Allow SSH Access

Run:

    sudo ufw allow ssh
    sudo ufw status

### Screenshot

<img width="878" height="220" alt="image" src="https://github.com/user-attachments/assets/dbfff8c8-d01a-4b97-9059-7ed9b6f04015" />


### Questions

1.  What rule was added?

The command sudo ufw allow ssh adds an incoming allow rule for
TCP port 22, the standard SSH port.

2.  Why must SSH be allowed?

Allowing SSH lets authorised users connect remotely when an SSH
server is running. Without an appropriate allow rule, the firewall
could block these connections.
### Reflection

Explain how firewalls help protect systems from unauthorised access.

I learned how to install UFW, add an SSH rule, and enable the
firewall. Checking its status confirmed that UFW was active.
Firewall rules help control access to services, and each allowed
connection should have a clear purpose.
