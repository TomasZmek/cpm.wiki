# Řešení problémů

Nejčastější problémy a jejich řešení.

---

## 🔴 Chyby certifikátů

### "expected 1 zone, got 0"

```
expected 1 zone, got 0 for example.com.
```

**Příčina:** Cloudflare API token nemá oprávnění číst zóny.

**Řešení:** Přidejte oprávnění `Zone → Zone → Read` k tokenu. Viz [[Cloudflare API Token]].

---

### "Invalid API Token"

```
Invalid API Token
```

**Příčina:** Token je neplatný nebo špatně zkopírovaný.

**Řešení:**
1. Zkontrolujte, že token neobsahuje mezery na začátku/konci
2. Ověřte token v Cloudflare dashboard
3. Případně vytvořte nový token

---

### "too many certificates already issued"

```
too many certificates already issued for exact set of domains
```

**Příčina:** Let's Encrypt rate limit (50 certifikátů/týden/doména).

**Řešení:** Počkejte hodinu a zkuste znovu. Pro testování použijte staging:

```
{
    acme_ca https://acme-staging-v02.api.letsencrypt.org/directory
}
```

---

### Certifikát se nevytváří

**Kontrola logů:**
```bash
docker logs caddy_proxy 2>&1 | grep -E "tls|acme|certificate|error"
```

**Možné příčiny:**
1. Port 80 není dostupný z internetu (pro HTTP challenge)
2. DNS není správně nastaven
3. Chybí API token (pro DNS challenge)

---

## 🔴 Chyby CPM

### "405 Method Not Allowed"

**Příčina:** Stará verze CPM (< 3.0.2).

**Řešení:** Aktualizujte na nejnovější verzi:
```bash
docker-compose pull
docker-compose up -d
```

---

### "File to import not found: wildcard-tls-*"

**Příčina:** Wildcard snippet není vygenerován v `snippets.caddy`.

**Řešení:**
1. Jděte do **Settings → Wildcard SSL**
2. Znovu přidejte/uložte wildcard doménu
3. Nebo jděte do **Settings → Snippets** a uložte (regeneruje soubor)

---

### CPM se nespustí

**Kontrola logů:**
```bash
docker logs cpm
```

**Častá příčina:** Špatné cesty k volumes.

**Řešení:** Zkontrolujte, že cesty existují:
```bash
ls -la ./caddy-config
ls -la ./caddy-data
```

---

### Nelze restartovat Caddy

**Příčina:** CPM nemá přístup k Docker socket.

**Řešení:**
1. Zkontrolujte volume mount: `/var/run/docker.sock:/var/run/docker.sock`
2. Na Synology přidejte `privileged: true`

---

## 🔴 Chyby proxy pravidel

### Stránka se nenačte (502/504)

**Příčina:** Backend není dostupný.

**Kontrola:**
```bash
# Z hostitele
curl -I http://192.168.1.100:8080

# Z Caddy kontejneru
docker exec caddy_proxy wget -q -O- http://192.168.1.100:8080
```

**Řešení:**
1. Ověřte, že backend běží
2. Zkontrolujte IP a port
3. Zkontrolujte firewall

---

### "connection refused"

**Příčina:** Backend neposlouchá na dané IP/portu.

**Kontrola na backendu:**
```bash
netstat -tlnp | grep 8080
```

Pokud backend poslouchá na `127.0.0.1`, změňte na `0.0.0.0`.

---

### Nefunguje WebSocket

**Příčina:** Chybí WebSocket headers.

**Řešení:** Při vytváření pravidla zaškrtněte **WebSocket podpora**.

---

## 🔴 Problémy s Cloudflare Proxy

### Stránka funguje bez Cloudflare, ale ne s ním

**Příčina:** Cloudflare Proxy (oranžový mráček) může způsobovat problémy s některými aplikacemi.

**Řešení:**
1. V Cloudflare DNS nastavte **DNS only** (šedý mráček) místo **Proxied**
2. Nebo v Cloudflare SSL/TLS nastavte **Full (strict)**

---

## 📋 Diagnostické příkazy

### Logy Caddy
```bash
docker logs caddy_proxy --tail 100 -f
```

### Logy CPM
```bash
docker logs cpm --tail 100 -f
```

### Test Caddy konfigurace
```bash
docker exec caddy_proxy caddy validate --config /etc/caddy/Caddyfile
```

### Reload Caddy
```bash
docker exec caddy_proxy caddy reload --config /etc/caddy/Caddyfile
```

### Zobrazit certifikáty
```bash
docker exec caddy_proxy ls -la /data/caddy/certificates/
```

### Test DNS
```bash
dig +short app.example.com
nslookup app.example.com
```

---

## 💬 Potřebujete další pomoc?

- [GitHub Issues](https://github.com/TomasZmek/cpm/issues) - Nahlásit bug
- [GitHub Discussions](https://github.com/TomasZmek/cpm/discussions) - Otázky a diskuze
