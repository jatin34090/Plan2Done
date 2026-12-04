# Plan2Done host Nginx and HTTPS setup

These files configure the VPS host's Nginx (not a Docker Nginx container). They proxy the web app to `127.0.0.1:3000` and the API to `127.0.0.1:4000`.

The DNS A record `plan2done` points to `187.127.152.7`, so the site hostname is `plan2done.jatsolutions.in`.

## 1. Copy the config files to the VPS

From the project root in PowerShell:

```powershell
scp -i "$env:USERPROFILE\.ssh\plan2done_deploy" deploy/nginx/plan2done-bootstrap.conf jatin@187.127.152.7:/home/jatin/
scp -i "$env:USERPROFILE\.ssh\plan2done_deploy" deploy/nginx/plan2done-ssl.conf jatin@187.127.152.7:/home/jatin/
scp -i "$env:USERPROFILE\.ssh\plan2done_deploy" deploy/nginx/reload-nginx.sh jatin@187.127.152.7:/home/jatin/
```

## 2. Install Certbot

On the VPS, check `certbot --version`. If Certbot is missing, install it using the official Certbot instructions for Ubuntu. The standard webroot flow below issues a certificate for the DNS hostname.

Create the ACME webroot and enable the temporary HTTP-only configuration:

```bash
sudo mkdir -p /var/www/certbot/.well-known/acme-challenge
sudo install -m 0644 /home/jatin/plan2done-bootstrap.conf /etc/nginx/sites-available/plan2done
sudo ln -sfn /etc/nginx/sites-available/plan2done /etc/nginx/sites-enabled/plan2done
sudo nginx -t && sudo systemctl reload nginx
```

Ensure inbound TCP ports 80 and 443 are allowed by the VPS firewall. Verify the challenge webroot is served before requesting a certificate:

```bash
echo ready | sudo tee /var/www/certbot/.well-known/acme-challenge/check
    curl http://plan2done.jatsolutions.in/.well-known/acme-challenge/check
```

The response should be `ready`. Request the domain certificate (replace the email with an address you monitor):

```bash
sudo certbot certonly \
  --webroot --webroot-path /var/www/certbot \
  -d plan2done.jatsolutions.in \
  --agree-tos --non-interactive \
  --email YOUR_EMAIL_ADDRESS
```

## 3. Enable HTTPS and automatic Nginx reloads

After Certbot succeeds, install the final HTTPS configuration and renewal hook:

```bash
sudo install -m 0644 /home/jatin/plan2done-ssl.conf /etc/nginx/sites-available/plan2done
sudo install -m 0755 /home/jatin/reload-nginx.sh /etc/letsencrypt/renewal-hooks/deploy/plan2done-reload-nginx
sudo nginx -t && sudo systemctl reload nginx
```

Certbot's scheduled renewal will run the executable deploy hook after a successful renewal. Verify the renewal setup:

```bash
sudo certbot renew --dry-run
systemctl list-timers | grep -i certbot
```

Visit `https://plan2done.jatsolutions.in/` to confirm HTTPS. Keep the existing Docker deployment ports aligned with the upstream ports in the Nginx files.
