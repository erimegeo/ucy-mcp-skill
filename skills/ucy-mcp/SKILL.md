---
name: ucy-mcp
description: Uzay Çağında Yolculuk (UCY, uzaycaginda.org) sitesinin MCP sunucusunu doğru kullanma rehberi: haber (`haber`), makale yazma, görsel ve kaynak ekleme, düzenleme, editöre gönderme (`makale`), Starship anlık güncellemesi (`starship`), ansiklopedi maddesi arama, yazma, düzenleme, doğrulama (`ansiklopedi`), yönetici için salt okunur gün raporu (`rapor`); bağlantı, izinler, alan sınırları, görseller, HTML biçimi, hata kodları. Kullanıcı UCY ya da uzaycaginda.org'da haber, makale, Starship paylaşımı veya ansiklopedi maddesiyle ilgili herhangi bir şey istediğinde ya da bu araçlar (uzaycaginda sunucusu) bağlıyken bu skill'i HER ZAMAN kullan, yalnız okumak için bile. "Siteye haber at", "bu konuda makale yaz", "makale taslağımı düzelt", "Starship'e şunu yaz", "ansiklopediye madde ekle", "şu maddeyi düzelt", "sitenin bugünkü özetini çıkar", "UCY MCP'yi bağla" gibi istekler bu skill'in işidir. Use this skill for any task on the Uzay Çağında (UCY) space-science site through its MCP server.
---

# Uzay Çağında (UCY) MCP

Uzay Çağında Yolculuk, Türkçe bir uzay bilimi iletişim platformudur: haberler, makaleler, ortak yazılan bir ansiklopedi, Starship anlık akışı ve topluluk. MCP sunucusu, kullanıcının **kendi hesabıyla ve kendi izinleri dahilinde** bu içeriklerin bir kısmını bir yapay zekâ ajanına açar.

- Sunucu: `https://uzaycaginda.org/api/mcp` (Streamable HTTP, `Authorization: Bearer ucyat_…`; Claude uygulaması ve ChatGPT anahtarsız, OAuth ile bağlanır)
- Araçlar: `starship`, `haber`, `makale`, `ansiklopedi`; site yöneticisinde ayrıca salt okunur `rapor`. İstemciye göre adları `mcp__uzaycaginda__haber` gibi görünebilir. Her araç tek bir `action` alanıyla çalışır.
- Herkese açık güncel belgeler: `https://uzaycaginda.org/dokumanlar/<slug>.md`. MCP için `mcp-baslangic`, `haber-mcp`, `makale-mcp`, `ansiklopedi-mcp`, `starship-anlik`. Her seferinde okuman gerekmez. Bir hata bu skill'le açıklanamıyorsa ya da bir kural tutmuyorsa belgeye bak; belge bu skill'den yenidir.

## Başlamadan önce

1. **Araçlara bak.** `haber`, `makale`, `starship` ya da `ansiklopedi` yoksa bağlantı kurulmamış ya da anahtarda o türün izni yoktur. Kullanıcıya [references/kurulum.md](references/kurulum.md)'deki adımları anlat. Anahtarı sohbete yapıştırmasını isteme: anahtar hesabın kendisi gibidir, istemcinin ayarlarına girilir.
2. **İzinli işlemlere bak.** Her aracın şemasındaki `action` listesi yalnız bu anahtarın yapabildiği işlemleri içerir. Listede olmayan işlemi deneme, `ACTION_NOT_ALLOWED` döner. Okuma, oluşturma, düzenleme ve silme izinleri birbirini kapsamaz: örneğin `update` yoksa düzenleme izni yoktur, yeni içerik açarak dolanma; kullanıcıya hangi iznin eksik olduğunu söyle.
3. **Erişim yoksa:** kullanıcı kimliğini doğrulayıp https://uzaycaginda.org/hesap/duzenle#mcp adresinden başvurur.
4. **İşe göre ilgili referansı oku.** Sunucunun kendi kısa biçim rehberi de her yazma aracının `format` işlemindedir; bu skill'le çelişirse sunucununki geçerlidir.

