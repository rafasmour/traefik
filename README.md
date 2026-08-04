# Traefik

Traefik configuration for local development and a Cloudflare-backed production deployment.

## Production

Production uses Let's Encrypt DNS-01 validation through Cloudflare. The certificate requested by the dashboard router covers both the apex domain and all first-level subdomains.

1. Copy `.env.prod.sample` to `.env` and set its values.
2. Create a Cloudflare API token scoped to the domain's zone with `Zone:Read` and `DNS:Edit` permissions and set it as `CF_DNS_API_TOKEN`.
3. Point the apex and required subdomain DNS records at the server. Proxied (orange-cloud) records are supported.
4. Start Traefik:

   ```sh
   docker compose -f docker-compose.prod.yml up -d
   ```

When deploying through GitHub Actions, add the same token as the `CF_DNS_API_TOKEN` repository secret. Configure Cloudflare SSL/TLS encryption mode as **Full (strict)** after the certificate has been issued.

## Development

Prerequisites:

1. Docker Engine
2. dnsmasq configured for the development domain

Setup:

1. Copy `.env.dev.sample` to `.env` and set its values.
2. Run `./certs.sh` to create the local CA and a certificate for both `DOMAIN` and `*.DOMAIN` (tested on Fedora).
3. Install the generated CA certificate in the operating system/browser trust store.
4. Start Traefik:

   ```sh
   docker compose -f docker-compose.dev.yml up -d
   ```
