# MeshCentral Docker Stack

A secure, production-ready Docker Compose stack for [MeshCentral](https://meshcentral.com/), featuring Traefik as the reverse proxy, CrowdSec for intrusion prevention, optional Prometheus + Grafana monitoring, secure environment variable management, and Cloudflare Tunnel integration.

### Service Roles

- **MeshCentral**: Remote device management server for monitoring and controlling devices remotely
- **MongoDB**: Persistent database with required authentication and optional encryption-at-rest capability
- **Traefik**: Reverse proxy with Docker label-based routing and CrowdSec bouncer plugin (`cloudflared → traefik → meshcentral`, profile: `traefik`)
- **CrowdSec**: Optional automated intrusion prevention system with community-driven threat intelligence and AppSec WAF inspection (profile: `crowdsec`)
- **ModSecurity**: Optional OWASP Core Rule Set (CRS) Web Application Firewall; inspects request content for SQLi, XSS, and other attack patterns as a Traefik middleware (profile: `modsecurity`)
- **Security Onion Forwarder**: Optional Fluent Bit service that sends Traefik JSON access logs to a TCP syslog listener (profile: `security-onion`)
- **Prometheus**: Optional metrics collection — scrapes Traefik and CrowdSec endpoints (profile: `monitoring`)
- **Grafana**: Optional dashboard — pre-provisioned with a "MeshCentral — Traffic & Security" dashboard (profile: `monitoring`)
- **Cloudflared**: Optional Cloudflare Tunnel integration for enhanced security and zero-trust access (profile: `cloudflare`)

## 🔒 Security Features

- **Network Isolation**: Separate frontend and internal backend networks
- **MongoDB Authentication**: Required database authentication with dedicated user accounts
- **Encrypted Storage Ready**: MongoDB configured for encryption-at-rest capability
- **Traefik Reverse Proxy**: Container label-based routing with CrowdSec bouncer plugin for IP blocking
- **CrowdSec AppSec**: WAF-style HTTP request inspection via the CrowdSec AppSec component (no separate WAF service needed)
- **OWASP ModSecurity CRS**: Optional deep request inspection WAF using the OWASP Core Rule Set as a Traefik middleware (profile: `modsecurity`)
- **Security Headers**: HSTS, CSP, X-Frame-Options, and more (add to Traefik dynamic config as required)
- **Real IP Preservation**: Proper forwarding of client IP through the proxy chain for accurate logging and rate limiting
- **Password Policies**: Enforced strong password requirements
- **Rate Limiting**: Built-in login rate limiting and invalid login tracking
- **Secrets Management**: Secure environment-based configuration with no hardcoded credentials
- **CrowdSec Integration**: Automated threat intelligence and IP reputation-based blocking via Traefik plugin, AppSec WAF-style request inspection, and MeshCentral bouncer (Optional)

## 📋 Prerequisites

- Docker Engine 20.10 or later
- Docker Compose 2.x or later
- A domain name pointing to your server (or using Cloudflare for DNS)
- Cloudflare API Token with DNS edit permissions (for automatic HTTPS)
- (Optional) Cloudflare account for Tunnel integration

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/timothyl13241/MeshCentral-Stack.git
cd MeshCentral-Stack
```

### 2. Configure Environment Variables

```bash
# Copy the example environment file
cp .env.example .env

# Edit the .env file with your settings
nano .env
```

**Required Configuration:**

- `MESHCENTRAL_HOSTNAME`: Your domain name (e.g., mesh.example.com)
- `ACME_EMAIL`: Email for Let's Encrypt notifications
- `CLOUDFLARE_API_TOKEN`: Cloudflare API token with DNS edit permissions (for automatic HTTPS)
- `MONGO_ROOT_PASSWORD`: Strong password for MongoDB root user
- `MESHCENTRAL_DB_PASSWORD`: Strong password for MeshCentral database user

**Generate Secure Passwords:**

```bash
# Generate a strong password
openssl rand -base64 32
```

**Important:** After configuring your `.env` file, you must render the configuration files before starting the stack (see next step).

### 3. Render Configuration Files

The MeshCentral configuration uses a template-based approach with environment variable substitution. You need to render the configuration file before starting the stack.

```bash
# Render the config.json from template
./render-config.sh
```

**MeshCentral Configuration (render-config.sh):**
- Loads variables from your `.env` file
- Uses `envsubst` to substitute all `${VARNAME}` placeholders in `meshcentral-data/config.json.template`
- Generates `meshcentral-data/config.json` with actual values
- Validates the generated JSON (if `jq` is installed)

**Important:** You must run `./render-config.sh` whenever you change environment variables in `.env`.

### 4. Update Configuration (Optional)

The MeshCentral template file contains base configuration with environment variable placeholders:
- `meshcentral-data/config.json.template` - MeshCentral configuration

**Note:** If using CrowdSec, the init container will automatically update the rendered config.json with the correct API key, so no manual configuration is needed.

For advanced customization, you can manually edit the files before starting:

```bash
# Edit the MeshCentral template
nano meshcentral-data/config.json.template

# Re-render MeshCentral configuration
./render-config.sh
```

### 5. Start the Stack

```bash
# Start core stack (MeshCentral + MongoDB)
docker compose up -d

# Start with Traefik reverse proxy
docker compose --profile traefik up -d

# Start with Traefik + CrowdSec
docker compose --profile traefik --profile crowdsec up -d

# Start with Traefik + CrowdSec + OWASP ModSecurity WAF
docker compose --profile traefik --profile crowdsec --profile modsecurity up -d

# Start with Traefik + CrowdSec + Cloudflare Tunnel
docker compose --profile traefik --profile crowdsec --profile cloudflare up -d

# Start with Traefik + CrowdSec + Monitoring (Prometheus + Grafana)
docker compose --profile traefik --profile crowdsec --profile monitoring up -d

# Full stack (all profiles)
docker compose --profile traefik --profile crowdsec --profile modsecurity --profile monitoring --profile cloudflare up -d
```

### 6. Verify Installation

```bash
# Check service status
docker compose ps

# View logs
docker compose logs -f meshcentral

# Test the web interface
curl -I https://your-domain.com
```

### 7. Access MeshCentral

Open your browser and navigate to:
```
https://your-domain.com
```

Create your first administrator account through the web interface.

## 🔧 Configuration Details

### Docker Compose Services

#### MeshCentral
- **Image**: `ghcr.io/ylianst/meshcentral:latest`
- **Port**: 4430 (internal, proxied by Traefik)
- **Volumes**: 
  - `meshcentral-data`: Configuration and database
  - `meshcentral-files`: Uploaded files
  - `meshcentral-backup`: Automated backups
  - `meshcentral-web`: Web assets

#### MongoDB
- **Image**: `mongo:7`
- **Port**: 27017 (internal only)
- **Authentication**: Enabled by default
- **Encryption**: Can be enabled with keyfile configuration
- **Volumes**: 
  - `mongodb-data`: Database files
  - `mongodb-config`: MongoDB configuration

#### Cloudflared (Optional)
- **Image**: `cloudflare/cloudflared:latest`
- **Profile**: `cloudflare` (must be explicitly enabled)
- **Purpose**: Secure tunneling through Cloudflare network; connects to Traefik in the frontend network

#### Traefik (Optional)
- **Image**: `traefik:v3`
- **Profile**: `traefik` (must be explicitly enabled)
- **Ports**:
  - `TRAEFIK_HTTP_PORT` (default 80)
  - `TRAEFIK_HTTPS_PORT` (default 443)
- **Purpose**: Modern reverse proxy with Docker label-based routing and native CrowdSec bouncer plugin integration
- **Features**:
  - Automatic container discovery via Docker labels
  - CrowdSec bouncer plugin middleware (blocks flagged IPs at the edge)
  - JSON access log for CrowdSec threat analysis (`crowdsecurity/traefik` collection)
  - HTTP → HTTPS redirect middleware
  - WebSocket pass-through for MeshCentral agent connections
  - File-provider hot-reload for dynamic config changes
- **Configuration**:
  - `traefik/traefik.yml` – Static config (entrypoints, providers, plugin declaration)
  - `traefik/dynamic/middlewares.yml` – Dynamic config with CrowdSec middleware (git-ignored; created by `render-config.sh`)
  - `traefik/dynamic/middlewares.yml.example` – Template for the dynamic config (tracked in git)
  - `crowdsec/acquis.d/traefik.yaml` – CrowdSec log acquisition rule for Traefik access logs
- **Volumes**:
  - `traefik-logs`: Persists Traefik access logs; mounted read-only by CrowdSec for log analysis

#### CrowdSec (Optional)
- **Image**: `crowdsecurity/crowdsec:latest`
- **Profile**: `crowdsec` (must be explicitly enabled)
- **Port**: 8080 (LAPI, internal only), 6060 (Prometheus metrics, internal only)
- **Features**:
  - Automated bouncer key generation for MeshCentral and Traefik
  - Community-driven threat intelligence
  - Real-time IP reputation blocking
  - Log analysis from Traefik (`traefik-logs` volume, `crowdsecurity/traefik` collection)
  - AppSec WAF-style HTTP inspection (port 7422)
- **Volumes**:
  - `crowdsec-config`: CrowdSec configuration
  - `crowdsec-data`: Threat intelligence database
  - `traefik-logs`: Mounted read-only for Traefik access log analysis

#### Prometheus (Optional)
- **Image**: `prom/prometheus:latest`
- **Profile**: `monitoring` (must be explicitly enabled)
- **Port**: 9090 (internal only)
- **Purpose**: Collects metrics from Traefik (`:8082`) and CrowdSec (`:6060`) every 15 seconds
- **Configuration**: `monitoring/prometheus.yml`

#### Grafana (Optional)
- **Image**: `grafana/grafana:latest`
- **Profile**: `monitoring` (must be explicitly enabled)
- **Purpose**: Pre-provisioned dashboard ("MeshCentral — Traffic & Security") visualising Traefik request metrics and CrowdSec protection metrics
- **Access**: Routed through Traefik via `GRAFANA_HOSTNAME`
- **Provisioning**:
  - `monitoring/grafana/provisioning/datasources/prometheus.yml` – auto-wires Prometheus as a datasource
  - `monitoring/grafana/provisioning/dashboards/default.yml` – auto-loads the dashboard
  - `monitoring/grafana/dashboards/meshcentral-security.json` – the dashboard definition

### Network Architecture

Traefik as reverse proxy (profile: `traefik`):

```
Cloudflare Tunnel
    ↓
[Traefik v3] ← meshcentral-frontend (bridge)
    ↓  ↓ (crowdsec-bouncer plugin middleware)       ↑ (JSON access logs – traefik-logs volume)
    ↓  [CrowdSec LAPI] ────────────────────────────┘
    ↓       ↓ (decisions also enforce via MeshCentral bouncer)
[MeshCentral]
    ↓
[MongoDB] ← meshcentral-backend (internal)
```

With monitoring (profiles: `traefik` + `crowdsec` + `monitoring`):

```
Cloudflare Tunnel
    ↓
[Traefik v3] ────────────────────────── metrics :8082 ──► [Prometheus]
    ↓                                                            ↑
[CrowdSec] ── metrics :6060 ─────────────────────────────────────┘
    ↓                                                            ↓
[MeshCentral]                                              [Grafana]  ← routed via Traefik (GRAFANA_HOSTNAME)
    ↓
[MongoDB]
```

### Environment Variables

This stack uses secure environment-based configuration to avoid hardcoded credentials. All sensitive values are stored in the `.env` file, which should never be committed to version control.

**Security Best Practices:**
- Always use strong, randomly generated passwords
- Keep the `.env` file secure with `chmod 600 .env`
- Never commit `.env` to Git (it's in `.gitignore`)
- Use different passwords for each service
- Regularly rotate credentials

See `.env.example` for all available configuration options.

### Configuration Rendering Workflow

This stack uses a **host-driven, template-based approach** with environment variable substitution for MeshCentral configuration.

#### MeshCentral Configuration

1. **Template File**: `meshcentral-data/config.json.template` contains the base configuration with `${VARNAME}` placeholders
2. **Environment Variables**: All variables are defined in your `.env` file
3. **Rendering Script**: `render-config.sh` uses `envsubst` to substitute placeholders with actual values
4. **Rendered Config**: `meshcentral-data/config.json` is generated with real values (excluded from git)
5. **Docker Mount**: Only the rendered `config.json` is bind-mounted into the container (read-only)

**Workflow:**

```bash
# 1. Configure environment variables
cp .env.example .env
nano .env

# 2. Render MeshCentral configuration
./render-config.sh

# 3. Start the stack
docker compose --profile traefik up -d
```

**Important Notes:**
- Always run `./render-config.sh` before starting the stack for the first time
- Re-run the script whenever you change environment variables in `.env`
- The template file (`config.json.template`) is tracked in git
- The rendered file (`config.json`) is excluded from git and contains your actual values
- The MeshCentral rendering script validates JSON output if `jq` is installed

**Template Variables:**

All environment variables in `.env` can be used in the MeshCentral template with `${VARNAME}` syntax (rendered by envsubst):
- `${MESHCENTRAL_HOSTNAME}` - Your domain name
- `${MONGO_DATABASE}` - MongoDB database name
- `${MESHCENTRAL_DB_USER}` - Database user
- `${MESHCENTRAL_DB_PASSWORD}` - Database password
- `${CROWDSEC_LAPI_URL:-http://crowdsec:8080}` - CrowdSec URL (with default value)

**Customization:**

To customize the configurations:

```bash
# Edit the MeshCentral template
nano meshcentral-data/config.json.template

# Re-render MeshCentral configuration
./render-config.sh

# Restart the stack to apply changes
docker compose restart
```

## 🛡️ Security Best Practices

### 1. Strong Passwords
```bash
# Generate strong passwords for all services
openssl rand -base64 32
```

### 2. Enable MongoDB Encryption at Rest

To enable MongoDB encryption at rest:

```bash
# Generate encryption keyfile
openssl rand -base64 96 > mongodb-keyfile
chmod 400 mongodb-keyfile
chown 999:999 mongodb-keyfile  # MongoDB user in Docker
```

Uncomment the encryption options in `docker-compose.yml`:
```yaml
command: 
  - --auth
  - --enableEncryption
  - --encryptionKeyFile=/etc/mongodb-keyfile
```

Add the keyfile volume mount:
```yaml
volumes:
  - ./mongodb-keyfile:/etc/mongodb-keyfile:ro
```

### 3. File Permissions

```bash
# Secure your environment file
chmod 600 .env

# Secure sensitive directories
chmod 700 meshcentral-data/ mongodb-data/
```

### 4. Firewall Configuration

Only expose necessary ports:

```bash
# Example UFW rules
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

### 5. Regular Updates

```bash
# Update Docker images
docker compose pull

# Restart with new images
docker compose up -d
```

### 6. Backup Strategy

```bash
# Backup MongoDB
docker compose exec mongodb mongodump --authenticationDatabase admin \
  -u admin -p your_password --out /data/backup

# Backup MeshCentral data
docker compose exec meshcentral tar -czf /opt/meshcentral/meshcentral-backup/backup-$(date +%Y%m%d).tar.gz \
  /opt/meshcentral/meshcentral-data
```

### 7. Monitor Logs

```bash
# Watch all services
docker compose logs -f

# Watch specific service
docker compose logs -f meshcentral

# Watch Traefik access logs
docker compose exec traefik tail -f /var/log/traefik/access.log
```

## 🔌 Cloudflare Tunnel Setup

### 1. Create a Cloudflare Tunnel

1. Log in to [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com/)
2. Navigate to **Access** → **Tunnels**
3. Create a new tunnel and copy the token
4. Add the token to your `.env` file:
   ```bash
   CLOUDFLARE_TUNNEL_TOKEN=your_token_here
   ```

### 2. Configure Public Hostname

In the Cloudflare dashboard:
- **Public hostname**: `mesh.example.com`
- **Service**: `https://traefik:443` (uses Origin Certificate; set SSL/TLS to Full/Strict)
- **TLS verification**: Cloudflare verifies the Origin Certificate on Traefik (Full/Strict)

### 3. Start with Cloudflare Profile

```bash
docker compose --profile cloudflare up -d
```

## 🚦 Traefik Reverse Proxy Setup

Traefik is the reverse proxy for this stack, providing Docker label-based service discovery, native CrowdSec bouncer plugin integration, and end-to-end HTTPS using a Cloudflare Origin Certificate.

**Traffic flow (with Origin Certificate):**

```
Cloudflare (edge) ──HTTPS──► Traefik (Origin Cert, port 443) ──HTTP──► MeshCentral (TlsOffload, port 4430)
                                     ↕ CrowdSec LAPI
                        (Traefik bouncer plugin + MeshCentral bouncer)
```

- Cloudflare Tunnel connects to Traefik on **port 443 using HTTPS** (Full/Strict SSL mode)
- Traefik presents the **Cloudflare Origin Certificate** — Cloudflare verifies it
- Traefik proxies to MeshCentral on **port 4430 via HTTP**; MeshCentral uses `TlsOffload` to recognise connections from the frontend subnet as already TLS-terminated and serves the correct HTTPS URLs to clients

**CrowdSec integration:**
- Traefik writes **JSON access logs** to the `traefik-logs` volume — parsed by CrowdSec using the `crowdsecurity/traefik` collection
- The **CrowdSec bouncer Traefik plugin** (`crowdsec-bouncer-traefik-plugin`) applies LAPI decisions as a middleware, blocking flagged IPs at the Traefik edge
- The **CrowdSec AppSec component** listens on port 7422; the Traefik plugin forwards each request for WAF-style inspection using the `crowdsecurity/appsec-default` config
- The **MeshCentral CrowdSec bouncer** remains active for defence-in-depth

### 1. Obtain a Cloudflare Origin Certificate

The Origin Certificate lets Cloudflare verify the origin (Traefik) and enables **Full (Strict)** SSL mode.

1. Open the Cloudflare Dashboard → your domain → **SSL/TLS** → **Origin Server**
2. Click **Create Certificate** (choose RSA or ECDSA, set validity as per Cloudflare's current policy)
3. Save the certificate text as **`traefik/ssl/origin-cert.pem`**
4. Save the private key text as **`traefik/ssl/origin-key.pem`**
5. In Cloudflare **SSL/TLS Overview**, set the encryption mode to **Full (Strict)**

Both files are already covered by `.gitignore` (`*.pem` / `*.key`) and will never be committed.

### 2. Configure Environment Variables

In your `.env` file, set:

```bash
# Your MeshCentral hostname (e.g. mesh.example.com)
MESHCENTRAL_HOSTNAME=mesh.example.com

# Hostname for the Traefik dashboard (separate Cloudflare Tunnel public hostname)
TRAEFIK_DASHBOARD_HOSTNAME=traefik.example.com
```

### 3. Render Configuration

```bash
./render-config.sh
```

This creates `traefik/dynamic/middlewares.yml` from the example template, substituting both `TRAEFIK_DASHBOARD_HOSTNAME` and (when set) `TRAEFIK_CROWDSEC_BOUNCER_KEY`. The script also warns if the Origin Certificate files are missing.

### 4. Quick Start

```bash
# Start the stack with Traefik + CrowdSec + Cloudflare Tunnel
docker compose --profile traefik --profile crowdsec --profile cloudflare up -d

# Run the one-time init container to register both CrowdSec bouncers
docker compose --profile crowdsec-init run --rm crowdsec-init

# Traefik hot-reloads middlewares.yml automatically (file-provider watcher).
# Restart MeshCentral to apply its bouncer key:
docker compose restart meshcentral
```

### 5. Cloudflare Tunnel Configuration

Configure **two** public hostnames in the Cloudflare Zero Trust Tunnel settings:

| Public hostname | Service URL | Purpose |
|---|---|---|
| `mesh.example.com` | `https://traefik:443` | MeshCentral application |
| `traefik.example.com` | `https://traefik:443` | Traefik dashboard |

Both hostnames route to `https://traefik:443`. Traefik differentiates them by `Host` header.

> **Recommended**: Create a **Cloudflare Access policy** on `traefik.example.com` to restrict dashboard access to authorised users only.

### Architecture files

| File | Purpose |
|---|---|
| `traefik/traefik.yml` | Static config: entrypoints (80/443/8082), Docker/file providers, access log, CrowdSec & ModSecurity plugins |
| `traefik/dynamic/tls.yml` | TLS store: sets the Cloudflare Origin Certificate as the default cert for `websecure` |
| `traefik/dynamic/middlewares.yml.example` | Template for CrowdSec bouncer middleware + dashboard router (tracked in git) |
| `traefik/dynamic/middlewares.yml` | Rendered dynamic config (git-ignored; created by `render-config.sh`) |
| `traefik/ssl/origin-cert.pem` | Cloudflare Origin Certificate (git-ignored; place manually) |
| `traefik/ssl/origin-key.pem` | Cloudflare Origin Certificate private key (git-ignored; place manually) |
| `crowdsec/acquis.d/traefik.yaml` | CrowdSec log acquisition rule for Traefik JSON access logs |

### MeshCentral Traefik Labels

MeshCentral is pre-configured with Traefik labels in `docker-compose.yml`:

- Routes `MESHCENTRAL_HOSTNAME` on port 443 (HTTPS, `websecure` entrypoint) with the `crowdsec@file` middleware
- Routes `MESHCENTRAL_HOSTNAME` on port 80 (HTTP → HTTPS redirect + CrowdSec)
- Proxies to MeshCentral on port 4430 (HTTP, TlsOffload subnet)

Labels are only active when Traefik is running (controlled by `traefik.enable=true` and `exposedByDefault: false` in `traefik/traefik.yml`).

### Dashboard Access

The Traefik dashboard is exposed via the `traefik-dashboard` router defined in `traefik/dynamic/middlewares.yml`. It is:

- Accessible at `https://TRAEFIK_DASHBOARD_HOSTNAME` via the Cloudflare Tunnel
- Protected by the `crowdsec@file` middleware (blocks flagged IPs)
- Optionally protected by BasicAuth — see the `dashboard-auth` middleware comments in `middlewares.yml.example`
- **Recommended**: protect with a Cloudflare Access policy (Zero Trust)

### Verifying Traefik Operation

```bash
# Check Traefik container status
docker compose ps traefik

# View Traefik access logs (parsed by CrowdSec)
docker compose exec traefik tail -f /var/log/traefik/access.log

# Check TLS certificate is loaded
openssl s_client -connect localhost:443 -servername mesh.example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer

# Check active Traefik routers/services via internal API
docker compose exec traefik wget -qO- http://localhost:8082/api/rawdata | jq .
```

## 🛡️ CrowdSec Integration Setup

CrowdSec is an open-source security engine that analyzes visitor behavior and creates an IP reputation database. This stack includes automated integration with CrowdSec to protect your MeshCentral instance from malicious actors.

### Features

- **Automated Setup**: Bouncer API key is automatically generated via init container
- **Persistent Configuration**: API key is stored securely with Docker volumes
- **Flexible Integration**: Works with or without automation
- **Threat Intelligence**: Blocks known malicious IPs based on community-driven threat intelligence
- **AppSec (WAF)**: The CrowdSec AppSec component performs real-time HTTP request inspection using the `crowdsecurity/appsec-default` config, providing protection against known CVEs and generic web attacks without requiring a separate WAF service

### Quick Start (Automated)

#### 1. Start with CrowdSec

Start the stack with the CrowdSec profile enabled:

```bash
# Start with CrowdSec protection
docker compose --profile crowdsec up -d

# Run the one-time init container to generate bouncer key and update config
docker compose --profile crowdsec-init run --rm crowdsec-init

# Restart MeshCentral to apply configuration
docker compose restart meshcentral
```

The init container will:
- Wait for CrowdSec LAPI to be ready
- Generate a **MeshCentral bouncer** API key and update `config.json`
- Generate a **Traefik bouncer** API key and update `traefik/dynamic/middlewares.yml`
- Display both API keys for your records
- Traefik will hot-reload the middleware config automatically (file-watcher)

#### 2. Verify Integration

Check that CrowdSec is running and the bouncers were registered:

```bash
# Check CrowdSec status
docker compose ps crowdsec

# List registered bouncers (should show 'meshcentral' and 'meshcentral-traefik')
docker exec meshcentral-crowdsec cscli bouncers list

# Check MeshCentral logs
docker compose logs meshcentral | tail -20
```

### Manual Setup (Alternative)

If you prefer manual configuration or need to regenerate keys:

#### 1. Start CrowdSec

```bash
docker compose --profile crowdsec up -d crowdsec
```

#### 2. Generate Bouncer Key

```bash
# Generate a new bouncer
docker exec meshcentral-crowdsec cscli bouncers add meshcentral -o raw

# Save the output - this is your API key
```

#### 3. Update MeshCentral Configuration

Edit `meshcentral-data/config.json` and add the CrowdSec section under `settings`:

```json
{
  "settings": {
    ...
    "crowdsec": {
      "url": "http://crowdsec:8080",
      "apiKey": "YOUR_API_KEY_HERE",
      "fallbackRemediation": "bypass"
    }
  }
}
```

#### 4. Restart MeshCentral

```bash
docker compose restart meshcentral
```

### Testing CrowdSec Protection

To verify CrowdSec is protecting your instance:

```bash
# Check CrowdSec metrics
docker exec meshcentral-crowdsec cscli metrics

# View blocked IPs (decisions)
docker exec meshcentral-crowdsec cscli decisions list

# Monitor CrowdSec alerts
docker compose logs -f crowdsec

# Verify the AppSec component is listening on port 7422
docker exec meshcentral-crowdsec cscli appsec-configs list
```

### Configuration Options

All CrowdSec settings can be customized in your `.env` file:

```bash
# CrowdSec container name
CROWDSEC_CONTAINER=meshcentral-crowdsec

# CrowdSec Local API URL (internal Docker network)
CROWDSEC_LAPI_URL=http://crowdsec:8080

# Bouncer name
CROWDSEC_BOUNCER_NAME=meshcentral
```

### How the Automation Works

The automated setup uses a lightweight Docker init container that:

1. **Waits for CrowdSec**: Ensures the CrowdSec LAPI is fully operational
2. **Checks for Existing Bouncers**: Avoids creating duplicate bouncers
3. **Generates MeshCentral API Key**: Creates a `meshcentral` bouncer registration with `cscli` and updates `meshcentral-data/config.json`
4. **Generates Traefik API Key**: Creates a `meshcentral-traefik` bouncer registration with `cscli` and injects the key into `traefik/dynamic/middlewares.yml`; Traefik hot-reloads the middleware via its file-watcher
5. **Validates**: Ensures the MeshCentral configuration is valid JSON before committing

The init container runs once and exits. Bouncer API keys persist in:
- CrowdSec's database (in the `crowdsec-data` volume)
- MeshCentral's `config.json` (in the `meshcentral-data` volume)
- Traefik's dynamic config (`traefik/dynamic/middlewares.yml` – git-ignored, on the host)

### Advanced: Regenerating Bouncer Keys

If you need to regenerate the bouncer key:

```bash
# Delete the existing bouncer
docker exec meshcentral-crowdsec cscli bouncers delete meshcentral

# Run the init container again
docker compose --profile crowdsec-init run --rm crowdsec-init

# Restart MeshCentral
docker compose restart meshcentral
```

### Troubleshooting CrowdSec

#### CrowdSec Not Starting

```bash
# Check CrowdSec logs for errors
docker compose logs crowdsec

# Verify CrowdSec health
docker exec meshcentral-crowdsec cscli version
```

#### Bouncer Key Not Generated

```bash
# Check MeshCentral startup logs
docker compose logs meshcentral | grep -A 20 "CrowdSec"

# Manually verify Docker socket access
docker exec meshcentral-app docker ps
```

#### MeshCentral Can't Connect to CrowdSec

```bash
# Test network connectivity
docker exec meshcentral-app ping crowdsec

# Verify CrowdSec LAPI is running
docker exec meshcentral-crowdsec cscli lapi status
```

#### AppSec Component Not Working

```bash
# Confirm the AppSec collections are installed
docker exec meshcentral-crowdsec cscli appsec-configs list
docker exec meshcentral-crowdsec cscli appsec-rules list

# Check CrowdSec logs for AppSec errors
docker compose logs crowdsec | grep -i appsec

# Verify the Traefik plugin can reach the AppSec listener
docker exec meshcentral-traefik wget --spider -q http://crowdsec:7422 && echo "AppSec listener reachable" || echo "AppSec listener unreachable"
```

### Disabling CrowdSec

To run the stack without CrowdSec protection:

```bash
# Start without the crowdsec profile
docker compose up -d

# Remove CrowdSec configuration from config.json if desired
```

## 🔰 OWASP ModSecurity WAF

The `modsecurity` profile adds an OWASP ModSecurity Core Rule Set (CRS) Web Application Firewall to the Traefik middleware chain. It works alongside CrowdSec: CrowdSec blocks known-bad IPs while ModSecurity inspects each request body and headers for attack patterns (SQLi, XSS, path traversal, and more).

### How It Works

Traefik's `traefik-modsecurity-plugin` (registered in `traefik/traefik.yml`) proxies a copy of each incoming request to the ModSecurity WAF container. If ModSecurity's CRS rules flag the request (returning HTTP ≥ 400), Traefik blocks it before it reaches MeshCentral. A lightweight dummy backend (`traefik/whoami`) ensures that requests **passing** inspection always receive a 200 OK response back to the plugin.

```
Cloudflare Tunnel
    ↓
[Traefik v3]
    ↓  (crowdsec@file middleware)    → [CrowdSec LAPI] (IP reputation)
    ↓  (modsecurity@file middleware) → [ModSecurity WAF] (request inspection)
    ↓
[MeshCentral]
```

### Starting the ModSecurity Stack

```bash
# Start Traefik + ModSecurity WAF
docker compose --profile modsecurity up -d
```

### Enabling the Middleware

**1. Uncomment the middleware** in `traefik/dynamic/middlewares.yml.example`:

```yaml
    modsecurity:
      plugin:
        traefik-modsecurity-plugin:
          modSecurityUrl: http://modsecurity-waf:8080
          timeoutMillis: 2000
          maxBodySize: 10485760
```

Re-render the Traefik dynamic config:

```bash
./render-config.sh
```

**2. Add `modsecurity@file` to the MeshCentral router middleware chain** in `docker-compose.yml`:

```yaml
    labels:
      - "traefik.http.routers.meshcentral.middlewares=crowdsec@file,modsecurity@file"
      - "traefik.http.routers.meshcentral-http.middlewares=redirect-to-https@file,crowdsec@file,modsecurity@file"
```

Restart Traefik and MeshCentral to apply:

```bash
docker compose restart traefik meshcentral
```

### Environment Variables

Add these to your `.env` file (see `.env.example`):

| Variable | Default | Description |
|---|---|---|
| `MODSECURITY_PARANOIA` | `1` | CRS paranoia level (1–4). Start at 1 to avoid false positives with MeshCentral agent traffic. |
| `MODSECURITY_ANOMALY_INBOUND` | `10` | Inbound anomaly score threshold. Lower = stricter. |
| `MODSECURITY_ANOMALY_OUTBOUND` | `5` | Outbound anomaly score threshold. Lower = stricter. |

> **Note**: MeshCentral agent connections use WebSockets and binary protocols. Paranoia levels above 1 may generate false positives. Test thoroughly before raising the level.

### Verifying ModSecurity Operation

```bash
# Check container status
docker compose ps modsecurity-waf modsecurity-dummy

# View ModSecurity audit logs (blocked requests)
docker compose logs modsecurity-waf

# Test that benign requests pass through
curl -I https://your-domain.com

# Test that a simple SQLi attempt is blocked (should return 403)
curl -I "https://your-domain.com/?id=1'%20OR%20'1'='1"
```

### Disabling ModSecurity

Stop the ModSecurity services and remove the middleware reference from router labels:

```bash
# Stop ModSecurity containers
docker compose stop modsecurity-waf modsecurity-dummy

# Remove 'modsecurity@file' from traefik router labels in docker-compose.yml,
# then restart Traefik to apply
docker compose restart traefik
```

## 📈 Prometheus + Grafana Monitoring

The `monitoring` profile adds Prometheus and Grafana to the stack and requires **both** `traefik` and `crowdsec` profiles to be active for metrics to flow.

### Starting the Monitoring Stack

```bash
docker compose --profile traefik --profile crowdsec --profile monitoring up -d
```

### Environment Variables

Add these to your `.env` file (see `.env.example`):

| Variable | Required | Description |
|---|---|---|
| `GRAFANA_HOSTNAME` | Yes | Public hostname for Grafana (e.g. `grafana.example.com`). Routed via Traefik. |
| `GRAFANA_ADMIN_USER` | No | Grafana admin username (default: `admin`) |
| `GRAFANA_ADMIN_PASSWORD` | Yes | Grafana admin password |

> **Note**: `GRAFANA_HOSTNAME` and `GRAFANA_ADMIN_PASSWORD` are required — the stack will fail to start with a clear error if either is unset.

### Cloudflare Tunnel Configuration

Add a third public hostname in the Cloudflare Zero Trust Tunnel settings:

| Public hostname | Service URL | Purpose |
|---|---|---|
| `grafana.example.com` | `https://traefik:443` | Grafana dashboard |

> **Recommended**: Protect with a Cloudflare Access policy to restrict access.

### Dashboard Panels

The pre-provisioned **"MeshCentral — Traffic & Security"** dashboard includes:

| Panel | Metric |
|---|---|
| Requests last hour | `traefik_entrypoint_requests_total` |
| Active bans | `cs_active_decisions{type="ban"}` |
| 5xx error rate | rate ratio |
| Request rate by status (2xx/3xx/4xx/5xx) | timeseries |
| Response time p50/p95/p99 | `traefik_service_request_duration_seconds_bucket` |
| CrowdSec active decisions | `cs_active_decisions` by type |
| CrowdSec alert scenarios | `cs_alerts_count` per scenario |

### Configuration Files

| File | Purpose |
|---|---|
| `monitoring/prometheus.yml` | Prometheus scrape config (Traefik `:8082`, CrowdSec `:6060`) |
| `monitoring/grafana/provisioning/datasources/prometheus.yml` | Auto-provisions Prometheus as Grafana datasource |
| `monitoring/grafana/provisioning/dashboards/default.yml` | Dashboard loader config |
| `monitoring/grafana/dashboards/meshcentral-security.json` | "MeshCentral — Traffic & Security" dashboard |

### Verifying Monitoring Operation

```bash
# Check Prometheus targets
docker compose exec prometheus wget -qO- http://localhost:9090/api/v1/targets | jq .

# Check Grafana health
docker compose exec grafana wget --no-verbose --tries=1 --spider http://localhost:3000/api/health

# View Grafana logs
docker compose logs grafana
```

## 🔐 Security Onion Log Forwarding

The optional `security-onion` profile forwards Traefik JSON access logs to a Security Onion syslog listener using RFC 5424 over TCP. It does not forward Traefik runtime logs. CrowdSec and Promtail continue to read the same access log independently. Access logs can include client IP addresses, request paths, and user-agent strings; syslog TCP is unencrypted, so use a trusted network or protect the connection with a secure tunnel.

### Configure and Start

1. Configure a TCP syslog input/listener in Security Onion and allow connections from the Docker host. The listener must accept RFC 5424 messages.
2. Set `SECURITY_ONION_HOST` and `SECURITY_ONION_PORT` in `.env` to the listener hostname or IP and port. The port defaults to `514`; the host is required when this profile is enabled.
3. Start the forwarder alongside the stack:

```bash
docker compose --profile traefik --profile security-onion up -d
```

The forwarder reads only new log entries after its first start. Its position and delivery buffers persist in the `security-onion-state` volume so it can resume after a restart. No inbound ports are opened by this integration.

### Verify Forwarding

```bash
docker compose logs security-onion-forwarder
```

Check Security Onion for events with the `traefik` application name. If events are not arriving, verify the configured listener address, port, and network/firewall path from the Docker host.

## 🔍 Troubleshooting

### Service Won't Start

```bash
# Check logs
docker compose logs service-name

# Restart specific service
docker compose restart service-name
```

### MongoDB Connection Issues

```bash
# Test MongoDB connection
docker compose exec mongodb mongosh -u admin -p your_password --authenticationDatabase admin

# Verify MeshCentral can reach MongoDB
docker compose exec meshcentral ping mongodb
```

### Certificate Issues

```bash
# Check Traefik logs
docker compose logs traefik

# Verify Origin Certificate files exist
ls -la traefik/ssl/
```

### Permission Denied Errors

```bash
# Fix volume permissions
docker compose down
sudo chown -R 1000:1000 meshcentral-data/
docker compose up -d
```

## 📊 Monitoring and Maintenance

### Health Checks

All services include health checks:

```bash
# Check service health
docker compose ps
```

### Resource Usage

```bash
# Monitor resource usage
docker stats

# Check disk usage
docker system df
```

### Cleanup

```bash
# Remove unused images
docker image prune -a

# Remove unused volumes (careful!)
docker volume prune
```

## 🔄 Updating

```bash
# Pull latest images
docker compose pull

# Restart services with new images
docker compose up -d

# Check for MeshCentral updates
docker compose exec meshcentral npm outdated
```

## 🆘 Support and Resources

- **MeshCentral Documentation**: https://meshcentral.com/docs/
- **MeshCentral Forum**: https://www.reddit.com/r/MeshCentral/
- **GitHub Issues**: https://github.com/Ylianst/MeshCentral/issues
- **Docker Documentation**: https://docs.docker.com/
- **Traefik Documentation**: https://doc.traefik.io/traefik/
- **CrowdSec Documentation**: https://docs.crowdsec.net/
- **Grafana Documentation**: https://grafana.com/docs/

## 📝 License

This Docker stack configuration is provided as-is. Please refer to individual component licenses:
- MeshCentral: Apache License 2.0
- MongoDB: SSPL
- Traefik: MIT License
- CrowdSec: MIT License
- Grafana: AGPL-3.0
- Cloudflared: Apache License 2.0

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## ⚠️ Disclaimer

This is a community-maintained Docker stack. While security best practices are implemented, always review and adjust configurations for your specific security requirements. Regular updates and monitoring are essential for maintaining security.

---

**Made with ❤️ for the MeshCentral community**