| İş | Araç | Oku |
|---|---|---|
| Haber yazma, düzenleme, arşivleme | `haber` | [references/haber.md](references/haber.md) |
| Makale yazma, düzenleme, editöre gönderme | `makale` | [references/makale.md](references/makale.md); tablo, formül ve grafik için [ansiklopedi-bicim.md](references/ansiklopedi-bicim.md) §7, §12–14 |
| Starship anlık güncellemesi | `starship` | [references/starship.md](references/starship.md) |
| Ansiklopedi maddesi okuma, yazma, düzenleme | `ansiklopedi` | [references/ansiklopedi.md](references/ansiklopedi.md); madde yazarken ayrıca [ansiklopedi-bicim.md](references/ansiklopedi-bicim.md) ve [ansiklopedi-bilgi-kutusu.md](references/ansiklopedi-bilgi-kutusu.md) |
| Sitenin gün özeti (yalnız yönetici, salt okunur) | `rapor` | [references/rapor.md](references/rapor.md) |
| Bir hata kodu döndü | hepsi | [references/hata-kodlari.md](references/hata-kodlari.md) |
| Bağlantı yok, anahtar, kurulum | — | [references/kurulum.md](references/kurulum.md) |

## Temel ilkeler

**Sen taslak bırakırsın, kullanıcı paylaşır.** İçeriği baştan sona hazırlayıp hesaba taslak olarak kaydedersin. "Doğrudan paylaşım" izni o içerik türünde verilmemişse editöre gönderemez, yayınlayamaz ve yayındaki içeriği değiştiremezsin (`PUBLISH_NOT_ALLOWED`); bu izin herkeste kapalı başlar. Dolanmaya çalışma: yanıttaki `next_step` ya da `edit_url`'yi kullanıcıya ver, okuyup kontrol etmesini ve sitede kendisinin göndermesini söyle. İçerikten hesap sahibi sorumludur; uğraşılmamış, kalitesiz ya da yanıltıcı içerik kaldırılır.

**Kullanıcının adına yazıyorsun.** Her yazma işlemi kullanıcının hesabıyla yapılır. "Doğrudan paylaşım" izni varsa içerik anında yayına çıkar; haber ve Starship güncellemeleri sitenin Discord kanalına da duyurulabilir. Makale her zaman editör onayından geçer; onaydan sonra ne olacağını kullanıcı gönderirken seçer (bkz. Makale).

Onay kuralı:
- İstek bir yazma fiili içeriyorsa ("siteye at", "paylaş", "yayınla", "düzelt", "ekle") o işlem onaylıdır.
- İçeriği sen yazıyorsan ve kullanıcı metni görmeden yayına çıkacaksa, önce başlığı, özeti ve metnin ana hatlarını gösterip bir kez "yayınlayayım mı?" diye sor. Bu, haber ve yeni ansiklopedi maddesi için geçerlidir.
- Makalede taslak kaydetmek için ayrıca sorma. Editöre gönderme (`submit`) ve yayından kaldırma (`unpublish`) ayrı kararlardır: kullanıcı istemeden yapma.
- Kullanıcı "sormadan at" dediyse sorma.
- Kısa Starship notu ya da kullanıcının tam olarak tarif ettiği küçük bir düzeltme için ayrıca sorma.

**Önce oku, sonra yaz.**
- Yeni haber, makale ya da madde yazmadan önce `list` (haber, makale) veya `search` (ansiklopedi) ile aynı konunun zaten olup olmadığına bak. Çift içerik sitede kötü görünür.
- Düzenlemeden önce `get` ile güncel hâli al.

