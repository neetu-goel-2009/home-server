# Publish websites through Cloudflare Tunnel

The networking stage is configured for three placeholder sites: `365code.in` is served by the `site1` Nginx container, `harimaati.com` by `site2`, and `tallyxpert.com` by `site3`. Caddy routes on the HTTP Host header. Cloudflare terminates public HTTPS and sends requests through the remotely managed tunnel to `http://caddy:80` on the private Docker network. This requires no router port forwarding or public web ports on the server.

## Configure Cloudflare

1. Add each domain to the same Cloudflare account. At the registrar, replace its nameservers with the pair Cloudflare assigns, then wait until Cloudflare reports the zone as active.
2. In Cloudflare Zero Trust, create a **remotely managed** tunnel and install/run instructions are not needed; the server runs the `cloudflared` container.
3. In the tunnel's **Published application routes** (or Public Hostnames) add:

   | Hostname | Service |
   |---|---|
   | `365code.in` | `http://caddy:80` |
   | `harimaati.com` | `http://caddy:80` |
   | `tallyxpert.com` | `http://caddy:80` |

   Cloudflare creates/uses the DNS records for the tunnel. Remove any old root `A` or `AAAA` records that point to a previous host, such as GoDaddy parking, and do not point records at the home's public IP. If you also want `www` hostnames, add them as separate published routes and add them to both Ansible hostname lists first.
4. Set the zone's SSL/TLS mode to **Full** (the origin is reached over the tunnel); enable **Always Use HTTPS** if desired. Cloudflare serves the public certificate.
5. Copy the tunnel token from Cloudflare. Treat it as a password.

## Configure and deploy the server

1. Check `website_sites` and `cloudflare_tunnel_ingress` in `inventory/group_vars/all.yml`. Keep the hostname sets identical. Change the `image` values to pinned images for real applications, and set each private upstream to the application service and port on `home-proxy`. The current Nginx sites are placeholders.
2. Install the actual static site files on the server under `/srv/data/apps/site1`, `/srv/data/apps/site2`, and `/srv/data/apps/site3` (these directories are mounted read-only into Nginx). The networking role creates a sample `index.html` only if no index exists. For dynamic apps, replace the Nginx service definition in `roles/caddy/templates/compose.yml.j2` with the app's Compose service and set the matching `website_sites[].upstream`; do not publish host ports.
3. Copy and encrypt the Vault file, then store the tunnel token there:

   ```bash
   cp secrets/vault.example.yml secrets/vault.yml
   ansible-vault encrypt secrets/vault.yml
   ansible-vault edit secrets/vault.yml
   ```

   Set `cloudflare_tunnel_token` to the real token. Keep `secrets/vault.yml` encrypted and never paste the token into inventory or a command line.
4. Set `cloudflare_tunnel_enabled: true` in `inventory/group_vars/all.yml`.
5. From the repository root, preview and inspect the networking stage:

   ```bash
   scripts/deploy.sh networking --check
   ```

   The script requests the Vault password and sudo password. Confirm the rendered Caddy routes, image/upstream configuration, and tunnel routes before applying.
6. Apply the reviewed stage:

   ```bash
   scripts/deploy.sh networking --apply
   ```

   This runs check mode again and then applies Caddy and cloudflared. It does not configure Cloudflare account routes or nameservers for you.

## Verify

- In Cloudflare, confirm the tunnel connector is **Healthy** and all three published routes target `http://caddy:80`.
- From a device outside the home network, open `https://365code.in`, `https://harimaati.com`, and `https://tallyxpert.com`; check that each shows the intended, distinct site and a valid certificate.
- On the server, `docker compose -f /etc/home-server/caddy/compose.yml ps` and `docker compose -f /etc/home-server/cloudflared/compose.yml logs --tail=100` can help diagnose service or route errors.
- Confirm the router has no inbound 80/443 forwarding configured and that PostgreSQL, Ollama, and SSH are not published publicly.

To add a domain, add its hostname/upstream/image to `website_sites`, add the same hostname and `http://caddy:80` to `cloudflare_tunnel_ingress`, create the matching Cloudflare published route, place its content under `/srv/data/apps/<upstream-service>`, then preview and apply the networking stage.
