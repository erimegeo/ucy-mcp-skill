# `makale` aracı

Güncel belge: https://uzaycaginda.org/dokumanlar/makale-mcp.md

Sitedeki makale editörünün karşılığıdır: kullanıcı editörde ne yapabiliyorsa bu araçla da yapılır. Tek farkı yayındır: araç **yayınlayamaz ve zamanlayamaz**. Makale taslak olarak yazılır; kullanıcı onu sitede okuyup editöre kendisi gönderir ve makale editör onayından geçer; onaydan sonrası aşağıda (Yayın akışı).

**Haber mi, makale mi?** Güncel bir olayı kısa ve kaynaklı duyuran yazı haberdir (`haber`). Bir konuyu derinlemesine anlatan, eğitici, tarihî ya da analiz türü uzun yazı makaledir. Bir kavramın ya da kurumun tarafsız başvuru maddesi ise ansiklopediye gider (`ansiklopedi`).

## İşlemler ve izinler

| İzin | İşlem | Ne yapar |
|---|---|---|
| Oku | `list` | Makalelerin, yeniden eskiye. Alanlar: `status`, `query` (başlıkta arama), `everyone: true` (herkesin yayındakileri), `limit` (1–50, varsayılan 20). Çöptekiler yalnız `status: "deleted"` ile gelir. |
| Oku | `get` | Makalenin tamamı (`id` ya da `slug`). Kendi makalende `version`, `editor_notes` ve varsa `draft_copy` da gelir. |
| Oku, Oluştur, Düzenle | `options` | Kategoriler, kaynak türleri ve alanları, sınırlar, gönderim koşulları. |
| Oku, Oluştur, Düzenle | `format` | İçerik HTML biçimlerinin kısa rehberi. |
| Oluştur | `create` | Yeni makaleyi taslak olarak kaydeder. Yalnız `title` zorunlu. |
| Oluştur, Düzenle | `upload_image` | Bilgisayardaki görseli yüklemek için 15 dakikalık bağlantı verir. Yeni makale oluşturma izni, var olan makale düzenleme izni ister. |
| Düzenle | `update` | Verilen alanları değiştirir, diğerlerine dokunmaz. |
| Düzenle | `submit` | Makaleyi editör incelemesine gönderir. "Doğrudan paylaşım: Makale" izni ister; yoksa `PUBLISH_NOT_ALLOWED`, kullanıcı `edit_url`'den kendisi gönderir. |
| Düzenle | `set_authors` | Ortak yazar ekler, çıkarır (`add_authors`, `remove_authors`: kullanıcı adları). Yalnız ana yazar ya da makalenin editörü yapabilir. |
| Düzenle | `leave` | Seni ortak yazarlıktan çıkarır. Ana yazar çıkamaz. |
| Sil | `delete_draft` | Yayındaki makalenin taslak kopyasını **kalıcı** siler; yayındaki hâli kalır. |
| Sil | `unpublish` | Yayındaki makaleyi taslağa çevirir. Yeniden yayın editör onayı ister. |
| Sil | `delete` | Makaleyi çöp kutusuna taşır (yayındaysa kalkar). Geri alınabilir. |
| Sil | `restore` | Çöpteki makaleyi taslak olarak geri getirir. |

Yalnız kullanıcının **yazarı olduğu** makaleler değiştirilebilir. "Tam yetki" bunu genişletmez.

## Durumlar

| `status` | Anlamı | `update` nereye yazar |
|---|---|---|
| `draft` | Taslak | Makaleye |
| `review` | Editör incelemesinde | Makaleye, yalnız "Doğrudan paylaşım: Makale" izniyle |
| `revision` | Editör düzeltme istedi ya da yayındaki makalenin yeni hâli inceleniyor | Makaleye |
| `ready` | Onaylı, yayınlanmayı ya da zamanını bekliyor | Makaleye, yalnız "Doğrudan paylaşım: Makale" izniyle; onay ve zamanlama düşer; önce kullanıcıya sor |
| `published` | Yayında | Ayrı **taslak kopyasına** (`saved_to: "draft_copy"`); okurların gördüğü değişmez |
| `suspended`, `on_hold` | Yönetici durdurmuş | Yazılamaz (`ARTICLE_SUSPENDED`) |
| `deleted` | Çöp kutusunda | Önce `restore` |

## Yayın akışı

1. `create` taslak açar.
2. Kullanıcı makaleyi `edit_url`'de okuyup editöre kendisi gönderir. "Doğrudan paylaşım: Makale" izni varsa `submit` de gönderir; `on_approval` zorunludur ve kararı kullanıcı verir:
   - `"publish"`: editör onayladığı anda yayına girer.
   - `"wait"`: onaylı (`ready`) bekler, kullanıcıya bildirim gider, **kendiliğinden yayınlanmaz**.