**Doğruluk pazarlık konusu değil.** Site ciddiye alınan bir bilim kaynağıdır ve yanlış bilgi istenmez.
- Her olgusal cümle, gerçekten açıp okuduğun bir kaynağa dayanmalı. Arama sonucu özeti kaynak değildir.
- Tarih, sayı, isim ve unvanı kaynaktan birebir al.
- Kaynaklar çelişiyorsa ya da tek ve zayıf bir kaynak varsa bunu metinde açıkça yaz ("kaynaklara göre", "resmî olarak doğrulanmadı").
- Uydurma alıntı, sayı ya da tarih koyma. Bilmediğini yazma.
- Yaşayan kişiler hakkında yalnız kaynaklı, kamusal ve tarafsız bilgi yaz.
- Bir kaynak açılmıyorsa (ödeme duvarı, yüklenmeyen sayfa) ona dayanma. Başka bir kaynak bul ya da kullanıcıya söyle.

**Görseller gerçek olmalı.**
- Görsel adresini asla uydurma, tahmin etme ya da biçimini değiştirme. Yalnız açtığın sayfada gördüğün doğrudan dosya adresini ver: https; JPEG, PNG, WebP, GIF ya da AVIF; en çok 10 MB.
- Sayfasında yeniden kullanımın açıkça yasaklandığı görseli kullanma.
- Ansiklopedide yalnız özgür lisanslı görsel kullan: Wikimedia Commons'ta kamu malı, CC BY ya da CC BY-SA; NASA ve ESA'nın kamu malı görselleri.
- Bilgisayardaki dosya bütün araçlarda `upload_image` ile yüklenir. Kendi çizdiğin grafik ya da kartı en çok makalede kullan; çizim olduğu belli olsun, gerçek fotoğraf gibi sunma.
- Görseli site kendisi indirir. İndiremezse işlem yine yapılır ve yanıtta `image: "skipped"` ile `image_error` gelir. Bunu kullanıcıya bildir.

**Dil: sade ve doğal Türkçe.**
- Kısa, somut cümleler kur. Kesme işareti düz `'` olsun (`NASA'nın`).
- Yapay zekâ kokan kalıplardan kaçın: "günümüzde önemli bir yere sahiptir", "sonuç olarak", "heyecan verici", "devrim niteliğinde", boş övgü, gereksiz özet cümlesi.
- Yabancı kurum ve görev adlarını ilk geçişte Türkçe açıklamasıyla ver.
- Saat Türkçe biçimde yazılır: `02.33`. Saat dilimi `TSİ` (UTC+3) olur. Kaynak UTC veriyorsa TSİ'ye çevir.
- Tarih "7 Aralık 2026" biçiminde, sayılar "10 milyar", "4.250 kg", "8,4 kW" biçiminde yazılır.

**Sınırları boşa harcama.**
- **Günlük kota:** her içerik türünde bir günde oluşturulan ya da düzenlenen farklı içerik sayısı sınırlıdır; herkes 1 ile başlar. Dolunca `DAILY_QUOTA` gelir. Aynı içeriği o gün düzeltmek ve önceki günlerde MCP ile açılmış taslağı sürdürmek kotadan düşmez. Tek içeriği eksiksiz hazırla; kotayı site ekibi içeriklerin kalitesine göre artırır.
- **Kullanıcının kendi ayarı:** kullanıcı https://uzaycaginda.org/hesap/duzenle#mcp sayfasındaki **Yapılandır** penceresinden bir içerik türünü kapatabilir (`ACTION_NOT_ALLOWED`), günlük sınırı düşürebilir (`DAILY_QUOTA`) ya da yalnız taslak isteyebilir (`PUBLISH_NOT_ALLOWED`). Bu onun tercihidir: dolanma, gerekirse nereden değiştireceğini söyle.
- Ayrıca başarılı her yazma işlemi günlük işlem sınırına sayılır: `create`, `update`, `delete`, `restore`, `archive`, `unarchive`, `upload_image`, makalede ayrıca `submit`, `set_authors`, `leave`, `delete_draft`, `unpublish`; yüklenen her dosya da. Sınır kişi başınadır, bütün anahtarlar birlikte sayılır. Gereksiz `update` yapma.
- Hız sınırı aşılırsa `RATE_LIMITED` döner, `Retry-After` kadar bekle.

