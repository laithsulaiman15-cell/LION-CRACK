# LION DNS — implementation plan

## Current state

- The LION Portal is published as a static GitHub Pages site:
  https://laithsulaiman15-cell.github.io/LION-CRACK/
- The portal is a web landing page. It is not a DNS server and does not automatically appear merely because a device uses a DNS resolver.
- No public DNS address is active yet.

## Fastest practical architecture

1. Keep GitHub Pages as the public portal website.
2. Provision a small VPS with a fixed public IPv4 address for the DNS service and portal-detection endpoint.
3. Register a domain (or a suitable subdomain under a domain we control) and create DNS records for the service.
4. Configure a maintained DNS service with explicit, limited records. Do not operate an unrestricted open recursive resolver.
5. For automatic portal display, implement a standards-based captive-portal flow only on a network the operator controls, using an HTTPS portal endpoint and valid certificate. DNS by itself cannot force arbitrary HTTPS websites to redirect.
6. Test on PS4 and PS5, then publish setup instructions and service status.

## Infrastructure required before activation

- A domain name under our control (or delegated subdomain).
- A VPS with a static public IP and supported inbound DNS/HTTPS ports.
- Administrative access to the domain's DNS zone and VPS.
- TLS certificate for the portal hostname.
- Monitoring, abuse controls, logging policy, and a documented shutdown/rollback procedure.

## Safety and reliability requirements

- Do not intercept, impersonate, or downgrade HTTPS destinations.
- Do not redirect all domains to the portal. Use an explicit allowlist and standards-based captive-portal detection.
- Do not publish a DNS IP until the service has been tested externally and is not an open resolver.
- Keep ordinary internet resolution working for domains not explicitly handled by the portal.
- Provide a clear opt-out and instructions to restore automatic DNS settings.

## Launch checklist

- [ ] Domain or delegated subdomain selected and controlled
- [ ] VPS provisioned and static IP confirmed
- [ ] DNS service configured with restricted behavior
- [ ] HTTPS portal hostname and certificate working
- [ ] Captive-portal detection tested on supported PlayStation browsers
- [ ] External DNS and abuse/security tests passed
- [ ] Public setup guide and status page published
