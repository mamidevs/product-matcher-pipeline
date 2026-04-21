---
name: product-matcher-pipeline
description: Kaynak urun URL'sinden kimlik cikarip TR e-ticaret sitelerinde (Amazon TR, Trendyol) ayni/benzer urunleri bulan pipeline. Content vs variant ayrimi yapar. browser_* tools + page-agent style DOM extraction kullanir.
category: software-development
---

# Product Matcher Pipeline V3

Kaynak URL'den urun kimligini cikar, hedef platformlarda arama yap, adaylari skorla. **Content vs variant ayrimi** yapar (ayni urun farkli beden/renk = variant).

## Trigger

Kullanici bir urun URL'si verip "bunu diger sitelerde bul", "fiyatlari karsilastir", "ayni urunu ara" derse.

## Browser Altyapisi

**Playwright MCP + mcporter** ile headed browser kullanilir. Built-in browser_* tools KULLANILMAZ (headless calisir, bot detection'e takilir).

**Temel komut:**
```bash
npx mcporter call --stdio "npx -y @playwright/mcp" <tool> <args> --output json
```

**Mevcut Playwright MCP tools:**
- `browser_navigate url="URL"` — sayfa ac
- `browser_snapshot` — DOM snapshot al
- `browser_click ref="selector"` — tikla
- `browser_run_code filename="FILE.js"` — JS dosyasi calistir (navigate + extract tek adimda)
- `browser_type ref="selector" text="..."` — input doldur

**Kritik kurallar:**
1. **HER ZAMAN mcporter ile Playwright MCP kullan** — headed modda acilir (--headless VERME)
2. JS extraction kodlari `~/.hermes/hermes-agent/pm-extract.js` ve `pm-search.js` dosyalarinda
3. Pipeline adim adim ilerler, her adim bir mcporter call
4. `browser_run_code` ile navigate + extract tek adimda yapilabilir (or: `pm-test-nike.js`)

## Platform Durumu (Nisan 2026)

| Platform | Urun Sayfasi | Arama | Not |
|----------|-------------|-------|-----|
| Amazon TR | Calisir | Calisir | Cookie consent, `#apex-pricetopay-accessibility-label` fiyat |
| Trendyol | Calisir | Calisir | JSON-LD ProductGroup ile varyant extraction |
| Hepsiburada | BLOKE | BLOKE | Bot koruması, headed browser bile engelleniyor |
| N11 | Planlanmadı | Planlanmadı | |

---

## Pipeline: 5 Adim

### ADIM 1: Kaynak Urun Extraction

```bash
# 1. Sayfa ac + JS calistir (tek adimda):
npx mcporter call --stdio "npx -y @playwright/mcp" browser_navigate url="SOURCE_URL" --output json
# 2. Lazy content icin scroll:
npx mcporter call --stdio "npx -y @playwright/mcp" browser_run_code filename="/home/mami/.hermes/hermes-agent/pm-extract.js" --output json
```

**Extraction JS dosyasi:** `~/.hermes/hermes-agent/pm-extract.js`
- 6-stage cascade: JSON-LD → DOM attributes → meta tags → platform-specific → generic → price fallback
- Amazon TR: `document.title` (varyant info icerir) + `#apex-pricetopay-accessibility-label` (fiyat) + body text regex (beden/renk)
- Trendyol: JSON-LD `ProductGroup` → `hasVariant` (tum varyantlar + URL'ler) + `additionalProperty` (ozellikler)

**Cikti formati:**
```json
{
  "brand": "adidas",
  "title": "adidas Handball Spezial Erkek Originals Ayakkabısı JH5450 Beyaz",
  "model": "",
  "mpn": "993940293",
  "gtin": "",
  "price": 3625.02,
  "selectedVariant": {"color": "Beyaz", "size": "45,5", "availableSizes": [...]},
  "variants": [{"color": "...", "sizes": [...], "url": "...", "price": ...}],
  "attributes": [{"name": "Materyal", "value": "Suni Deri"}, ...],
  "extractionMethod": "jsonld",
  "url": "https://..."
}
```

### ADIM 2: Arama Sorgusu Olustur

```python
query = f"{identity['brand']} {extract_model(identity['title'], identity['brand'])}"
# ORNEK: "adidas Handball Spezial"
# NOT: Color/beden EKLEME — bunlar sadece skorlama icin
```

### ADIM 3: Hedef Platformda Arama

```bash
# 1. Arama sayfasina git:
npx mcporter call --stdio "npx -y @playwright/mcp" browser_navigate url="https://www.amazon.com.tr/s?k=QUERY" --output json
# 2. Cookie consent: snapshot alip "Kabul et" butonunu tikla
npx mcporter call --stdio "npx -y @playwright/mcp" browser_snapshot --output json
npx mcporter call --stdio "npx -y @playwright/mcp" browser_click ref="Kabul et" --output json
# 3. Sonuclari cek:
npx mcporter call --stdio "npx -y @playwright/mcp" browser_run_code filename="/home/mami/.hermes/hermes-agent/pm-search.js" --output json
```

**Arama JS dosyasi:** `~/.hermes/hermes-agent/pm-search.js`
- Amazon TR: `[data-component-type="s-search-result"]` → h2 a href (URL), ASIN, price
- Trendyol: `a[href*="-p-"]` selector
- Title kisalrsa URL slug decode yapilir

**Amazon TR URL slug decode ornegi:**
```
URL: /adidas-Handball-Spezial-Günlük-Ayakkabı/dp/B0F279LF8X
→ Title: "adidas Handball Spezial Günlük Ayakkabı"
```

### ADIM 4: Detay Extraction (istege bagli)

En yuksek skorlu adaylar icin detay sayfasina gidip varyant bilgisi cek:

```bash
# 1. Detay sayfasina git:
npx mcporter call --stdio "npx -y @playwright/mcp" browser_navigate url="CANDIDATE_URL" --output json
# 2. Lazy content icin scroll + extract:
npx mcporter call --stdio "npx -y @playwright/mcp" browser_run_code filename="/home/mami/.hermes/hermes-agent/pm-extract.js" --output json
```

### ADIM 5: Skorlama + JSON Output

**Scoring engine:** `~/.hermes/hermes-agent/pm-score.py`

```python
from pm_score import score_product, score_search_results
result = score_product(source, target, target_url, target_price)
```

**Agirliklar:**

| Kriter | Agirlik | Not |
|--------|---------|-----|
| GTIN | 0.25 | Exact match |
| MPN | 0.15 | Exact match |
| Brand | 0.10 | Turkish-normalized exact |
| Model | 0.25 | extract_model → model_similarity |
| Title | 0.15 | Stopword-filtered, color-agnostic |
| Attributes | 0.10 | Ortalama similarity |

**Model Extraction:** Title'dan stopword filtreli consecutive meaningful words. Ornegin:
- "Handball Spezial Erkek Originals Ayakkabısı JH5450 Beyaz" → "handball spezial"
- "Galaxy S24 Ultra" → "galaxy s24 ultra"

**Tier Sistemi:**

| Tier | Kosul | Confidence |
|------|-------|-----------|
| exact | GTIN veya MPN match | 95-98% |
| content | Brand + Model + Title, ayni varyant (beden+renk) | 75-90% |
| variant | Brand + Model + Title, farkli varyant | 70-85% |
| similar | Brand match + zayif model/title | 50% |
| mismatch | Düşuk skor | <30% |

**Variant Matching:**
- Size: Turkish normalize → comma-to-dot → exact match (45,5 == 45.5)
- Color: Turkish normalize → substring check (beyaz in beyaz-lacivert = true)
- Mismatch: "beden: kaynak '40' vs hedef '45.5'", "renk: kaynak 'Beyaz' vs hedef 'Siyah'"

**Final JSON Output (FLAT URL yapisi — URL her zaman en ust seviyede):**
```json
{
  "source": {
    "url": "https://www.trendyol.com/...",
    "brand": "adidas",
    "title": "adidas Handball Spezial Erkek Originals Ayakkabısı JH5450 Beyaz",
    "variant": {"color": "Beyaz", "size": "45,5"},
    "price": 3625.02
  },
  "matchCount": 5,
  "matches": [
    {
      "tier": "content",
      "confidence": 90,
      "overallScore": 83.8,
      "platform": "Amazon TR",
      "title": "adidas Handball Spezial Erkek Günlük Spor Ayakkabı Beyaz 45.5",
      "brand": "adidas",
      "price": 3639.30,
      "url": "https://www.amazon.com.tr/dp/B0F279LF8X",
      "scores": {"brand": 1.0, "model": 1.0, "title": 0.46},
      "mismatches": []
    }
  ]
}
```

**URL ZORUNLU KURALI:**
- `url` alani her match icin ZORUNLUDUR. URL yoksa o match output'a eklenmez.
- `url` ic ice `target` objesine gomulmez, FLAT olarak match objesinin en ust seviyesindedir.
- `platform` alani URL'den otomatik turetilir: amazon→Amazon TR, n11→N11, trendyol→Trendyol.
- Skorlama motoru (`pm-score.py`) da bu flat yapida donus yapmalidir. `target.url` yerine dogrudan `url` kullan.

---

## Dosyalar

| Dosya | Gorev |
|-------|--------|
| `~/.hermes/hermes-agent/pm-extract.js` | Urun detay extraction (tum platformlar) |
| `~/.hermes/hermes-agent/pm-search.js` | Arama sonuclari extraction (tum platformlar) |
| `~/.hermes/hermes-agent/pm-score.py` | Scoring engine + variant matching |

## Pitfalls

- **HER ZAMAN mcporter + Playwright MCP kullan** — built-in browser_* tools headless ve bot detection'e takilir
- **mcporter STATELESS'dir** — her `npx mcporter call` yeni MCP instance baslatir. `browser_navigate` + `browser_evaluate` ayri call'lar yapilmaz, ikinci call `about:blank`'te baslar. COZUM: `browser_run_code filename="FILE.js"` ile navigate + extract'i TEK DOSYADA yapin. Dosya formati: `async (page) => { await page.goto(...); const result = await page.evaluate(() => {...}); return JSON.stringify(result); }`
- **browser_evaluate syntax** — `function` parametresi arrow function bekler: `function=() => { /* code */ }`. Inline expression calismaz.
- **Amazon TR arama title'lari cok kisa** — h2'de sadece "Nike" yazar. URL slug decode ile tam title al: `url.split('/dp/')[0].rsplit('/',1)[-1].replace('-',' ')`
- **Trendyol arama selector'lari dinamik** — class isimleri degisir. `a[href*="-p-"]` pattern kullan. Card class'lari calismaz.
- **N11 arama selector'lari** — standart card selector'lar calismaz. Fallback: `a[href*="/urun/"]` ile URL pattern matching yap.
- **Amazon TR document.title** DOM title'dan daha zengin (varyant info icerir), her zaman title icin prefer et
- **Amazon TR fiyat** `#apex-pricetopay-accessibility-label` selector'unda (standard `.a-price .a-offscreen` calismayabilir)
- **Amazon TR arama title** cok kisa ("adidas Originals") — URL slug decode ile tam title al
- **Amazon TR beden** `document.title` sonunda olabilir ("Beyaz 45.5") — regex ile cek
- **Trendyol JSON-LD** en zengin kaynak: varyantlar, URL'ler, bedenler, fiyatlar hepsi orada
- **Trendyol beden** radio button olarak `[role="radio"]` — JS click ile sec
- **Hepsiburada bot korumasi** — headed browser bile engelleniyor, simdilik atla
- **Turkce karakter normalization** — similarity hesaplamadan once `ç→c, ğ→g, ı→i, ö→o, ş→s, ü→u`
- **Arama sorgusuna color/beden EKLEME** — sadece brand + model
