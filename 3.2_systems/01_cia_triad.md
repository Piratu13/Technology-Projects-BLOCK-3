# Exploring the CIA Triad

## Objective

Understand the **Confidentiality, Integrity and Availability (CIA)** principles using practical tasks on a Raspberry Pi.

---

# Part 1 – Confidentiality

1. Create a confidential file.

    ```bash
    nano secrets.txt
    ```

1. Write some confidential information.

1. Save the file.

1. Now restrict access:
    ```bash
    chmod 600 secrets.txt
    ```
1. Check permissions:
    ```bash
    ls -l secrets.txt
    ```

    <img width="597" height="184" alt="image" src="https://github.com/user-attachments/assets/dbfb1fd6-9763-4892-be70-e5bd507fbe6e" />


**Questions**
- Who can read this file?

The owner can read and write the file. Other ordinary users have
no permissions on it. Root can access it using administrative privileges.

- How does file permission protect confidentiality?

Setting permissions to 600 restricts access to the owner, helping
prevent other ordinary users from reading confidential information.

## Part 2 – Integrity

1. Create a hash of the file.
    ```bash
    sha256sum secrets.txt
    ```
    What does "hash" do?

A hash function calculates a fixed-length value from a file's contents.
We can compare hashes to check whether the contents have changed.

1. Save the output.

1. Modify the file.
    ```bash
    nano secrets.txt
    ```

1. Run the hash again.

<img width="807" height="164" alt="image" src="https://github.com/user-attachments/assets/b3002b3c-989a-4c62-a150-b870e4ae5393" />



** Questions**
- Did the hash change?

Yes. After I edited and saved secrets.txt, its SHA-256 hash changed.

- Why do security systems use hashing?

Security systems compare a file's current hash with a trusted reference
hash to detect changes, such as accidental corruption or tampering.

# Part 3 – Availability

1. Check system uptime:
    ```bash
    uptime
    ```

1. List running processes:
    ```bash
    top
    ```
<img width="898" height="689" alt="image" src="https://github.com/user-attachments/assets/3bcc2067-23d1-473d-bce0-3fa1c226942c" />

**Questions**
- Why is system uptime important?

Uptime shows how long the system has been running since it started.
It helps monitor continuity and investigate restarts. Individual
services also need checking because they can fail while the system
continues running.

- What happens if a system is unavailable?

Users may be unable to access files, applications, or services.
This can interrupt work and delay tasks until access is restored.

## Deliverables
Include:
- Screenshot of file permissions
- Screenshot of hash results
- Answers to questions
- Reflection
    >Explain how this activity demonstrated the CIA triad.
