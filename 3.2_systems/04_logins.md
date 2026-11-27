# Detecting Suspicious Activity

## Objective

Learn about **detective security controls**.

---

## Step 1 – View authentication logs

```bash
sudo cat /var/log/auth.log
```

<img width="1089" height="344" alt="image" src="https://github.com/user-attachments/assets/ca69f267-c1c8-42d3-ba34-214cc86b3fcd" />


## Step 2 – Search for login attempts
```bash
grep "Failed password" /var/log/auth.log
```

<img width="1098" height="77" alt="image" src="https://github.com/user-attachments/assets/d66f5bf9-6bf2-4391-9ae4-6ffb3cdf0692" />


## Step 3 – View recent logins
```bash
last
```


<img width="827" height="140" alt="image" src="https://github.com/user-attachments/assets/d6af7456-acc8-4cbf-87de-2d3b1aa5a192" />

After installing wtmpdb, I ran last -n 10 and retried with sudo.
Both attempts reported that /var/log/wtmp.db could not be opened.
I therefore could not retrieve recent login history using last.

I inspected /var/log/auth.log successfully. It showed user sessions
and sudo commands. Searching for "Failed password" returned no
matching entries in the current file.

## Questions
- What information appears in authentication logs?

My logs show timestamps, the computer name, usernames, session
openings and closings, and commands executed using sudo.
For example, they recorded my firewall configuration commands.

- Why are logs important in cybersecurity?

Logs provide a record of activity that helps administrators
investigate incidents, trace changes, and identify unusual access.

- What might indicate suspicious activity?

Repeated authentication failures, unexpected accounts, unfamiliar
remote addresses, or unexplained administrative commands could
require investigation. My search found no entries containing
"Failed password" in the current auth.log file. This search alone
cannot establish that all activity was legitimate.

## Deliverables
Include screenshots of:
- authentication logs
- failed login search results
