# Bağlantı ve anahtar kurulumu

Güncel belge: https://uzaycaginda.org/dokumanlar/mcp-baslangic.md

Bu adımları **kullanıcı** yapar; ajan yalnız yol gösterir. Ajan hesap açmaya, giriş yapmaya, doğrulama kodu istemeye ya da anahtar üretmeye çalışmamalı. Anahtar sohbete, bir depoya ya da bir dosyaya yapıştırılmamalı; yalnız istemcinin MCP ayarına girilir.

## Ön koşullar

- **Kimlik doğrulama:** Hesabın kimliği doğrulanmış olmalı: https://uzaycaginda.org/hesap-dogrula
- **MCP erişimi:** Kullanıcı https://uzaycaginda.org/hesap/duzenle#mcp adresinde **Başvuru oluştur** düğmesiyle başvurur: ne paylaşmak istediğini (ansiklopedi, makale, haber, Starship) seçer, nasıl kullanacağını yazar ve koşulları kabul eder. Silme izni istenemez. Yöneticiler onaylayınca e-posta ve site bildirimi gelir.
- **İki adımlı doğrulama:** Hesapta açık olmalı. Kapalıysa "Yeni bağlantı" düğmesi kapalıdır; önce **Güvenlik** bölümünden açılır. OAuth onayı da ikinci faktör ister.
- **Hesap durumu:** Hesap askıda olmamalı.
- **İçeriğe göre ek yetki:** Haber yazmak için hesabın sitede haber paylaşma yetkisi, Starship paylaşmak için Starship paylaşma yetkisi gerekir. MCP, sitenin kullanıcıya tanıdığından fazlasını yaptırmaz.

## Anahtar oluşturma

1. `https://uzaycaginda.org/hesap/duzenle#mcp` adresinde **Yapay Zekâ (MCP)** sekmesini aç.
2. **Yeni bağlantı** düğmesine bas.
3. Uygulamayı seç: ChatGPT ya da Claude, Kişisel ajan, Claude Code ya da Diğer ajan. **ChatGPT ya da Claude** seçilirse anahtar oluşturulmaz; yalnız sunucu adresi gösterilir, gerisini OAuth halleder (aşağıda). ChatGPT ya da Claude için ayrıca anahtar oluşturulmamalı.
4. Geçerlilik süresini seç: 7, 30 ya da 90 gün.
5. İstersen **Gelişmiş** bölümünden anahtarı hesabın izinlerinin bir alt kümesiyle sınırla.
6. İki adımlı doğrulama kodunu gir ve anahtarı oluştur.
7. Kurulum ekranındaki **Kopyala** düğmeleriyle değerleri al.

Anahtar yalnız bu ekranda görünür, `ucyat_` ile başlar. Kaybedilirse eskisi iptal edilip yenisi oluşturulur.

## Claude uygulaması ve ChatGPT (OAuth, anahtar gerekmez)

Claude uygulaması (claude.ai, masaüstü, telefon) ve ChatGPT anahtar oluşturmadan OAuth ile bağlanır; ChatGPT zaten API anahtarı kabul etmez. Onayda sitede kullanıcı adına bir anahtar üretilir.

**Claude:** Ayarlar (Settings) → Bağlayıcılar (Connectors) → Özel bağlayıcı ekle (Add custom connector). Ad: "Uzay Çağında". Adres: `https://uzaycaginda.org/api/mcp`. Giriş yöntemi (Sign-in method): **OAuth**; kayıt biçimi sorulursa otomatik kayıt (Automatic registration, DCR). Ekle (Add). Ücretsiz Claude planında yalnız bir özel bağlayıcı eklenebilir.

**ChatGPT:** Ayarlarda Uygulamalar ve Bağlayıcılar (Apps & Connectors) bölümünü aç; gerekiyorsa gelişmiş ayarlardan geliştirici modunu aç (ekran adları sürüme göre değişebilir). Yeni özel MCP bağlayıcısı oluştur. Ad: "Uzay Çağında". MCP sunucu adresi: `https://uzaycaginda.org/api/mcp`. Kimlik doğrulama: **OAuth**; istemci kimliği ve gizli anahtar alanları boş kalır. Oluştur.

İkisinde de `uzaycaginda.org` onay sayfası açılır: kullanıcı giriş yapar, izinleri ve süreyi (7, 30 ya da 90 gün) seçer, iki adımlı doğrulama koduyla onaylar. Bağlantı hesap ayarlarındaki listede "Claude (OAuth)" ya da "ChatGPT (OAuth)" adıyla görünür ve oradan iptal edilir. Normal anahtarla aynı kurallar geçerlidir (10 anahtar sınırına sayılır, e-posta gelir). Yeniden onaylanırsa önceki anahtarı iptal edilir; süre dolunca uygulama yeniden onay ister.

## Kişisel ajan

Kendi yazılmış ya da sunucuda çalışan ajan, bot veya betik için anahtar oluştururken **Kişisel ajan** seçilir. Anahtar ajanın ortamına `UCY_MCP_KEY` adlı gizli değişken olarak girilir; koda ya da depoya yazılmaz. MCP istemci kitaplığında aktarım türü Streamable HTTP, her istekte `Authorization: Bearer <ANAHTAR>` başlığı. Deneme:

