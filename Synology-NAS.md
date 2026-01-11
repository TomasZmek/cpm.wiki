# Synology NAS

Specifická nastavení pro provoz CPM na Synology NAS.

---

## ⚠️ Důležité nastavení

### Privileged mode

Synology vyžaduje `privileged: true` pro přístup k Docker socket:

```yaml
services:
  cpm:
    image: perteus/caddy-ui:3.0.2
    privileged: true  # ← DŮLEŽITÉ
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

Bez tohoto nastavení CPM nemůže restartovat Caddy kontejner.

---

## 📁 Doporučená struktura

```
/volume1/docker/caddy-proxy/
├── docker-compose.yml
├── .env
├── caddy-config/
│   ├── Caddyfile
│   ├── snippets.caddy
│   └── sites/
└── caddy-data/
```

---

## 🐳 Docker Compose pro Synology

```yaml
version: '3.8'

services:
  caddy:
    image: serfriz/caddy-cloudflare:latest
    container_name: caddy_proxy
    restart: unless-stopped
    network_mode: host  # Doporučeno pro Synology
    environment:
      - CF_API_TOKEN=${CF_API_TOKEN}
    volumes:
      - /volume1/docker/caddy-proxy/caddy-config:/etc/caddy
      - /volume1/docker/caddy-proxy/caddy-data:/data

  cpm:
    image: perteus/caddy-ui:3.0.2
    container_name: cpm
    restart: unless-stopped
    privileged: true
    ports:
      - "8501:8501"
    environment:
      - CONTAINER_NAME=caddy_proxy
      - DEFAULT_IP=192.168.1.100  # IP vašeho NAS
    volumes:
      - /volume1/docker/caddy-proxy/caddy-config:/caddy-config
      - /volume1/docker/caddy-proxy/caddy-data:/caddy-data
      - /var/run/docker.sock:/var/run/docker.sock
```

---

## 🔧 Instalace přes SSH

### 1. Připojte se přes SSH

```bash
ssh admin@your-nas-ip
sudo -i
```

### 2. Vytvořte adresáře

```bash
mkdir -p /volume1/docker/caddy-proxy/{caddy-config/sites,caddy-data}
cd /volume1/docker/caddy-proxy
```

### 3. Vytvořte soubory

```bash
# docker-compose.yml
nano docker-compose.yml

# .env
echo "CF_API_TOKEN=váš_token" > .env

# Caddyfile
cat > caddy-config/Caddyfile << 'EOF'
{
    email your@email.com
}

import /etc/caddy/snippets.caddy
import /etc/caddy/sites/*.caddy
EOF

# snippets.caddy
touch caddy-config/snippets.caddy
```

### 4. Spusťte

```bash
docker-compose up -d
```

---

## 🌐 Network mode: host

Pro Synology doporučujeme `network_mode: host` pro Caddy kontejner:

**Výhody:**
- Caddy vidí skutečné IP adresy klientů
- Není potřeba mapovat porty
- Lepší kompatibilita s některými aplikacemi

**Nevýhody:**
- Caddy používá porty přímo na NAS
- Port 80/443 nesmí být obsazený jinou službou

### Vypnutí vestavěného reverse proxy

Synology má vlastní reverse proxy na portu 80/443. Pokud chcete použít Caddy:

1. **Control Panel → Login Portal → Advanced**
2. Změňte porty DSM na jiné (např. 5000/5001)
3. Nebo použijte jiné porty pro Caddy

---

## 🔐 Firewall

Pokud máte aktivní Synology Firewall:

1. **Control Panel → Security → Firewall**
2. Přidejte pravidla pro:
   - Port 80 (HTTP)
   - Port 443 (HTTPS)
   - Port 8501 (CPM) - pouze z lokální sítě

---

## ❓ Řešení problémů

### CPM nemůže restartovat Caddy

**Řešení:** Přidejte `privileged: true` do docker-compose.yml.

### Permission denied na volumes

**Řešení:**
```bash
chown -R 1000:1000 /volume1/docker/caddy-proxy/
```

### Port je již používán

**Zkontrolujte:**
```bash
netstat -tlnp | grep -E "80|443"
```

**Řešení:** Změňte porty DSM nebo jiných služeb.

### Kontejner se neustále restartuje

**Zkontrolujte logy:**
```bash
docker logs caddy_proxy
docker logs cpm
```

---

## 📱 Instalace přes Container Manager (GUI)

1. Otevřete **Container Manager**
2. **Registry → Search** `perteus/caddy-ui` a `serfriz/caddy-cloudflare`
3. **Download** oba images
4. **Container → Create** 
5. Nastavte volumes a environment dle konfigurace výše

> 💡 **Tip:** Pro složitější nastavení je SSH a docker-compose jednodušší než GUI.