3. `"wait"` seçildiyse onaydan sonra kullanıcı https://uzaycaginda.org/paylasimlarim?durum=onaylanan sayfasına girip kendisi yayınlar ya da gün ve saat (Türkiye saati) vererek zamanlar; zamanı aynı yerden değiştirir. **Zamanlama yalnız bu yolla yapılır.** "Cuma 20.00'de yayınla" diyen kullanıcıya bunu anlat ve `"wait"` ile gönder.
4. Editör düzeltme isterse durum `revision` olur; `get` `editor_notes` verir. Düzelt; yeniden göndermeyi kullanıcı (izin varsa `submit`) yapar.
5. Onaylı makalede içerik, kapak ya da kaynak değişirse onay ve zamanlama düşer, makale yeniden editöre gider.

`get` ve `list` kendi makalelerinde `on_approval`, onaylılarda `scheduled_at` ve `next_step` verir.

## Yeni makale: iş akışı

1. **Aynısı var mı?** `list` ile kendi makalelerine, `list` + `everyone: true` + `query` ile yayındakilere bak.
2. **Üslubu öğren.** Kullanıcının yayında makalesi varsa bir ikisini `get` ile oku; başlık düzeyleri, hitap ve uzunluk oradakine uysun.
3. **Kaynakları aç ve oku.** Makaledeki her sayı, tarih ve iddia okuduğun bir kaynağa dayanmalı.
4. **`options` çağır** (oturumda bir kez yeter): kategori kodu ve kaynak türlerinin alanları.
5. **Görselleri hazırla** (aşağıda). Yerel dosya varsa önce hepsini yükle.
6. **`create` çağır.** Yanıttaki `cover` ve `images` listesinde `skipped` var mı bak; `warnings` geldiyse düzelt.
7. **Kullanıcıya göster:** `edit_url` ile taslağı sitede açıp okuyabilir. Yayında olmadığını açıkça söyle.
8. **Göndermeyi kullanıcı yapar:** `edit_url`'de okuyup editöre gönderir. Doğrudan paylaşım izni varsa ve isterse `submit` (aşağıda).

## Alanlar

| Alan | Kural |
|---|---|
| `title` | Düz metin, en çok 500 karakter. Yayındakiler çoğunlukla 30–80 karakter. |
| `excerpt` | Özet, düz metin, en çok 400 karakter. Yayındakiler 200–300 karakter. |
| `content` | HTML, en çok 200.000 karakter. |
| `category` | Kod: `astronomy`, `space-history`, `space-industry`, `astrobiology`, `mission-analysis`, `space-law`, `astrophysics`, `observation-satellites`, `cosmology`, `life-in-space`, `satellites`, `theoretical-physics`, `scientists`, `future-scenarios`, `deep-space`, `space-tech`, `planets`, `space-research`, `space-news`. |
| `tags` | En çok 30 etiket, her biri en çok 60 karakter, içinde virgül olmaz. |
| `references` | En çok 100 kaynak; aşağıda. |
| `authors` | `create`: ortak yazarların kullanıcı adları. Eklenen kişiye bildirim gider; kullanıcı istemeden ekleme. |
| `image_url`, `image_source_name` (100), `image_source_description` (200), `image_source_url` | Kapak ve künyesi. |
| `images` | İçerik görselleri, çağrı başına en çok 20. |

`tags`, `references` ve `content` verildiğinde eskisinin **tamamının** yerine geçer. Adresi (slug) site başlıktan üretir; bir kez yayınlanmış makalenin adresi değişmez.

## Kaynaklar

Her kaynak `type` ve o türün alanlarından oluşur. Sıra, numarayı belirler (ilk kaynak 1). Sık kullanılanlar:

| `type` | Zorunlu | İsteğe bağlı (bazıları) |
|---|---|---|
| `scientific_website` | `title`, `siteName`, `url` | `author`, `publishDate`, `updateDate` |
| `academic_article` | `title`, `authors`, `year`, `journal` | `doi`, `url`, `volume`, `issue`, `pages` |
| `book` | `title`, `authors`, `year`, `publisher` | `isbn`, `edition`, `pages`, `url` |
| `news` | `title`, `source`, `url` | `publishDate`, `reporter` |
| `encyclopedia` | `title`, `platform`, `url` | `accessDate` |
| `video` | `title`, `channel`, `platform`, `url` | `publishDate`, `duration` |
| `dataset` | `title`, `provider`, `url` | `version`, `publishDate` |

