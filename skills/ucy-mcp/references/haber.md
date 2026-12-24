# `haber` aracı

Güncel belge: https://uzaycaginda.org/dokumanlar/haber-mcp.md

## İşlemler ve izinler

| İzin | İşlem | Ne yapar |
|---|---|---|
| Oku | `list` | En yeni haberler, yeniden eskiye. Yayındakiler ve kendi haberlerin. Alan: `limit` (1–50, varsayılan 20). |
| Oku | `get` | Haberin tamamı. Alan: `id` ya da `slug`. |
| Oluştur | `create` | Yeni haber. |
| Oluştur, Düzenle | `upload_image` | Bilgisayardaki görsel için yükleme bağlantısı; dönen `url` `image_url` ya da `images[].url` alanına yazılır, `create`'te aynı `id` verilir. |
| Oku, Oluştur, Düzenle | `format` | İçerik HTML biçimlerinin kısa rehberi (tablo, formül, grafik dahil). |
| Düzenle | `update` | Var olan haberi değiştirir. Verilmeyen alan değişmez. |
| Sil | `archive` | Yayındaki haberi arşivler; sitede görünmez olur. Geri alınabilir. Alan: `id`. |
| Sil | `restore` | Arşivdeki haberi yeniden yayınlar. "Doğrudan paylaşım" ister. Alan: `id`. |

- **`list` yanıtı:** Her satırda `id`, `title`, `slug`, `status`, `category`, `excerpt`, `published_at`, `created_at`, `mine` (senin haberin mi) ve `url` gelir.
- **Ön koşul:** Hesabın sitede haber yazma yetkisi olmalı; yoksa `NO_NEWS_PERMISSION` (403).
- **Doğrudan paylaşım: Haber:**
  - Bu izin varsa `create` haberi hemen yayınlar (`status: "published"`).
  - Yoksa haber taslak olur (`status: "draft"`) ve kullanıcı onu https://uzaycaginda.org/paylasimlarim?bolum=haber sayfasında okuyup kendisi yayınlar.
  - İzinsiz `restore` `PUBLISH_NOT_ALLOWED` (403) döner.
- **Başkasının haberi:** Yalnız tam yetkiyle düzenlenebilir; yoksa `NOT_AUTHOR`.
- **İncelemedeki haber:** Düzenlenemez (`ON_HOLD`).
- **Görünürlük:**
  - `list` ve `get` yayındaki haberleri ve kendi haberlerini gösterir.
  - Başkasının taslağı yokmuş gibi `NOT_FOUND` döner.
  - Admin ya da editör rolündeki hesap ve tam yetkili anahtar başkasının taslaklarını da görür.
- **Puan:** MCP ile yayınlanan haber UCP puanı kazandırmaz.

## `create` alanları

| Alan | Zorunlu | Kural |
|---|---|---|
| `title` | evet | Düz metin, en çok 200 karakter. |
| `excerpt` | evet | Özet, en çok 300 karakter. Yayındakiler genelde 220–300 karakter, 1–2 cümle. |
| `content` | evet | HTML, en çok 60.000 karakter. |
| `sources` | evet | 1–10 kaynak: `{ "title", "url" (https), "description" (isteğe bağlı) }`. |
| `category` | hayır | Aşağıdaki 19 kategoriden biri, yazımı birebir. Verilmezse `Starship`. |
| `image_url` | hayır | Kapak: doğrudan görsel dosyasının https adresi. |
| `image_source_url` | hayır | Kapağın yayımlandığı sayfa. Verilmezse ilk kaynak. |
| `images` | hayır | İçerik görselleri, en çok 10 (aşağıda). |

**Kategoriler:** Yapay Zeka, Roketler ve Uzay Araçları, Çin Uzay Endüstrisi, Japon Uzay Endüstrisi, ESA haberleri, NASA haberleri, TUA haberleri, Rusya Uzay Endüstrisi, Rocket Lab Haberleri, Blue Origin Haberleri, Starship, SpaceX, Starlink, Bilim, Astronomi, Genel, Ay Keşfi, Mars Keşfi, Hindistan Uzay Endüstrisi.

**Adres (slug):** Site üretir: kategori öneki ve 6 haneli sayı, ör. `nasa-430242`, `starship-135985`. Sen seçmezsin ve sonradan değişmez.

**Yanıt:** `id`, `slug`, `status`, `url`; kapak için `image` (`attached`, `skipped` ya da `none`), `image_error`, `image_origin` (`agent` ya da `source_page`); içerik görselleri verildiyse `images` listesi; varsa `warnings`.

## İçerik HTML'i

Site içeriği temizler. Sitenin kendi depolaması dışındaki görseller, `picture`, `video` ve `audio` atılır. Yayındaki haberlerin kullandığı yapı:

