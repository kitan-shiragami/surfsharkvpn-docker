# Surfshark VPN in Docker

Runs Surfshark VPN inside a Docker container via [gluetun](https://github.com/qdm12/gluetun), exposing an HTTP proxy on port `8888`. Your host IP and SSH connection are never affected — only traffic you explicitly route through the proxy uses the VPN.

## How it works

```
your app → localhost:8888 (HTTP proxy) → gluetun container → Surfshark WireGuard → internet
your SSH                                → host network      →                     → internet
```

## Requirements

- Docker + Docker Compose
- A Surfshark account with an active subscription

## Setup

### 1. Install Docker (if not already installed)

```bash
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

### 2. Get Surfshark WireGuard credentials

1. Log in at [surfshark.com](https://surfshark.com)
2. Go to **VPN → Manual setup → WireGuard** tab
3. Click **Generate new key** and copy the **Private key**
4. The interface address is always `10.14.0.2/16`

### 3. Configure credentials

Copy the example env file and fill in your credentials:

```bash
cp .env.example .env
```

Edit `.env`:

```env
WIREGUARD_PRIVATE_KEY=your_private_key_here
WIREGUARD_ADDRESSES=10.14.0.2/16
SERVER_COUNTRIES=Taiwan
```

**Available regions** (examples): `United States`, `United Kingdom`, `Japan`, `Taiwan`, `Singapore`, `Germany`

> `.env` is listed in `.gitignore` and will never be committed.

### 4. Start the VPN

```bash
sudo docker compose up -d
```

Watch the logs until you see the public IP confirmed:

```bash
sudo docker compose logs -f gluetun
# Look for: Public IP address is x.x.x.x (Taiwan, ...)
```

### 5. Verify it works

```bash
# Your real host IP (unchanged)
curl https://ipinfo.io/ip

# IP seen through the VPN proxy
curl --proxy http://localhost:8888 https://ipinfo.io
```

The two IPs should be different. The proxy IP will show the Surfshark server location.

## Usage

### curl / wget

```bash
curl --proxy http://localhost:8888 https://example.com

wget -e use_proxy=yes -e http_proxy=http://localhost:8888 https://example.com
```

### Set proxy for the whole shell session

```bash
export http_proxy=http://localhost:8888
export https_proxy=http://localhost:8888

# Now all curl/wget/etc. in this session go through the VPN
curl https://ipinfo.io

# Unset when done
unset http_proxy https_proxy
```

### Python requests

```python
import requests

proxies = {"http": "http://localhost:8888", "https": "http://localhost:8888"}
r = requests.get("https://ipinfo.io", proxies=proxies)
print(r.json())
```

### Route another Docker container through the VPN

Add `network_mode: "service:gluetun"` to any container that should use the VPN:

```yaml
services:
  gluetun:
    # ... (existing config)

  myapp:
    image: myapp
    network_mode: "service:gluetun"   # all traffic goes through VPN
    depends_on:
      - gluetun
```

## Auto-start on boot

A systemd service (`vpn-docker.service`) is included to start the VPN automatically after every reboot.

**Install and enable:**

```bash
sudo cp vpn-docker.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable vpn-docker.service
```

**Service commands:**

```bash
sudo systemctl status vpn-docker    # check status
sudo systemctl start vpn-docker     # start manually
sudo systemctl stop vpn-docker      # stop manually
sudo systemctl disable vpn-docker   # disable auto-start
```

## Management

```bash
sudo docker compose up -d              # start
sudo docker compose down               # stop
sudo docker compose restart gluetun   # restart (e.g. after changing .env)
sudo docker compose logs -f gluetun   # live logs
sudo docker compose ps                 # check status
```

## Changing the server region

Edit `SERVER_COUNTRIES` in `.env`, then restart:

```bash
sudo docker compose restart gluetun
```

## Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| `8888` | HTTP | HTTP/HTTPS proxy |
| `8388` | TCP+UDP | Shadowsocks proxy |
