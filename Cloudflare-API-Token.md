# Cloudflare API Token

Pro použití wildcard SSL certifikátů s DNS challenge potřebujete Cloudflare API token se správnými oprávněními.

## ⚠️ Důležité

API token musí mít **dvě oprávnění**:

| Oprávnění | Účel |
|-----------|------|
| **Zone → Zone → Read** | Najít ID zóny podle názvu domény |
| **Zone → DNS → Edit** | Vytvořit TXT záznam pro ACME challenge |

> **Častá chyba:** Token pouze s `Zone.DNS` nestačí! Bez `Zone.Zone.Read` Caddy nemůže najít zónu a zobrazí chybu `expected 1 zone, got 0`.

---

## 🔧 Vytvoření tokenu

### Krok 1: Přihlaste se do Cloudflare

Jděte na [dash.cloudflare.com](https://dash.cloudflare.com) a přihlaste se.

### Krok 2: Otevřete API Tokens

1. Klikněte na ikonu profilu (vpravo nahoře)
2. Vyberte **My Profile**
3. V levém menu zvolte **API Tokens**
4. Klikněte **Create Token**

### Krok 3: Vytvořte custom token

1. Klikněte **Create Custom Token** (dole)
2. Vyplňte:

| Pole | Hodnota |
|------|---------|
| **Token name** | `Caddy DNS` (nebo libovolný název) |
| **Permissions** | Zone → Zone → Read |
| | Zone → DNS → Edit |
| **Zone Resources** | Include → All zones |

> 💡 **Tip:** Můžete omezit na konkrétní zóny, ale "All zones" je pohodlnější pokud máte více domén.

3. Klikněte **Continue to summary**
4. Klikněte **Create Token**
5. **Zkopírujte token** - zobrazí se pouze jednou!

---

## 🐳 Použití v Docker

### Varianta 1: Environment variable (doporučeno)

```yaml
services:
  caddy:
    image: serfriz/caddy-cloudflare:latest
    environment:
      - CF_API_TOKEN=váš_token_zde
```

### Varianta 2: .env soubor

Vytvořte `.env` soubor:
```
CF_API_TOKEN=váš_token_zde
```

Docker Compose:
```yaml
services:
  caddy:
    image: serfriz/caddy-cloudflare:latest
    environment:
      - CF_API_TOKEN=${CF_API_TOKEN}
```

---

## ✅ Ověření funkčnosti

Po nastavení tokenu:

1. Přidejte wildcard doménu v **Settings → Wildcard SSL**
2. Vytvořte pravidlo pro subdoménu (např. `app.example.com`)
3. Zkontrolujte logy Caddy:

```bash
docker logs caddy_proxy
```

### Úspěšné získání certifikátu:
```
"logger":"tls.obtain","msg":"certificate obtained successfully","identifier":"*.example.com"
```

### Chyba - chybí Zone.Read:
```
"error":"expected 1 zone, got 0 for example.com."
```
→ Přidejte oprávnění **Zone → Zone → Read**

### Chyba - neplatný token:
```
"error":"Invalid API Token"
```
→ Zkontrolujte, že token je správně zkopírovaný

---

## 🔐 Bezpečnostní tipy

1. **Nikdy nesdílejte token** - má přístup k vašim DNS záznamům
2. **Omezte scope** - pokud je to možné, omezte na konkrétní zóny
3. **Používejte .env** - neukládejte token přímo do docker-compose.yml
4. **Rotujte tokeny** - pravidelně vytvářejte nové a mažte staré

---

## 📋 Checklist

Před vytvořením wildcard certifikátu ověřte:

- [ ] Doména je přidaná v Cloudflare (stav "Active")
- [ ] DNS servery domény směřují na Cloudflare
- [ ] API token má oprávnění `Zone.Zone.Read`
- [ ] API token má oprávnění `Zone.DNS.Edit`
- [ ] Token je nastaven v environment variable `CF_API_TOKEN`
- [ ] Používáte Caddy image s Cloudflare pluginem (`serfriz/caddy-cloudflare`)