- Giriş: haberin özünü veren 1–2 `<p>` paragrafı. İlk paragraf ne, kim, ne zaman sorularını yanıtlar.
- Alt başlıklar: `<h2>Cümle düzeninde başlık</h2>`. Uzun haberde 2–4 tane.
- Vurgu: `<strong>`, `<em>`. Bağlantı: `<a href="https://…">`. Alıntı: `<blockquote>`. Liste: `<ul>`/`<ol>` + `<li>`.
- Kaynak gösterme metnin içinde doğal biçimde yapılır: "NASA'nın açıklamasına göre", "Spaceflight Now'ın aktardığına göre". Kaynak listesi içeriğe yazılmaz, `sources` alanına konur.
- Kesinleşmemiş bilgi için tarafsız dil kullan: "SpaceX henüz resmî bir tarih açıklamadı".
- **Uzunluk** (`content` HTML karakteri):
  - Kısa haber: 1.500–2.500 karakter, 3–5 paragraf, alt başlık gerekmez.
  - Uzun haber: 4.000–8.000 karakter, 6–12 paragraf, 2–4 `<h2>`.
  - Yayındaki örnekler: Roman teleskobu haberi ~4.200, Starship Flight 16 haberi ~2.300 karakter.
  - Dolgu yapma: kaynakta olmayanı uzatmak için ekleme.

Örnek başlıklar (yayından):
- "Roman Uzay Teleskobu'ndan ilk görüntüler: Samanyolu merkezinde 300 milyon yıldız tek mozaikte"
- "Starship Flight 16 yaklaşıyor: Ship 43 testleri tamamladı, hava sahası uyarısı 16 Aralık'tan başlıyor"

## Kapak görseli

- **Görselin alınması:** `image_url` verilirse site görseli kendisi indirir: JPEG, PNG, WebP, GIF ya da AVIF, en çok 10 MB. Görsel kırpılmaz.
- **`image_url` yoksa:** Site ilk kaynağın önizleme görselini (og:image / twitter:image) eklemeyi dener.
- **Kaynak listesi:** Görselin kaynağı listede yoksa "Kapak görseli" adıyla kaynaklara eklenir. Kaynak sayısı 10 ise eklenmez.
- **Alınamazsa:** Haber yine oluşur. Yanıtta `image: "skipped"` ve `image_error` gelir.
- **`update`:** Kapak `image_url` (ve `image_source_url`) ile eklenir ya da değişir, `remove_image: true` ile kalkar. Kapak `skipped` olduysa başka bir dosya adresiyle `update`'te yeniden dene ve kullanıcıya söyle.
- **İçerik görseli verdiysen kapağı da sen ver:** `image_url` vermezsen site ilk kaynağın önizleme görselini kapak yapar. Bu görsel içerik görsellerinden biriyle aynı olabilir. Bu yüzden içerik görseli kullanıyorsan kapağı `image_url` ile kendin seç ve içerikte tekrar etme.

## İçerik görselleri (`images`)

Uzun ve görselle desteklenebilen haberlerde kullan. Kısa haberde 0–2, uzun ve görsel bir haberde 10'a kadar görsel koy. Kaba ölçü: her 2–3 paragrafa en çok bir görsel. Her görsel metinde anlatılan bir şeyi göstermeli; yalnız sayı artsın diye görsel ekleme.

**Doğrudan dosya adresini bulma:**
- Sayfanın `og:image` meta etiketine bak.
- `<img>` öğesinin `srcset` listesindeki en büyük sürümü al.
- Görsel galerisi varsa "indir" ya da "full resolution" bağlantısını kullan.
- Commons'ta dosya sayfasındaki "Original file" ya da 1280–2560 px küçük resim (`upload.wikimedia.org/…`) adresini kullan.
- Adres `.jpg`, `.png`, `.webp`, `.gif` ya da `.avif` dosyasına gitmeli. HTML sayfası olmamalı.

**Lisans:** Haberde herkese açık her kaynaktan görsel kullanılabilir. Yalnız sayfasında yeniden kullanımın açıkça yasaklandığı görselleri kullanma. Bu, ansiklopediden gevşektir; ansiklopedide yalnız özgür lisans kabul edilir. Görselin künyesi açıklamada (`caption`) ve kaynak bağlantısında görünür.

- **Biçim:** Her görsel `{ "url": "https://…", "source_url": "https://…", "caption": "…" }` olur.
  - `url`: doğrudan dosya; kapakla aynı kurallar.
  - `source_url`: görselin yayımlandığı sayfa; verilmezse ilk kaynak.
  - `caption`: görselin altındaki düz metin açıklama.
