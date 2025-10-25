# Machine: Tusty

**OS:** linux

**1.** The **pwn3d** platform offers machines deployed via Docker or as images for Oracle VirtualBox / VMWare Workstation.  
This is a **Linux** machine deployed with Docker, so following the platform's setup steps we run:

```bash
$ unzip tusty.zip
$ bash auto_run.sh tusty.tar
```

![tusty_1.png](../../../img/pwn3d/very_easy/tusty_1.png)

This gives us the target IP: `172.17.0.2`; note it somewhere so you don't lose it.

---

**2.** With the IP, we begin the reconnaissance phase. The basic tool we use in most cases is [nmap](../../../../concepts/english_concepts/nmap.md).  
You can add several options to improve reconnaissance; the combination I use in most cases is:

```bash
$ nmap -p- --min-rate=5000 -sCV <IP>
```

Where:

- `nmap`: tool for network discovery and mapping.  
- `-p-`: scans all ports (1–65,535).  
- `--min-rate=5000`: sets the minimum packet rate nmap will send per second (speeds up the scan).

    > Warning: high values can cause false positives, trigger IDS/IPS, or drop packets on congested networks.
- `-sCV`: a practical combo that includes:
    - `-sC`: runs the default NSE scripts (useful to detect common info, simple vuln checks, banners, etc.)
    - `-sV`: performs service version detection (tries to identify software and versions for each open port).
- `IP`: target IP address (in this case `172.17.0.2`)

![tusty_2.png](../../../img/pwn3d/very_easy/tusty_2.png)

We find two services: `ssh` (port 22) and `http` (port 80).  
To continue with SSH we need credentials (username and password), which we don't have yet, so we start with the `http` service.

---

**3.** Visiting `http://172.17.0.2` in a browser we see:

![tusty_3.png](../../../img/pwn3d/very_easy/tusty_3.png)

Exploring the web page, near the end we find a "Leaderboard" table with three names: *jane*, *tomcat* and *adolf* — these may be useful later.

![tusty_4.png](../../../img/pwn3d/very_easy/tusty_4.png)

Further exploring, there is a "Contact" section with fields *Name*, *Email* and *Message*.  
We could try injecting [XSS](../../../../concepts/english_concepts/xss.md) payloads into the fields to execute JavaScript in the browser, or try [SQLi](../../../../concepts/english_concepts/sqli.md) to inject SQL and check whether the application interacts with a database; however, in this implementation the "Contact" section neither processes nor displays the submitted content, so it is not exploitable at the moment.

Finally, to complete the reconnaissance phase we can inspect the page source.  
Open it with `Ctrl+U` (or right-click → "Inspect" to open dev tools).

Examining the source revealed nothing noteworthy, so our page analysis ends here.  
The only relevant finding was the list of names. Since SSH is available, we can try a brute-force attack against that service using those names as candidate usernames.

**Note:** Brute-force attacks must be performed only in authorized environments for educational purposes; do not use them against production systems without explicit permission.

---

**4.** To perform the brute-force attack we'll use one of my favorite tools: [hydra](../../../../concepts/english_concepts/hydra.md), which quickly tests username/password combinations against many protocols (SSH, FTP, HTTP, SMTP, RDP, etc.).

In this case we will use the names we found on the page: create a file containing the three names, one per line. I use `nano` to create/edit the file and add the names.

![tusty_5.png](../../../img/pwn3d/very_easy/tusty_5.png)

With our user wordlist ready, we run `hydra` with the appropriate options:

```bash
$ hydra -L <user_wordlist> -P <password_wordlist> ssh://<IP>
```

Where:

- `hydra`: performs dictionary/brute-force attacks against network services.

- `-L <user_wordlist>`: file with a list of usernames (one per line). Hydra will try these as candidate accounts.  
    > You can also use `-l` if you want to test a single fixed username instead of a list.  
- `-P <password_wordlist>`: file with a list of passwords (one per line). Hydra will combine these with usernames to attempt authentication.  
    > You can also use `-p` if you want to test a single password instead of a list.  