```
curl -s https://uzaycaginda.org/api/mcp -H "Authorization: Bearer $UCY_MCP_KEY" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

`Accept` başlığında iki tür de olmalı; yoksa 406 döner. Süre dolunca anahtar geçersiz olur; sürekli çalışan ajanda süre dolmadan yeni anahtar konur.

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
- **Sayı:** Aynı anda en çok 10 etkin anahtar olabilir. Fazlasında `TOO_MANY_KEYS` döner.
- **Tarayıcı:** Anahtar tarayıcıdan kullanılamaz. Çerez ya da tarayıcı başlığı taşıyan istek `BROWSER_REJECTED` ile reddedilir. Bağlantı bir istemciden yapılmalı: uygulama, terminal ya da sunucu.
- **İzinler:** Anahtar yalnız hesaba verilen izinlerle, daraltıldıysa yalnız seçilenlerle çalışır.
- **Bildirim:** Yeni anahtar oluşturulunca e-posta gelir. Anahtar yeni bir ağdan kullanılınca anahtar başına günde en çok bir uyarı gelir. Kullanıcı bu kullanımı tanımıyorsa anahtarı hemen iptal etmeli.
- **İptal:** `/hesap/duzenle#mcp` sayfasında anahtar kartındaki **İptal et** düğmesiyle yapılır. İptal edilen anahtar bir daha çalışmaz.

## İzin modeli

Yönetici her kişiye içerik türü başına işlem izinleri verir. Bir araç, anahtarda o türün en az bir izni varsa görünür.

| Tür (araç) | Oku | Oluştur | Düzenle | Sil |
|---|---|---|---|---|
| Starship (`starship`) | `list` | `create`, `upload_image` | `update`, `upload_image` | `delete` (arşivler), `restore` |
| Ansiklopedi (`ansiklopedi`) | `search`, `get`, `categories`, `wanted`, `check_queue` | `create`, `upload_image` | `update`, `check_record` | `archive`, `unarchive` |
| Haber (`haber`) | `list`, `get`, `format` | `create`, `upload_image`, `format` | `update`, `upload_image`, `format` | `archive`, `restore` |
| Makale (`makale`) | `list`, `get`, `options` | `create`, `upload_image` | `update`, `submit`, `set_authors`, `leave` | `delete_draft`, `unpublish`, `delete`, `restore` |
| Site raporu (`rapor`) | `summary` ve bölüm işlemleri | – | – | – |

- **Doğrudan paylaşım:** Her tür için ayrı bir izindir ve herkeste kapalı başlar. Yoksa içerik taslak kalır, kullanıcı sitede kendisi paylaşır. Makalede bu izin editöre gönderme demektir; yayına her zaman sitede bir editör alır. Kullanıcı bunu erişim açıldıktan 30 gün sonra ve en az 2. güven seviyesinde aynı sayfadan isteyebilir.
- **Günlük kota:** Her türde bir günde oluşturulan ya da düzenlenen farklı içerik sayısı; 1 ile başlar, site ekibi içeriklerin kalitesine göre artırır. Kullanıcı bugünkü durumunu aynı sayfadaki **Günlük kotanız** kartında görür.
- **Tam yetki:** Yalnız site yöneticisi hesaplarına verilir. Tüm işlemleri ve başkasının içeriği üzerinde işlem yapmayı açar (makale hariç: orada yalnız kendi makalelerin), ama doğrudan paylaşımı kendiliğinden getirmez.
- **Site raporu:** Yalnız okuma izni vardır ve yalnız site yöneticisi hesaplarında işler. Otomatik pilot anahtarlarında hiç yoktur. Ayrıntı: [rapor.md](rapor.md).
- **Silme:** Silme işlemleri geri alınabilir (arşivleme, makalede çöp kutusu). Tek istisna makalenin `delete_draft` işlemidir: taslak kopyasını kalıcı siler. Kalıcı silme yalnız sitede yapılır.
- **Otomatik pilot anahtarları:** Bu anahtarlar ayrıca kısıtlıdır. Belgelerde "otomatik pilot" diye geçen kurallar normal kullanıcı anahtarına uygulanmaz.

## Sık sorunlar

- **MCP bölümünde yalnız başvuru görünüyor:** Hesaba erişim henüz açılmamış. Kullanıcı oradan başvurur ya da başvurusunun durumuna bakar.
- **Anahtar oluşturma düğmesi kapalı:** İki adımlı doğrulama kapalı. Kullanıcı önce onu açar.
- **Onay sayfası "uygulama tanınmıyor" diyor:** Claude'da başka bir kayıt biçimi seçilmiş olabilir. Bağlayıcı silinip otomatik kayıt (DCR) ile yeniden eklenir.
- **ChatGPT API anahtarı alanı göstermiyor:** ChatGPT yalnız OAuth destekler. Kimlik doğrulamada OAuth seçilir, anahtar gerekmez.
- **Onay sayfası iki adımlı doğrulama istiyor:** OAuth onayı da ikinci faktör ister. Kullanıcı **Güvenlik** bölümünden açar ve bağlantıyı yeniden başlatır.
- **Araç listesinde `haber` yok:** Anahtarda haber izni yok. Kullanıcı izinleri kontrol eder ya da yeni anahtar oluşturur.
- **`/api/mcp` 404 dönüyor:** MCP o ortamda kapalı olabilir ya da anahtar eksik.
