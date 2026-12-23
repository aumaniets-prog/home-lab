# 2. Running a web server with nginx

**Goal:** serve a page from `srv1` and see what a stopped service looks like from both sides.

## Installation

```bash
sudo apt install -y nginx
systemctl status nginx
```

The status shows `active (running)`, and `enabled` means nginx starts with the server.

I replaced the default page:

```bash
echo "<h1>Server Andrii</h1>" | sudo tee /var/www/html/index.html
```

`sudo echo ... > file` would not work here: the redirect is done by my own
shell, which has no write access to that folder. `sudo tee` does the writing as root.

## Stopping it on purpose

```bash
sudo systemctl stop nginx
```

| Where I looked | What I saw |
|---|---|
| Browser on Windows | `Unable to connect` |
| `systemctl status nginx` | `inactive (dead)` |
| SSH | Still working |

![Browser error while nginx is stopped](../images/browser-nginx-stopped.png)

The server itself was fine and only the service was down. That is a useful
distinction: if SSH works but the site does not, check the service first.

```bash
sudo systemctl start nginx
systemctl status nginx
```

![Stopping and starting nginx](../images/nginx-stop-start.png)