Diğer türler ve izinli değerler `options` yanıtındadır. Tarihler `YYYY-AA-GG`, adresler http(s). Türde olmayan alan `REFERENCE_INVALID` verir ve ileti hangi kaynağın hangi alanı olduğunu söyler.

**Metindeki rozet:** cümlenin sonuna `{{kaynak:1}}` yaz; site onu tıklanabilir `[1]` rozetine çevirir. Noktadan sonra, boşluksuz: `…300.000 km yol alır.{{kaynak:1}}`. Rozeti HTML olarak elle yazma. Kaynak listesini içeriğin sonuna yazma; site `references`'tan kendisi çizer.

## İçerik HTML'i

- **Yapı:** giriş paragrafı, sonra `<h2>` bölümler, gerekirse `<h3>` alt bölümler. Makalenin başlığı sayfada zaten vardır; içerikte tekrar yazma.
- **Metin:** `<p>`, `<strong>`, `<em>`, `<u>`, `<s>`, `<mark>`, `<sub>`, `<sup>`, `<a href="https://…">`, `<ul>`/`<ol>` + `<li><p>…</p></li>`, `<blockquote><p>…</p></blockquote>`, `<pre><code>`, `<hr>`. Hizalama: `<p style="text-align: center">`.
- **Bilgi kutusu:** `<div data-callout="info" class="rc-callout"><p>…</p></div>`. Tür: `info` (Bilgi), `note` (Not), `tip` (İpucu), `warning` (Uyarı). Etiketi site yazar, metne "Bilgi:" ekleme.
- **Açılır bölüm:** `<details class="rc-details"><summary>Başlık</summary><div data-type="detailsContent"><p>…</p></div></details>`.
- **Tablo, formül, kimya, veri grafiği, künyeli alıntı:** ansiklopedideki biçimin aynısı; [ansiklopedi-bicim.md](ansiklopedi-bicim.md) §7, §12, §13 ve §14.
- **Ansiklopedi bağlantısı:** maddesi olan kavramın ilk geçişine ver; biçimi [ansiklopedi-bicim.md](ansiklopedi-bicim.md) §4 (`search` ile maddenin `id` ve `slug`'ını bul).
- Zaman damgası (`data-ts-*`), bilgi kutusu (`infobox_data`) ve ansiklopedinin `h1`/`h2` düzeni ansiklopediye özgüdür, makalede kullanma.
- Gömülü video ve betik temizlenir.

## Görseller

**Oran 16:9 olsun** (ör. 1920×1080), kapak dahil. Makale sayfası 16:9'u tam gösterir; başka oranlar küçülür ve kenarları bulanık dolguyla kapanır.

**İki yol var:**
1. **İnternetteki görsel:** `url` doğrudan dosya adresi (https; JPEG, PNG, WebP, GIF, AVIF; en çok 10 MB), `source_url` görselin yayımlandığı sayfa. Dış görselde `source_url` **zorunludur** (kapakta `image_source_url`). Dosya adresini bulma yolları: [haber.md](haber.md) "İçerik görselleri".
2. **Bilgisayardaki dosya** (kendi çizdiğin grafik, kart, fotoğraf):
   - `upload_image` çağır; yanıttaki `id` ve `upload_url`'yi al. Var olan makale için `id` ver.
   - Her dosyayı ayrı ayrı gönder (JPEG, PNG, WebP, GIF, AVIF; en çok 50 MB):
     ```
     curl -sS --data-binary @kart-1.png -H "Content-Type: application/octet-stream" "<upload_url>"
     ```
   - Dönen `url`'yi `image_url` ya da `images[].url` alanına yaz; `create`'te o `id`'yi de ver. Bu görsellerde `source_url` gerekmez.
   - Bağlantı 15 dakika geçerlidir, süresi dolarsa aynı `id` ile yeniden iste. Bağlantıyı kimseyle paylaşma.
   - Yüklediklerinin **hepsini tek** `create`/`update` çağrısında kullan: makalede kullanılmayan dosya sonraki kayıtta silinir.

**İçerik görseli:** `{ "url", "source_url", "source_name", "caption", "alt" }`. Sayfa hepsini 16:9 ve tam genişlikte gösterir.
- `caption` görselin altındaki açıklama, `alt` ekran okuyucu için kısa tarif. İkisini de Türkçe yaz.
- Yerini kendi paragrafındaki yer tutucu belirler: `<p>{{gorsel:1}}</p>`. Numara, `images` listesindeki sıradır (o çağrı için). İki görsel arasında en az bir paragraf metin olsun.
- Görsel, anlattığı paragrafın hemen ardına gelir. Kapağı içerikte tekrarlama.
- `images` yalnız `content` ile birlikte işler.

Alınamayan görsel makaleyi engellemez: yer tutucusu silinir, yanıtta `image: "skipped"` ve `image_error` gelir. Görsel adımı yaklaşık 60 saniyede biter; çok görselli makalede önce `create`, sonra `update` ile ekle.

## `update`

1. `get` ile oku; `version`'ı sakla. Yayındaki makalede `draft_copy` varsa onun üzerinde çalış.
2. `content` değişiyorsa `version` zorunlu. İçeriği birebir koru, yalnız değişen yeri değiştir: içerikteki görsel blokları ve rozetler olduğu gibi kalmalı. Çıkardığın görsel depolamadan da silinir.
3. Var olan içeriğe yeni görsel eklemek: uygun yere `<p>{{gorsel:1}}</p>` koy, `images`'ta yalnız yenileri ver.
4. `STALE_VERSION` gelirse yeniden `get` et ve değişikliği yeni hâline uygula; eski metni üstüne yazma.
5. Kapağı kaldırmak için `remove_image: true`.
6. `autosave_minutes` (1, 5, 10; 0 kapalı) yalnız yayındaki makalenin taslak kopyasında editörün otomatik kaydetme aralığını ayarlar; kullanıcı istemedikçe verme.

`ARTICLE_LOCKED`: makaleyi başka bir yazar düzenliyor. `ARTICLE_OPEN_IN_EDITOR`: makale kullanıcının kendi editör sekmesinde açık; sekmeyi kapatmasını iste, yaklaşık iki dakika sonra dene.

## `submit`

- "Doğrudan paylaşım: Makale" izni ister; yoksa 403 `PUBLISH_NOT_ALLOWED` döner ve kullanıcı sitede kendisi gönderir.
- Kullanıcı açıkça istemeden çağırma. "Makale yaz" isteği taslağı kapsar, göndermeyi kapsamaz.
- Başlık, özet, içerik ve kategori dolu olmalıdır.
- **Gönderim koşulları:** ilk gönderimde `TERMS_REQUIRED` döner ve koşulların metni iletidedir. Metni kullanıcıya **olduğu gibi** göster. Kullanıcı kendi ağzından onaylarsa `accept_terms: true` ile yeniden çağır; onun yerine onaylama. Koşullar içeriğin nasıl üretildiğiyle ilgili maddeler de içerir: metni sen yazdıysan bunu kullanıcıya hatırlat, kararı o versin.
- **Yayındaki makale:** `submit` taslak kopyasını gönderir ve makale, editör onaylayana kadar **yayından kalkar**. Bunu göndermeden önce söyle.
- `ON_APPROVAL_REQUIRED`: yayın seçimi verilmemiş; kullanıcıya sor (Yayın akışı).
- `ALREADY_IN_REVIEW`: zaten incelemede, bir şey yapma. `ALREADY_APPROVED`: onaylı; kullanıcı sitede yayınlar ya da zamanlar.

## Örnek `create` çağrısı

```json
{
  "action": "create",
  "id": "…upload_image'in verdiği kimlik…",
  "title": "Işık yılı nedir?",
  "excerpt": "Işık yılı zaman değil uzaklık birimidir. Gökyüzüne bakarken neden geçmişe baktığımızı bu birim anlatır.",
  "category": "astronomy",
  "tags": ["ışık yılı", "uzaklık", "ışık hızı"],
  "content": "<p>Adında \"yıl\" geçtiği için çoğumuz ışık yılını bir süre sanırız. …{{kaynak:1}}</p><h2>Işık bir yılda ne kadar yol alır?</h2><p>…{{kaynak:1}}</p><p>{{gorsel:1}}</p><p>…</p>",
  "references": [
    { "type": "scientific_website", "title": "What Is a Light-Year?", "siteName": "NASA", "url": "https://…" }
  ],
  "image_url": "…yüklenen kapağın url'si…",
  "image_source_name": "Uzay Çağında Yolculuk",
  "images": [
    { "url": "…yüklenen kartın url'si…", "caption": "Işığın bir saniyede, bir günde ve bir yılda aldığı yol", "alt": "Üç basamaklı uzaklık karşılaştırması" }
  ]
}
```

(`…` olan yerler örnek için kısaltıldı.)

Yanıt: `id`, `slug`, `status: "draft"`, `edit_url`, `cover`, `images`, varsa `warnings`:
- `UNKNOWN_REFERENCE`: metinde listede olmayan bir kaynak numarası var.
- `EXTERNAL_IMAGES`: içerikte başka siteden bağlanan görsel var; `images` ile ekle.
- `ADJACENT_IMAGES`: iki görsel art arda duruyor.
- "N. formül…", "N. grafik…": sayfada bozuk görünecek parça; düzeltip `update` et.
