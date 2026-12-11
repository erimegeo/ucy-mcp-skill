# Bağlantı ve anahtar kurulumu

Güncel belge: https://uzaycaginda.org/dokumanlar/mcp-baslangic.md

Bu adımları **kullanıcı** yapar; ajan yalnız yol gösterir. Ajan hesap açmaya, giriş yapmaya, doğrulama kodu istemeye ya da anahtar üretmeye çalışmamalı. Anahtar sohbete, bir depoya ya da bir dosyaya yapıştırılmamalı; yalnız istemcinin MCP ayarına girilir.

## Ön koşullar

- **MCP erişimi:** Bir site yöneticisi kullanıcının hesabına MCP erişimi açmış olmalı. Açılınca e-posta ve site bildirimi gelir. Erişim yoksa ayarlarda MCP sekmesi görünmez; kullanıcı yöneticiye başvurur.
- **İki adımlı doğrulama:** Hesapta açık olmalı. Kapalıysa "Yeni anahtar oluştur" düğmesi kapalıdır; önce **Güvenlik** bölümünden açılır.
- **Hesap durumu:** Hesap askıda olmamalı.
- **İçeriğe göre ek yetki:** Haber yazmak için hesabın sitede haber paylaşma yetkisi, Starship paylaşmak için Starship paylaşma yetkisi gerekir. MCP, sitenin kullanıcıya tanıdığından fazlasını yaptırmaz.

## Anahtar oluşturma

1. `https://uzaycaginda.org/hesap/duzenle#mcp` adresinde **Yapay Zekâ (MCP)** sekmesini aç.
2. **Yeni anahtar oluştur** düğmesine bas.
3. Nereye kurulacağını seç: Claude, Claude Code ya da Diğer ajan.
4. Geçerlilik süresini seç: 7, 30 ya da 90 gün.
5. İstersen **Gelişmiş** bölümünden anahtarı hesabın izinlerinin bir alt kümesiyle sınırla.
6. İki adımlı doğrulama kodunu gir ve anahtarı oluştur.
7. Kurulum ekranındaki **Kopyala** düğmeleriyle değerleri al.

Anahtar yalnız bu ekranda görünür, `ucyat_` ile başlar. Kaybedilirse eskisi iptal edilip yenisi oluşturulur.

## Claude uygulaması ya da claude.ai

1. Ayarlar (Settings) → Bağlayıcılar (Connectors) → Özel bağlayıcı ekle (Add custom connector).
2. Ad: "Uzay Çağında". Adres: `https://uzaycaginda.org/api/mcp`.
3. Giriş yöntemi: API anahtarı (API key). Gönderim biçimi (Send as): "Authorization: Bearer".
4. Anahtarı yapıştır. Başına "Bearer" yazma; Claude kendisi ekler.
5. Ekle (Add).

Ücretsiz Claude planında yalnız bir özel bağlayıcı eklenebilir.

## Claude Code

```
claude mcp add --scope user --transport http uzaycaginda https://uzaycaginda.org/api/mcp --header "Authorization: Bearer <ANAHTAR>"
```

Sonra Claude Code içinde `/mcp` ile bağlantıyı gör. Komut terminal geçmişine kaydolur; ortak bilgisayarda kullanıldıysa sonra anahtarı iptal et ya da geçmişi temizle.

## Diğer ajanlar (Cursor, VS Code, Copilot vb.)

Uzak sunucu ekle. Tür sorulursa HTTP ya da "Streamable HTTP" seç. Başlık adı `Authorization`, değeri `Bearer <ANAHTAR>`. Dosyayla ayarlanıyorsa:

```json
{
  "mcpServers": {
    "uzaycaginda": {
      "type": "http",
      "url": "https://uzaycaginda.org/api/mcp",
      "headers": { "Authorization": "Bearer <ANAHTAR>" }
    }
  }
}
```

## Anahtar kuralları

- **Süre:** 7, 30 ya da 90 gün; süre dolunca anahtar `EXPIRED_TOKEN` verir.
- **Sayı:** Aynı anda en çok 5 etkin anahtar olabilir. Fazlasında `TOO_MANY_KEYS` döner.
- **Tarayıcı:** Anahtar tarayıcıdan kullanılamaz. Çerez ya da tarayıcı başlığı taşıyan istek `BROWSER_REJECTED` ile reddedilir. Bağlantı bir istemciden yapılmalı: uygulama, terminal ya da sunucu.
- **İzinler:** Anahtar yalnız hesaba verilen izinlerle, daraltıldıysa yalnız seçilenlerle çalışır.
- **Bildirim:** Yeni anahtar oluşturulunca e-posta gelir. Anahtar yeni bir ağdan kullanılınca anahtar başına günde en çok bir uyarı gelir. Kullanıcı bu kullanımı tanımıyorsa anahtarı hemen iptal etmeli.
- **İptal:** `/hesap/duzenle#mcp` sayfasında anahtar kartındaki **İptal et** düğmesiyle yapılır. İptal edilen anahtar bir daha çalışmaz.

## İzin modeli

Yönetici her kişiye içerik türü başına işlem izinleri verir. Bir araç, anahtarda o türün en az bir izni varsa görünür.

| Tür (araç) | Oku | Yaz | Düzenle | Sil |
|---|---|---|---|---|
| Starship (`starship`) | `list` | `create` | `update` | `delete` (arşivler), `restore` |
| Ansiklopedi (`ansiklopedi`) | `search`, `get`, `categories`, `wanted`, `check_queue` | `create`, `upload_image` | `update`, `check_record` | `archive`, `unarchive` |
| Haber (`haber`) | `list`, `get` | `create` | `update` | `archive`, `restore` |
| Site raporu (`rapor`) | `summary` ve bölüm işlemleri | – | – | – |

- **Onaysız yayın:** Her tür için ayrı bir izindir. Yoksa içerik taslak ya da onay bekleyen olarak kaydedilir; ayrıntı her aracın referansında.
- **Tam yetki:** Yalnız site yöneticisi hesaplarına verilir. Tüm işlemleri ve başkasının içeriği üzerinde işlem yapmayı açar, ama onaysız yayını kendiliğinden getirmez.
- **Site raporu:** Yalnız okuma izni vardır ve yalnız site yöneticisi hesaplarında işler. Otomatik pilot anahtarlarında hiç yoktur. Ayrıntı: [rapor.md](rapor.md).
- **Silme:** Silme işlemleri geri alınabilir (arşivleme). Kalıcı silme yalnız sitede yapılır.
- **Otomatik pilot anahtarları:** Bu anahtarlar ayrıca kısıtlıdır. Belgelerde "otomatik pilot" diye geçen kurallar normal kullanıcı anahtarına uygulanmaz.

## Sık sorunlar

- **MCP sekmesi yok:** Hesaba erişim açılmamış. Kullanıcı yöneticiye başvurur.
- **Anahtar oluşturma düğmesi kapalı:** İki adımlı doğrulama kapalı. Kullanıcı önce onu açar.
- **Claude bağlayıcısı çalışmıyor:** Anahtarın başında büyük olasılıkla "Bearer" var. Anahtar "Bearer" olmadan yapıştırılmalı.
- **Araç listesinde `haber` yok:** Anahtarda haber izni yok. Kullanıcı izinleri kontrol eder ya da yeni anahtar oluşturur.
- **`/api/mcp` 404 dönüyor:** MCP o ortamda kapalı olabilir ya da anahtar eksik.