**Hataları doğru ele al.**
- 401 ve 403'te tekrar deneme: anahtar ya da yetki sorunudur. Kullanıcıya hangi iznin eksik olduğunu söyle.
- 429 ve 503'te bekleyip bir kez daha dene.
- 409'da durumu yeniden oku. Ansiklopedide `REVISION_CONFLICT` sayfanın arada değiştiği anlamına gelir: `get` ile güncel hâli al, değişikliği yeniden uygula. Makalede aynı anlama gelen kod `STALE_VERSION`'dır.
- `NEWS_ID_CONFLICT` ya da bağlantı kopması gibi belirsiz bir durumda tekrar `create` etmeden önce `list` ile haberin oluşup oluşmadığına bak. Yoksa çift haber çıkar.

## Kısa iş akışları

### Haber

1. `list` ile son haberlere bak; konu zaten varsa yeni haber yazma, kullanıcıya söyle.
2. Kaynakları aç ve oku. Haber en az bir güvenilir kaynağa dayanır, kaynaklar 1–10 adettir.
3. Metni yaz:
   - başlık en çok 200 karakter,
   - özet en çok 300 karakter,
   - içerik HTML; `<p>`, `<h2>`, `<strong>`, `<em>`, `<a>`, `<blockquote>`, `<ul>`/`<ol>`.
   - Kaynak listesini içeriğe yazma, `sources` alanına koy.
4. Kategori seç (19 sabit kategoriden biri). Kapak için `image_url` ver. Uzun ve görsel bir haberse `images` ile içerik görselleri ekle; yer tutucu `<p>{{gorsel:1}}</p>` biçimindedir ve iki görsel arasında en az bir paragraf olmalıdır.
5. Onay kuralına göre (yukarıda) önizleme göster ya da doğrudan `create` çağır.
6. Yanıttaki `status` alanına bak. `published` hemen yayında demektir, `draft` taslaktır; kullanıcı onu https://uzaycaginda.org/paylasimlarim?bolum=haber sayfasında okuyup kendisi yayınlar. "Doğrudan paylaşım" izni yoksa yayındaki haber de değiştirilemez. Kullanıcıya `url`'yi ve atlanan görselleri bildir.

Ayrıntı, alan sınırları ve örnek çağrı: [references/haber.md](references/haber.md).

### Makale

1. `list` ile aynı konunun olup olmadığına bak; kullanıcının yayındaki bir makalesini `get` ile okuyup üslubunu öğren.
2. Kaynakları aç ve oku. `options` ile kategori kodunu ve kaynak türlerinin alanlarını al.
3. Bilgisayardaki görseller için `upload_image` çağır, dosyaları verilen bağlantıya `curl` ile gönder. Görseller 16:9 olsun.
4. `create` çağır: `title`, `excerpt`, `category`, `tags`, `content` (HTML), `references`, kapak ve `images`. Metinde görsel yeri `<p>{{gorsel:1}}</p>`, kaynak rozeti `{{kaynak:1}}`.
5. Kullanıcıya `edit_url`'yi ver, makalenin **taslak** olduğunu ve okuyup editöre oradan kendisinin göndereceğini söyle.
6. Yalnız "Doğrudan paylaşım: Makale" izni varsa ve kullanıcı isterse `submit` ile sen gönderebilirsin. Önce ona sor: editör onaylayınca makale kendiliğinden yayına mı girsin (`on_approval: "publish"`), yoksa onaylı olarak beklesin mi (`"wait"`)? Zamanlamak isteyen `"wait"` seçer; onaydan sonra https://uzaycaginda.org/paylasimlarim?durum=onaylanan sayfasından kendisi yayınlar ya da zamanlar. Gönderim koşullarını ona göster, onun yerine onaylama.

Düzenlerken önce `get`, sonra `version` ile `update`. Yayındaki makalede değişiklik ayrı bir taslak kopyasına yazılır. Ayrıntı: [references/makale.md](references/makale.md).