- `ssh://<IP>`: service and target; here SSH at `<IP>`. You can include `:<port>` if SSH runs on a non-standard port (e.g. `ssh://10.10.10.5:2222`).

For `<user_wordlist>` we use the file we created with the names found on the page.

For `<password_wordlist>` we can use a wordlist with common passwords; in this case I used `/usr/share/metasploit-framework/data/wordlists/unix_passwords.txt`, which is a wordlist included with [Metasploit](../../../../concepts/english_concepts/metasploit.md) containing common Unix/Linux passwords (frequent passwords, patterns and variants).

![tusty_6.png](../../../img/pwn3d/very_easy/tusty_6.png)

Bingo! We obtained the credentials `user: jane` and `password: taylor`.  
Now we can log in to the SSH service.

---

**5.** With the credentials obtained, we will access the SSH service.  
Use the following command:

```bash
$ ssh <user>@<IP>
```

Where:

- `ssh`: SSH client/command to start a secure remote session on another host.  

- `user`: the account name on the remote system (in this case, `jane`)  
- `IP`: the target host address (IP or hostname; here `172.17.0.2`)

When prompted, enter the discovered password (`taylor`):

![tusty_7.png](../../../img/pwn3d/very_easy/tusty_7.png)

Now we are inside the target machine.  
Let's explore the system. First, list the current directory:

```bash
ls -la
```

We find the file `user.txt` (very common in these boxes, where two flags are expected: `user.txt` and `root.txt`), so we only need the root flag now. Let's go for it!

![tusty_8.png](../../../img/pwn3d/very_easy/tusty_8.png)

A highly recommended command to run is:

```bash
$ sudo -l
```

This command shows which commands we can run with **sudo** (and whether a password is required). It's useful to discover privileges the current user has and possible vectors to escalate to root.

![tusty_9.png](../../../img/pwn3d/very_easy/tusty_9.png)

Observe the last line: `(ALL : ALL) NOPASSWD: /opt/whoami.sh`:

- `(ALL : ALL)`: the command can be executed as any user (including root) and from any host.

- `NOPASSWD`: no password is required to run the command with `sudo`.  
- `/opt/whoami.sh`: the specific command/script that `jane` is allowed to run with `sudo`.

We can execute the script `/opt/whoami.sh` with `sudo`:

```bash
$ sudo /opt/whoami.sh
```

![tusty_10.png](../../../img/pwn3d/very_easy/tusty_10.png)

This simply prints `root`, confirming that running `/opt/whoami.sh` with `sudo` executes the script as the `root` user.

We use `cat` to show the file's contents. The script only runs the `whoami` command (which prints the effective user name of the current session/command).

Now we'll see if we can modify the file to run another command, for example `cat /root/root.txt` (the typical location of the root flag on these vulnerable machines). So, running:

```bash
$ ls -l /opt/whoami.sh

-rwxrwxrwx 1 root root 23 Oct 26 01:06 /opt/whoami.sh
```

What does this mean?

- `-rwxrwxrwx`: read, write and execute permissions for owner, group and others (mode 777).  

- `root root`: owner is root and group is root.  
- `/opt/whoami.sh`: file path.

Although the file is owned by `root`, anyone (including `jane`) can modify it because it is writable by others (`w` in the third triplet).

So, we will modify it. Again I use `nano` to edit:

![tusty_11.png](../../../img/pwn3d/very_easy/tusty_11.png)

I replaced the `whoami` command with `ls /root/` to list the contents of `/root/`. Running it yields:

```bash
$ sudo /opt/whoami.sh

root.txt
```

Indeed, the `/root/` directory contains `root.txt`, which should hold the missing flag. Now, to display the contents of `root.txt` we would change the command in `/opt/whoami.sh` again:

![tusty_12.png](../../../img/pwn3d/very_easy/tusty_12.png)

Bingo! We obtained both flags.  
Machine solved.