# Single-host SimSoccer runtime

This Compose stack runs the Next.js site, world API and simulation, Accounts
API, settlement API and worker, PostgreSQL, Redis, and Caddy on one Linux host.
PostgreSQL and Redis are private to the Compose network and persist in Docker
volumes. CloudFront is intended to terminate viewer HTTPS; Caddy routes
CloudFront origin requests by hostname/path over HTTPS using a DNS-validated
origin certificate.

This is a single-host design: host failure takes the whole application offline.
Docker volumes are not a backup. Before serving real users, configure and test
off-host PostgreSQL backups and host-volume recovery. Compose does not create
AWS resources; the CloudFormation template currently creates the host and
temporary source-artifact bucket. `aws-cloudfront.yaml` creates the original
public edge distribution, WAF WebACL, and private request-log buckets in
`us-east-1`. `aws-cloudfront-muizdev.yaml` creates a separate temporary edge
distribution for `muizdev.xyz` and reuses the existing WAF, leaving the
`uselog.xyz` distribution unchanged.

**Production traffic gate:** do not route real traffic until both viewer and
origin TLS are verified. The origin certificate uses DNS-01 validation; because
the DNS provider is not configured for API access, renewal requires manually
adding the new TXT challenge when Certbot requests it.

## Suggested AWS host and monthly estimate

The initial lower-cost candidate is `t4g.medium` in `eu-north-1` (2 vCPU,
4 GiB RAM) with the existing 200 GiB encrypted gp3 EBS volume. It is ARM64 and
uses standard CPU-credit mode to avoid surplus-credit charges; sustained CPU
demand can be throttled. `t4g.small` has only 2 GiB and is not the recommended
starting size for colocating the frontend, APIs, PostgreSQL, and Redis. The
application images are built for ARM64. This is a low-traffic candidate, not a
measured capacity guarantee; validate memory, CPU, and health under realistic
load before treating it as sufficient.

Using AWS's regional On-Demand price list queried 2026-12-06 and a standard
730-hour month, the estimated baseline is:

| Host | EC2 compute | 200 GiB gp3 | One public IPv4 | Baseline total |
|---|---:|---:|---:|---:|
| `t4g.small` (2 GiB; not recommended for the full colocated stack) | $12.56 | $16.72 | $3.65 | **$32.93/month** |
| `t4g.medium` (initial low-traffic candidate) | $25.11 | $16.72 | $3.65 | **$45.48/month** |
| `t4g.large` (8 GiB fallback) | $50.22 | $16.72 | $3.65 | **$70.59/month** |
| `t3.large` (x86 alternative) | $63.07 | $16.72 | $3.65 | **$83.44/month** |
| `m7i.large` (fixed performance) | $78.18 | $16.72 | $3.65 | **$98.55/month** |
| `m7i.xlarge` | $156.37 | $16.72 | $3.65 | **$176.74/month** |
| `m7i.2xlarge` (higher-headroom option) | $312.73 | $16.72 | $3.65 | **$333.10/month** |

The `$78.18` figure is the `m7i.large` compute charge alone, not its total
baseline. The `t4g.medium` estimate is about `$45.48/month` including the
existing disk and public IPv4. Both T-series choices are burstable; standard
CPU-credit mode avoids extra credit charges at the cost of throttling under
sustained load. Build and verify the images before resizing the running host;
move back to `t4g.large` if the all-in-one workload shows memory pressure,
failed health checks, or sustained CPU throttling.

These are list-price estimates before taxes, discounts, credits, and variable
usage. CloudFront pay-as-you-go has no fixed distribution fee; AWS currently
includes 1 TB of transfer out and 10 million HTTP/HTTPS requests per month in
its Always Free tier. Usage above that is billed by region and request type.
AWS WAF, which is attached to this distribution, is separate: through January
31, 2027, one WebACL, one rate-based rule, and one AWS managed rule group are
about $7/month plus $0.60 per million inspected requests. The `t4g.medium`
baseline plus that WAF configuration is about $52.48/month before request
charges and data transfer beyond the free allowance. CloudFront and WAF request
logs are stored in separate private, encrypted S3 buckets and expire after 30
days; their storage and log-delivery charges vary with traffic. CloudFront
access records omit cookies and query strings, and WAF logs redact authorization,
cookie, API-key, and query-string fields. Shield Advanced is not enabled. The
estimate also excludes EBS snapshots/backups, optional monitoring, and any paid
Solana RPC or email-provider plan. One public IPv4 is charged at
$0.005/hour. The estimate assumes a public subnet and direct instance
connectivity, so it includes no NAT Gateway, load balancer, RDS, managed Redis,
or Route 53 hosted zone. A basic VPC has no hourly VPC charge; NAT Gateways and
some optional networking features do. DNS remains at your cPanel provider.