### Starship anlık güncellemesi

Kısa, kaynak adresli bir güncellemedir:
- başlık en çok 120 karakter,
- görünen metin en çok 400 karakter,
- `source_url` zorunludur ve içerikte bağlantı olarak geçmelidir.

Aynı kaynak için ikinci güncelleme `DUPLICATE_SOURCE` verir. "Doğrudan paylaşım" izni yoksa güncelleme taslak (`draft`) kalır: kullanıcı onu https://uzaycaginda.org/starship/anlik sayfasının başındaki **Taslaklarınız** bölümünden yayınlar. Yayındaki güncelleme de değiştirilemez; yayınlanınca Discord'a da gider. Ayrıntı: [references/starship.md](references/starship.md).

### Ansiklopedi

1. **Var olanı bul.** `search` ile ara (2–100 karakter); varsa `get` ile oku.
2. **Kategori kimliklerini al.** `categories` ile alıp 2–3 kategori seç, birini birincil yap.
3. **Görselleri yükle.** `upload_image` ile önce yükle; dönen `src`, `srcset` ve diğer alanlarla görsel bloğunu kendin yaz.
4. **Yeni madde için `create` çağır.** `title`, `slug` ve `article_type` zorunludur, ayrıca `content_html`, `infobox_data`, `references`, `meta_description` ve `categories` ver. `status` verilmezse sayfa taslak olur.
5. **Var olan madde için `update` çağır.** Şunlara dikkat et:
   - Verilmeyen alan değişmez. Verilen alan eskisinin **tamamının** yerine geçer: `content_html` gönderiyorsan maddenin bütün içeriğini gönder.
   - Bu yüzden önce `get` ile oku. Yalnız değişen yeri değiştir; HTML'i yeniden biçimlendirme ya da "düzeltme".
   - `base_revision_number` (get'teki `revision_number`) ve yayında `edit_summary` zorunludur.
6. **Biçime uy.** HTML biçimi sitenin diğer maddeleriyle birebir aynı olmalı: kaynak rozetleri, bölüm başlıkları, iç bağlantılar, tablolar, zaman damgaları, formüller, grafikler, "Dış Bağlantılar". Bkz. [references/ansiklopedi-bicim.md](references/ansiklopedi-bicim.md).
7. **Ne yazılacak, ne doğrulanacak?** `wanted` sitede bağlantı verilen ama yazılmamış maddeleri, `check_queue` doğrulanacak maddeleri sırayla verir. Doğrulamada yalnız kaynakla kanıtlanan hatayı en küçük değişiklikle düzelt, emin olamadığını işaretle ve sonucu `check_record` ile kaydet.

Ayrıntı: [references/ansiklopedi.md](references/ansiklopedi.md).

### Site raporu

Yalnız site yöneticisinin anahtarında bulunur ve hiçbir şey yazmaz. Akşam özeti için `summary` çağır (`date` verilmezse bugün, İstanbul saati). Bekleyen kuyruklar raporun üretildiği anı gösterir. Rapor kullanıcı adları ve güvenlik özetleri içerir; herkese açık bir yere yazma. Ayrıntı: [references/rapor.md](references/rapor.md).

## İş bitince kullanıcıya rapor

Kısa ve somut yaz:
- ne yapıldı (oluşturuldu, güncellendi, gönderildi, arşivlendi);
- son durum (`published` ya da `draft`) ve bunun anlamı; taslaksa **yayında olmadığı** ve kullanıcının onu nereden paylaşacağı; onaylı makalede kullanıcının sitede ne yapacağı;
- sitedeki adres (`url`; makale taslağında `edit_url`);
- eklenen ve atlanan görseller, atlananın hata kodu ve sebebi;
- emin olunamayan bilgiler.

Yapmadığın bir şeyi yapılmış gibi yazma. Örneğin yanıtta `image: "skipped"` geldiyse görsel eklenmemiştir.
