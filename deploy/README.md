# Single-host SimSoccer runtime

This Compose stack runs the Next.js site, world API and simulation, Accounts
API, settlement API and worker, PostgreSQL, Redis, and Caddy on one Linux host.
PostgreSQL and Redis are private to the Compose network and persist in Docker
volumes. CloudFront is intended to terminate viewer HTTPS; Caddy routes
CloudFront origin requests by hostname/path.

This is a single-host design: host failure takes the whole application offline.
Docker volumes are not a backup. Before serving real users, configure and test
off-host PostgreSQL backups and host-volume recovery. Compose does not create
AWS resources; the CloudFormation template currently creates the host and
temporary source-artifact bucket only.

**Production traffic gate:** the current Caddy origin listener is HTTP-only.
CloudFront's certificate protects browser-to-CloudFront traffic, not the
CloudFront-to-EC2 hop. Do not send authentication, account, or payment traffic
through this origin until that hop is protected with TLS or another private,
authenticated transport.

## Suggested AWS host and monthly estimate

The budget-sized selection is `t4g.large` in `eu-north-1` (2 vCPU, 8 GiB RAM)
with a 200 GiB encrypted gp3 EBS volume. It is ARM64 and uses standard CPU-credit
mode to avoid surplus-credit charges; sustained CPU demand can be throttled.
The existing application images must be rebuilt for ARM64 before they can run
on this host. This is a low-traffic starting point, not a measured capacity
guarantee for the simulation and colocated database.

Using AWS's regional On-Demand price list queried 2026-12-06 and a standard
730-hour month, the estimated baseline is:

| Host | EC2 compute | 200 GiB gp3 | One public IPv4 | Baseline total |
|---|---:|---:|---:|---:|
| `t4g.large` (selected budget option) | $50.22 | $16.72 | $3.65 | **$70.59/month** |
| `t3.large` (x86 alternative) | $63.07 | $16.72 | $3.65 | **$83.44/month** |
| `m7i.large` (fixed performance) | $78.18 | $16.72 | $3.65 | **$98.55/month** |
| `m7i.xlarge` | $156.37 | $16.72 | $3.65 | **$176.74/month** |
| `m7i.2xlarge` (higher-headroom option) | $312.73 | $16.72 | $3.65 | **$333.10/month** |

The `$78.18` figure is the `m7i.large` compute charge alone, not its total
baseline. The selected `t4g.large` is below the approximate $78 monthly target
including the host disk and public IPv4. Both T-series choices are burstable;
standard CPU-credit mode avoids extra credit charges at the cost of throttling
under sustained load. The ARM image build is required before switching the
running host.

These are list-price estimates before taxes, discounts, credits, and variable
usage. They exclude CloudFront requests and data transfer, internet data
transfer above AWS's aggregate monthly free allowance, EBS snapshots/backups,
optional monitoring, and any paid Solana RPC or email-provider plan. One public
IPv4 is charged at $0.005/hour. The estimate assumes a public subnet and direct
instance connectivity, so it includes no NAT Gateway, load balancer, RDS,
managed Redis, or Route 53 hosted zone. A basic VPC has no hourly VPC charge;
NAT Gateways and some optional networking features do. DNS remains at your
cPanel provider.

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
- Inbound TCP 80 to the host from CloudFront's managed origin-facing prefix
  list; the host does not accept public HTTPS or SSH.
- Use `simsoccer.uselog.xyz` for the website and
  `api.simsoccer.uselog.xyz` for the API. Do not point either hostname directly
  at the host's Elastic IP.

Request an ACM certificate in `us-east-1` for both hostnames, add ACM's DNS
validation CNAME records in cPanel, and wait for the certificate to become
`ISSUED` before creating the CloudFront distribution. The distribution should
redirect viewers to HTTPS, forward the viewer `Host`, cookies, query strings,
and headers, disable caching, allow API methods, and support WebSockets. After
the distribution is deployed, create CNAME records for both hostnames pointing
to its `*.cloudfront.net` domain name.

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

Only Caddy publishes port 80. The database, Redis, and application ports are not
published to the host. Caddy serves the website on `SITE_DOMAIN`; on
`API_DOMAIN`, it routes account/auth paths to Accounts API, settlement paths
to Settlement API, and remaining API/WebSocket requests to the world backend.
The frontend's public API and WebSocket URLs are build-time values, so rebuild
the frontend after changing either domain.
