# Wildcard SSL certifikáty

Wildcard certifikát (`*.example.com`) pokrývá všechny subdomény jedné domény. Místo individuálních certifikátů pro každou subdoménu máte jeden sdílený.

## ✨ Výhody

| Výhoda | Popis |
|--------|-------|
| **Méně certifikátů** | Jeden certifikát pro všechny subdomény |
| **Rychlejší setup** | Nové subdomény fungují okamžitě |
| **Méně API požadavků** | Nemusíte žádat o certifikát pro každou subdoménu |
| **Soukromí** | Certificate Transparency neukazuje jednotlivé subdomény |

## ⚠️ Požadavky

- **DNS provider s API** - aktuálně podporován Cloudflare
- **Caddy s DNS pluginem** - použijte `serfriz/caddy-cloudflare` image
- **API token** - viz [[Cloudflare API Token]]

---

## 🚀 Nastavení krok za krokem

### 1. Připravte Caddy s Cloudflare pluginem

```yaml
services:
  caddy:
    image: serfriz/caddy-cloudflare:latest
    container_name: caddy_proxy
    environment:
      - CF_API_TOKEN=${CF_API_TOKEN}
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./caddy-config:/etc/caddy
      - ./caddy-data:/data
```

### 2. Přidejte wildcard doménu v CPM

1. Jděte do **Settings → Wildcard SSL**
2. Klikněte **Přidat wildcard doménu**
3. Vyplňte:
   - **Doména:** `example.com` (bez `*.`)
   - **DNS Provider:** Cloudflare
   - **Použít environment variable:** ✅ (doporučeno)
4. Klikněte **Uložit**

### 3. Vytvořte první pravidlo

1. Jděte do **Proxy pravidla → Nové pravidlo**
2. Zadejte doménu: `app.example.com`
3. V sekci **TLS Certifikát** vyberte: `🌟 Použít wildcard *.example.com`
4. Vyplňte backend a uložte

### 4. Počkejte na certifikát

Caddy automaticky:
1. Vytvoří TXT záznam `_acme-challenge.example.com`
2. Požádá Let's Encrypt o wildcard certifikát
3. Smaže TXT záznam
4. Uloží certifikát

První získání trvá 1-2 minuty. Sledujte v **Logs**.

---

## 🔧 Jak to funguje

### Struktura konfigurace

CPM generuje TLS snippet v `snippets.caddy`:

```
(wildcard-tls-example-com) {
    tls {
        dns cloudflare {env.CF_API_TOKEN}
    }
}
```

Pravidla importují tento snippet:

```
app.example.com {
    import wildcard-tls-example-com
    reverse_proxy 192.168.1.100:8080
}
```

### Automatická detekce

Při vytváření nového pravidla CPM automaticky:
1. Zkontroluje, zda doména odpovídá existujícímu wildcardu
2. Předvyplní výběr wildcard certifikátu
3. Můžete přepnout na automatický certifikát pokud chcete

---

## 📊 Správa certifikátů

### Zobrazení certifikátů

V **Certificates** uvidíte:
- `wildcard_.example.com` - wildcard certifikát
- Platnost a zbývající dny
- Tlačítka Obnovit / Smazat

### Obnovení

Caddy automaticky obnovuje certifikáty ~30 dní před expirací. Ruční obnovení:
1. Klikněte **Obnovit** u certifikátu
2. Caddy smaže a znovu získá certifikát

### Migrace existujících pravidel

Pokud máte existující pravidla s individuálními certifikáty:

1. Jděte do **Settings → Wildcard SSL**
2. U domény klikněte **Migrovat**
3. Vyberte pravidla k migraci
4. Volitelně smažte staré certifikáty

---

## ❓ Řešení problémů

### Certifikát se nevytváří

**Zkontrolujte logy:**
```bash
docker logs caddy_proxy 2>&1 | grep -i "tls\|acme\|certificate"
```

**Častá chyba - chybí Zone.Read:**
```
expected 1 zone, got 0 for example.com.
```
→ Viz [[Cloudflare API Token]]

**Chyba - rate limit:**
```
too many certificates already issued
```
→ Počkejte hodinu a zkuste znovu

### Pravidlo nepoužívá wildcard

Zkontrolujte raw konfiguraci pravidla:
1. Otevřete pravidlo v CPM
2. Mělo by obsahovat `import wildcard-tls-example-com`

Pokud ne:
1. V sekci TLS Certifikát vyberte wildcard
2. Uložte pravidlo

### Wildcard nefunguje pro hlavní doménu

Wildcard `*.example.com` pokrývá pouze **subdomény**, ne hlavní doménu `example.com`.

Pro hlavní doménu potřebujete buď:
- Samostatný certifikát (automatický)
- Nebo SAN certifikát (pokročilé)

---

## 📋 Best practices

1. **Jeden wildcard na doménu** - nekombinujte s individuálními certifikáty pro subdomény
2. **Používejte env variable** - neukládejte API token přímo do konfigurace
3. **Migrujte postupně** - nejdřív otestujte na jedné subdoméně
4. **Zálohujte před migrací** - CPM automaticky vytvoří zálohu, ale mějte vlastní