AWS sources: [T4g](https://aws.amazon.com/ec2/instance-types/t4/),
[M7i and M7i-flex](https://aws.amazon.com/ec2/instance-types/m7i/),
[EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/),
[EBS pricing](https://aws.amazon.com/ebs/pricing/), and
[VPC pricing, including public IPv4](https://aws.amazon.com/vpc/pricing/).

## Host and DNS prerequisites

- Ubuntu 24.04 or another supported Linux host with Docker Engine and the
  Docker Compose v2 plugin.
- 200 GiB encrypted gp3 EBS storage for the OS, images, database, and Redis.
- A stable public IPv4 address. Do not expose PostgreSQL or Redis ports.
- Inbound TCP 80 and 443 to the host from CloudFront's managed origin-facing
  prefix list; the host does not accept direct public web traffic or SSH.
- Use `simsoccer.muizdev.xyz` and `api.simsoccer.muizdev.xyz` as the temporary
  website and API names. Keep the existing `simsoccer.uselog.xyz` and
  `api.simsoccer.uselog.xyz` names in parallel. Point both origin names,
  `origin.simsoccer.muizdev.xyz` and `origin.simsoccer.uselog.xyz`, at the
  host's Elastic IP; do not point either website or API name directly at it.

The ACM certificate for the temporary website and API aliases must be `ISSUED`
in `us-east-1`. The new origin needs a trusted TLS certificate for
`origin.simsoccer.muizdev.xyz`; this host uses Certbot DNS-01 validation. Deploy
the new edge template in `us-east-1`, passing the issued ACM certificate ARN
and the existing production WAF ARN. The distribution redirects viewers to
HTTPS, forwards the viewer `Host`, cookies, query strings, and headers,
disables caching, allows API methods, supports WebSockets, and attaches WAF
protections and AWS's managed security response headers policy.

After the new distribution is deployed, create CNAME records for
`simsoccer.muizdev.xyz` and `api.simsoccer.muizdev.xyz`, both pointing to its
`*.cloudfront.net` domain name. Keep the existing `uselog.xyz` aliases pointed
at their current distribution. Keep `origin.simsoccer.muizdev.xyz` pointed at
the host's Elastic IP. The DNS-01 origin certificate expires every 90 days;
add each renewal TXT challenge when Certbot requests it. On the production
host, the enabled `certbot.timer` uses `/usr/local/sbin/certbot-dns-wait` to
write the current TXT name and value to
`/var/lib/letsencrypt/simsoccer-origin-challenge.txt` and wait until public
resolvers can see it. Certbot then renews the certificate and runs its
configured `renew_hook` to restart Caddy.

## Verified temporary-domain deployment

As of 2026-12-09, CloudFront distribution `EW2FWZLUM3XZE` is deployed at
`d27264f8ctfoit.cloudfront.net`. The `simsoccer` and `api.simsoccer` CNAMEs
point to that target. `origin.simsoccer` remains an A record to
`16.16.22.41`; no root-domain or `uselog.xyz` records were changed. The viewer
certificate for the site and API names and the DNS-validated origin certificate
are issued; the origin certificate is valid through 2027-03-09.

The site and API hostnames return valid HTTPS responses. The deployed world API
currently reports `WAITING_FOR_SEASON` with the exact degraded reason
`No active leagues found in PostgreSQL.` Domain routing is working, but no
league or season was seeded as part of this domain migration.

## Configure without putting secrets in Git or chat

From this directory:

```bash
cp .env.example .env
chmod 600 .env
```

Set `SITE_DOMAIN` and `API_DOMAIN`, then generate distinct random values for
`POSTGRES_PASSWORD`, `REDIS_PASSWORD`, `ADMIN_PIN_PEPPER`, and
`AUTH_TOKEN_PEPPER` (at least 32 characters). Hex output from
`openssl rand -hex 32` is URL-safe for the database and Redis connection URLs.
Generate a new RSA signing JWK for `AUTH_PRIVATE_JWK` on the host using the
Accounts API's installed `jose` package. Keep the private JWK and all provider
credentials only in this mode-600 file or a protected secret store.

Configure a verified Resend sender with `RESEND_API_KEY` and `EMAIL_FROM`.
The deployment targets Solana mainnet, but `SOLANA_PAYMENTS_ENABLED` remains
`false` by default. Configure a dedicated mainnet RPC URL before starting the
backend. Before enabling payments, independently verify the treasury address
and payment flow; withdrawals/redemptions are not implemented by this project.

## Build and start

```bash
docker compose config --quiet
docker compose build
docker compose up -d
docker compose ps
```

The world backend applies versioned migrations at startup. The
`ALLOW_PRODUCTION_MIGRATIONS=true` setting is scoped to that service because
the database hostname is the Compose service name, and the repository's
migration guard otherwise blocks non-local database hosts. Never set the world
reset or unsafe-seed flags to true for routine startup.

For a clean world, first verify all services are healthy and confirm the
database is the new empty database, then seed one season manually:

```bash
docker compose exec -e ALLOW_UNSAFE_DB=true backend node dist/football/seed.js 'Season 1'
```

The seed command creates initial league/world data and a demo admin-role user
with a play-money wallet. It does not configure the separate admin PIN
credential. Bootstrap that credential interactively on the host with
`docker compose exec backend node dist/admin/bootstrap.js`; do not put the PIN
in `.env`, command-line arguments, logs, or chat.

Inspect health and logs without printing environment values:

```bash
docker compose ps
docker compose logs --tail=100 backend accounts settlement frontend caddy
```

Only Caddy publishes ports 80 and 443. The database, Redis, and application ports are not
published to the host. Caddy serves the website on `SITE_DOMAIN`; on
`API_DOMAIN`, it routes account/auth paths to Accounts API, settlement paths
to Settlement API, and remaining API/WebSocket requests to the world backend.
The frontend's public API and WebSocket URLs are build-time values, so rebuild
the frontend after changing either domain.

Current pricing: [CloudFront](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/)
and [AWS WAF](https://aws.amazon.com/waf/pricing/).
