# Uzay Çağında (UCY) MCP skill'i

[Uzay Çağında Yolculuk](https://uzaycaginda.org) sitesinin MCP sunucusunu Claude'un rahat ve doğru kullanması için hazırlanmış bir skill. Skill, Claude'a şunları öğretir:

- **Araçlar:** `haber` ile haber yazma ve düzenleme, `makale` ile makale yazma, görsel ve kaynak ekleme ve editöre gönderme, `starship` ile Starship anlık güncellemesi paylaşma, `ansiklopedi` ile madde arama, okuma, yazma ve düzenleme; site yöneticisi için salt okunur `rapor` ile sitenin gün özeti.
- **Kurallar:** izinler, taslak ve yayın farkı, alan sınırları, görsel ekleme ve hata kodları.
- **Ansiklopedi biçimi:** maddelerin HTML biçimi (kaynak rozetleri, iç bağlantılar, bilgi kutusu, tablolar, görseller), yayındaki maddelerden çıkarılmış olarak.
- **Yazım ilkeleri:** doğruluk, kaynak gösterme ve Türkçe üslup.

Skill yalnız bilgi ve yönergedir; içinde anahtar ya da sır yoktur. Güncel kurallar her zaman sitenin belgelerindedir: https://uzaycaginda.org/dokumanlar/mcp-baslangic

## 1. Önce MCP bağlantısı

Skill tek başına siteye bağlanmaz; Claude'un önce UCY MCP sunucusuna bağlı olması gerekir.

1. Hesabının kimliği doğrulanmış olmalı (https://uzaycaginda.org/hesap-dogrula). Sonra https://uzaycaginda.org/hesap/duzenle#mcp adresindeki **Başvuru oluştur** düğmesiyle MCP erişimine başvur; yöneticiler onaylayınca erişimin açılır. Yapay zekâ taslak bırakır, okuyup paylaşmak sana aittir; her içerik türünde günde 1 içerikle başlarsın. Hesabında iki adımlı doğrulama da açık olmalı.
2. Bağlan:
   - **Claude uygulaması / claude.ai ve ChatGPT:** Anahtar gerekmez. Özel bağlayıcı ekle, adres `https://uzaycaginda.org/api/mcp`, giriş yöntemi OAuth. Açılan sayfada giriş yapıp iki adımlı doğrulama koduyla onayla.
   - **Claude Code:** `https://uzaycaginda.org/hesap/duzenle#mcp` adresinden bir anahtar oluştur, sonra:
     ```
     claude mcp add --scope user --transport http uzaycaginda https://uzaycaginda.org/api/mcp --header "Authorization: Bearer <ANAHTAR>"
     ```

Ayrıntı: [skills/ucy-mcp/references/kurulum.md](skills/ucy-mcp/references/kurulum.md)

Anahtarı kimseyle paylaşma, sohbete ya da bir depoya yapıştırma.

## 2. Skill'i ekle

### Claude Code (eklenti olarak)

```
/plugin marketplace add erimegeo/ucy-mcp-skill
/plugin install ucy-mcp@uzaycaginda
```

### Claude Code (elle)

```
git clone https://github.com/erimegeo/ucy-mcp-skill.git
cp -r ucy-mcp-skill/skills/ucy-mcp ~/.claude/skills/
```

### Claude uygulaması / claude.ai

1. [`dist/ucy-mcp.zip`](dist/ucy-mcp.zip) dosyasını indir.
2. Ayarlar → Yetenekler (Capabilities) → Skills bölümünde **Upload skill** ile zip'i yükle.
3. Skill'in çalışması için aynı sayfada kod çalıştırma (code execution) açık olmalı.

## Kullanım

Bağlantı ve skill kuruluyken Claude'a doğal biçimde yaz:

- "ESA'nın Argonaut sözleşmesi hakkında kaynaklı bir haber yaz, görsel koy ve siteye at."
- "Kara delikler hakkında eğitici bir makale yaz, kaynaklı ve görselli olsun; taslak olarak kaydet."
- "Starship'e paylaş: FAA Flight 16 lisansını verdi, kaynak <adres>."
- "Ansiklopedideki turksat-6a maddesinde fırlatma saatini kaynağıyla düzelt."
- "Ansiklopediye Kármán çizgisi maddesini yaz, taslak olarak kaydet."

Claude yazmadan önce var olan içeriğe bakar ve kaynakları açıp okur. Kendi yazdığı uzun metni yayınlamadan önce sana gösterir; makaleyi yayınlamaz: taslak olarak kaydeder, sen isteyince editöre gönderir. İş bitince sonucu ve adresi bildirir.

## İçerik

```
skills/ucy-mcp/
├── SKILL.md                          # ana yönerge
└── references/
    ├── kurulum.md                    # bağlantı, anahtar, izin modeli
    ├── haber.md                      # haber aracı
    ├── makale.md                     # makale aracı
    ├── starship.md                   # Starship aracı
    ├── ansiklopedi.md                # ansiklopedi aracı
    ├── ansiklopedi-bicim.md          # madde HTML biçimi
    ├── ansiklopedi-bilgi-kutusu.md   # bilgi kutusu alanları
    └── hata-kodlari.md               # hata kodları
```

Skill değişince `dist/ucy-mcp.zip` yeniden üretilmeli:

```
cd skills && rm -f ../dist/ucy-mcp.zip && zip -r ../dist/ucy-mcp.zip ucy-mcp
```