- **Yer tutucu:** Her görsel içerikte kendi paragrafındaki yer tutucuyla yerleşir: 1. görsel `<p>{{gorsel:1}}</p>`, 2. görsel `<p>{{gorsel:2}}</p>`. Site görseli indirir ve yer tutucunun yerine açıklama ve kaynak bağlantılı görsel bloğunu koyar.
- **Yerleşim:** Görseli anlattığı paragrafın hemen ardına koy ve görselleri paragraflar arasına dağıt. İki yer tutucu art arda gelmesin, aralarında en az bir paragraf metin olsun. Art arda görsel reddedilmez ama yanıtta `warnings: ["ADJACENT_IMAGES"]` gelir; sonraki `update`'te düzelt.
- **Kapağı tekrar etme:** Kapak görselini içerikte yeniden kullanma.
- **Açıklama:** `caption` Türkçe olsun: ne gösterdiği ve sonunda künyesi. Örnek: "Roman'ın gözünden Karina Bulutsusu (Görsel: NASA)". Açıklamaya bağlantı yazma.
- **Yanıt:** `images: [{ "index": 1, "image": "attached" }, { "index": 2, "image": "skipped", "image_error": "…" }]` biçiminde gelir.
  - Yer tutucusu olmayan görsel indirilmez: `IMAGE_NOT_PLACED`.
  - Alınamayan görselin yer tutucusu silinir, haber yine kaydedilir.
  - Görsel adımı yaklaşık 60 saniyede biter; yetişmeyen görsel `IMAGE_TIMEOUT` ile atlanır.
  - 10'dan çok görsel `IMAGES_INVALID` (400) döner.

## `update`

- **Alanlar:** `id` zorunlu; `title`, `excerpt`, `content`, `category`, `sources` ve `images`. Verilmeyen alan değişmez.
- **Değişmeyen:** Adres değişmez.
- **Yayındaki haber:** "Doğrudan paylaşım: Haber" izni yoksa değiştirilemez (`PUBLISH_NOT_ALLOWED`); kullanıcı sitede düzenler.
- **Değişiklik yoksa:** Hiçbir alan verilmezse `NO_CHANGES` döner.
- **İçerik görselleri:**
  - `images` yalnız `content` ile birlikte işe yarar; yeni `content` içindeki yer tutuculara yerleşir.
  - İçerikte kalan site görselleri korunur.
  - İçerikten çıkardığın görsel depolamadan da silinir.
- **Var olan habere görsel eklemek:**
  1. `get` ile içeriği al.
  2. İçeriği birebir koru, yalnız uygun yerlere `<p>{{gorsel:N}}</p>` ekle.
  3. `update` ile `id`, `content` ve `images` gönder.

## Örnek `create` çağrısı

```json
{
  "action": "create",
  "title": "Roman Uzay Teleskobu'ndan ilk görüntüler yayımlandı",
  "excerpt": "NASA, Nancy Grace Roman Uzay Teleskobu'nun ilk yedi görüntüsünü yayımladı. Karelerden biri 10 milyardan fazla piksel içeriyor.",
  "category": "NASA haberleri",
  "content": "<p>NASA, Nancy Grace Roman Uzay Teleskobu'nun ilk yedi görüntüsünü 7 Aralık'ta yayımladı. …</p><h2>Yıldız doğum bölgeleri</h2><p>NASA'ya göre Karina Bulutsusu'nun görüntüsü … </p><p>{{gorsel:1}}</p><p>Teleskop ayrıca …</p>",
  "sources": [
    { "title": "NASA Releases First Images From Nancy Grace Roman Space Telescope", "url": "https://www.nasa.gov/news-release/…", "description": "NASA'nın resmî basın açıklaması" }
  ],
  "image_url": "https://…/kapak.jpg",
  "image_source_url": "https://www.nasa.gov/news-release/…",
  "images": [
    { "url": "https://…/carina.jpg", "source_url": "https://science.nasa.gov/…", "caption": "Roman'ın gözünden Karina Bulutsusu'nun bir bölümü (Görsel: NASA, STScI)" }
  ]
}
```

(`…` olan yerler örnek için kısaltıldı; gerçek çağrıda tam ve açılmış adresler kullanılır.)

## Sık durumlar

- **`create` taslak oluşturdu:** Hesapta "Doğrudan paylaşım: Haber" izni yok. Taslağı kullanıcı sitede kendisi yayınlar; `next_step`'teki adresi ona ver.
- **`ON_HOLD`:** Haber incelemede. İnceleme bitene kadar bekle.
- **`SOURCES_INVALID`:** Bir kaynak adresi geçersiz ya da https değil. Adresi düzelt.
- **Görsel `skipped`:** Görsel eklenmedi. `image_error` kodunu kullanıcıya bildir. İçerik görseli başka bir doğrudan dosya adresiyle `update`'te yeniden denenebilir; kapak da.
- **`NEWS_ID_CONFLICT` ya da `SLUG_CONFLICT`:** Haber zaten oluşmuş olabilir. `list` ile bak, yoksa tekrar dene.
