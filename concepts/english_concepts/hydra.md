# hydra

**Description:**  
Hydra is a brute-force / dictionary attack tool focused on network services. It automatically tests combinations of usernames and passwords against protocols such as SSH, FTP, HTTP (basic auth and forms), SMTP, RDP, and others.

**Purpose:**  
Detect weak or compromised credentials by massively testing username/password pairs using wordlists. It is used in security assessments and in controlled learning environments to verify password strength.

**Basic operation and usage:**  
Hydra takes a list of usernames and a list of passwords and combines them to attempt authentication against a target service. It supports concurrency (threads), timing controls, and options to stop on the first successful credential.

**Usage examples:**
```bash
# Use a list of users and a list of passwords against SSH
hydra -L users.txt -P passwords.txt ssh://10.10.10.5

# Test a single user with a wordlist
hydra -l alice -P passwords.txt ssh://10.10.10.5

# Adjust concurrency (threads)
hydra -t 4 -L users.txt -P passwords.txt ssh://10.10.10.5
```

**Precautions and best practices:**  
- Run only against targets for which you have explicit authorization.  
- Adjust concurrency and speed to avoid account lockouts, triggering IDS/IPS, or degrading the service.  
- Document and report results responsibly.