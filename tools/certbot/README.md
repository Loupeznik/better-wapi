# Certbot certificate create/renew hook

A hook for certbot to create/renew TLS certificates using DNS challenge via Better WAPI.

## Usage

```bash
pip3 install -r requirements.txt
```

```bash
sudo certbot certonly --manual --preferred-challenges dns \
--manual-auth-hook "./certbot_renew_hook.py deploy_challenge" \ 
--manual-cleanup-hook "./certbot_renew_hook.py clean_challenge" \
-d '*.example.com'
```

Note that the Better WAPI `.env` file needs to be present in the same directory as the hook script.

## DNS propagation

After the last challenge record is created, the hook polls every WEDOS authoritative nameserver (`ns.wedos.cz`, `ns.wedos.eu`, `ns.wedos.com`, `ns.wedos.net`) until all of them serve every challenge token, then waits a further `DNS_SETTLE_WAIT` seconds so anycast nodes in other regions catch up before Let's Encrypt validates. Multiple tokens on the same name (e.g. `example.com` and `*.example.com`) are all tracked.
