# Instalace

CPM je distribuován jako Docker image. Doporučujeme použít Docker Compose pro snadnou správu.

## 📋 Požadavky

- Docker 20.10+
- Docker Compose v2+
- Přístup k Docker socket (pro restart Caddy)

---

## 🚀 Rychlý start

### 1. Vytvořte adresář

```bash
mkdir -p ~/caddy-proxy
cd ~/caddy-proxy
```

### 2. Vytvořte docker-compose.yml

```yaml
version: '3.8'

services:
  caddy:
    image: caddy:2-alpine
    container_name: caddy_proxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./caddy-config:/etc/caddy
      - ./caddy-data:/data

  cpm:
    image: perteus/caddy-ui:3.0.2
    container_name: cpm
    restart: unless-stopped
    ports:
      - "8501:8501"
    environment:
      - CONTAINER_NAME=caddy_proxy
      - DEFAULT_IP=192.168.1.100
    volumes:
      - ./caddy-config:/caddy-config
      - ./caddy-data:/caddy-data
      - /var/run/docker.sock:/var/run/docker.sock
```

### 3. Vytvořte základní Caddyfile

```bash
mkdir -p caddy-config/sites
```

Vytvořte `caddy-config/Caddyfile`:

```
{
    email your@email.com
}

import /etc/caddy/snippets.caddy
import /etc/caddy/sites/*.caddy
```

Vytvořte prázdný `caddy-config/snippets.caddy`:

```
# CPM Snippets - will be generated automatically
```

### 4. Spusťte

```bash
docker-compose up -d
```

### 5. Otevřete CPM

Přejděte na `http://your-server-ip:8501`

---

## 🔐 S Wildcard SSL (Cloudflare)

Pro wildcard certifikáty použijte Caddy s Cloudflare pluginem:

```yaml
version: '3.8'

services:
  caddy:
    image: serfriz/caddy-cloudflare:latest
    container_name: caddy_proxy
    restart: unless-stopped
    environment:
      - CF_API_TOKEN=${CF_API_TOKEN}
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./caddy-config:/etc/caddy
      - ./caddy-data:/data

  cpm:
    image: perteus/caddy-ui:3.0.2
    container_name: cpm
    restart: unless-stopped
    ports:
      - "8501:8501"
    environment:
      - CONTAINER_NAME=caddy_proxy
      - DEFAULT_IP=192.168.1.100
    volumes:
      - ./caddy-config:/caddy-config
      - ./caddy-data:/caddy-data
      - /var/run/docker.sock:/var/run/docker.sock
```

Vytvořte `.env`:

```
CF_API_TOKEN=váš_cloudflare_api_token
```

Viz [[Cloudflare API Token]] pro vytvoření tokenu.

---

## ⚙️ Environment variables

| Proměnná | Výchozí | Popis |
|----------|---------|-------|
| `PORT` | `8501` | Port CPM webového rozhraní |
| `CONTAINER_NAME` | `caddy` | Název Caddy kontejneru |
| `CADDY_CONFIG_PATH` | `/caddy-config` | Cesta ke konfiguraci |
| `CADDY_DATA_PATH` | `/caddy-data` | Cesta k datům (certifikáty) |
| `DEFAULT_IP` | `192.168.1.1` | Výchozí IP pro nová pravidla |

---

## 📁 Struktura souborů

Po instalaci:

```
~/caddy-proxy/
├── docker-compose.yml
├── .env                    # API tokeny (volitelné)
├── caddy-config/
│   ├── Caddyfile          # Hlavní konfigurace
│   ├── snippets.caddy     # Snippety (generuje CPM)
│   ├── wildcard.json      # Wildcard konfigurace
│   └── sites/             # Proxy pravidla
│       └── *.caddy
└── caddy-data/
    └── caddy/
        └── certificates/  # SSL certifikáty
```

---

## 🔄 Aktualizace

```bash
docker-compose pull
docker-compose up -d
```

---

## ❓ Další kroky

- [[První kroky]] - Vytvoření prvního pravidla
- [[Wildcard SSL certifikáty]] - Nastavení wildcard
- [[Synology NAS]] - Specifika pro Synology
