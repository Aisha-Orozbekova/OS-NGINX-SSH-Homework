# My First Web Server: SSH & NGINX

- **Student:** Aisha Orozbekova
- **Group:** SCA-25C
- **Course:** Operating System and Environment
- **Platform:** Ubuntu 26.04.1 LTS in Oracle VirtualBox

---

## 1. SSH connection

I connected to my own virtual machine with `ssh localhost`.

![SSH connection](screenshots/01-ssh-connect.png)

## 2. Linux commands over SSH

I ran `whoami`, `hostname` and `pwd`.

| Command    | Result             |
|------------|--------------------|
| `whoami`   | `aisha`            |
| `hostname` | `aisha-VirtualBox` |
| `pwd`      | `/home/aisha`      |

![Linux commands](screenshots/02-ssh-commands.png)

Then I ended the SSH session with `exit`:

![SSH exit in VirtualBox](screenshots/03-ssh-exit-virtualbox.png)

## 3. NGINX is running

I checked the NGINX version with `nginx -v` (nginx/1.28.3) and the service status with `sudo systemctl status nginx`. The service is **active (running)**.

![NGINX running](screenshots/04-nginx-running.png)

## 4. Creating the website

I created the page with `sudo nano /var/www/html/index.html`. The code is in [index.html](index.html).

![Editing index.html](screenshots/05-edit-index-html.png)

## 5. Testing the website

**From the terminal:** `curl http://localhost` returned my HTML code.

![curl test](screenshots/06-curl-test.png)

**In the browser:** I opened `http://localhost` in Firefox inside Ubuntu.

![Website in browser](screenshots/07-website-browser.png)

---

## Explanation

**SSH** (Secure Shell) is a protocol for secure remote connection to a computer. It encrypts the connection, so I can safely run commands on another machine. I connected with `ssh localhost` and ran `whoami`, `hostname` and `pwd`.

**NGINX** is a web server. It receives requests from browsers and sends them web pages. My page is stored in `/var/www/html/index.html`.

**Testing:** I checked my website in two ways: with `curl http://localhost` in the terminal, which showed my HTML code, and by opening `http://localhost` in Firefox, where my page was displayed.
