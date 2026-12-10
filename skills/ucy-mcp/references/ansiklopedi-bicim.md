# Ansiklopedi HTML biçimi

Bu kılavuz, sitede yayında olan maddelerin `content_html`'inden çıkarıldı; örnek parçalar gerçek maddelerden birebir alındı (uzun yerler `…` ile kısaltıldı). Yeni madde ve düzenlemeler bu biçimden şaşmamalı. Site HTML'i temizler, ama biçimi senin yerine düzeltmez. Biçimi bozuk bir madde sitede kırık görünür: rozetler çalışmaz, bölümler ayrılmaz.

Genel:
- HTML tek satırdır: etiketler arasında satır sonu ya da girinti yok.
- Kullanılan etiketler: `p strong em h1 h2 hr a span ul li div table colgroup col tbody tr th td img`. `h3`, `blockquote`, `figure`, `br` ve satır içi `style` kullanılmaz.
- Metin Türkçe; kesme işareti düz `'` (`Roketsan'ın`). Metin içinde `&` → `&amp;`, `<` → `&lt;`; `"` metinde düz kalır. Nitelik (attribute) değerlerinde `"` → `&quot;`, `&` → `&amp;`.

## 1. Giriş (lead) paragrafları
Madde `<p><strong>Başlık</strong> …` ile başlar (neredeyse her maddede). Genellikle 2 giriş paragrafı; ilk cümle tanım cümlesidir. Yabancı resmî ad `<em>` ile.

```html
<p><strong>Mehmet Fatih Kacır</strong> (d. 1984, İstanbul), Türk endüstri mühendisi, girişimci ve siyasetçidir. <span data-ts-id="f584ee94-71e6-49a8-944c-85e440d649c2" data-ts-type="as_of" data-ts-from="2026-10-06" data-ts-to="2027-06-30" data-ts-expires="2027-06-30T23:59:59Z">Haziran 2023'ten bu yana Türkiye Cumhuriyeti Sanayi ve Teknoloji Bakanı olarak görev yapmaktadır.</span><span data-reference="true" data-ref-number="1" data-ref-title="Cumhurbaşkanlığı Tarafından Yapılan Atamalar Hakkında Karar (Karar Sayısı: 2023/284)" class="reference-badge">[1]</span><span data-reference="true" data-ref-number="2" data-ref-title="Sanayi ve Teknoloji Bakanı Mehmet Fatih Kacır" class="reference-badge">[2]</span></p>
```
```html
<p><strong>Roketsan</strong> (resmî unvanıyla <strong>ROKETSAN Roket Sanayii ve Ticaret A.Ş.</strong>), roket, füze ve mühimmat sistemleri geliştiren ve üreten Türk savunma sanayii şirketidir. 1988'de Savunma Sanayii İcra Komitesi kararıyla kuruldu; merkezi Ankara'nın Elmadağ ilçesindedir.<span data-reference="true" data-ref-number="1" data-ref-title="Hakkımızda" class="reference-badge">[1]</span><span data-reference="true" data-ref-number="2" data-ref-title="Cumhurbaşkanı Erdoğan, ROKETSAN'ın Yeni Tesislerinin Açılışını Yaptı" class="reference-badge">[2]</span></p>
```
```html
<p><strong>Türk Havacılık ve Uzay Sanayii A.Ş.</strong> (<strong>TUSAŞ</strong>; İngilizce: <em>Turkish Aerospace</em>), uçak, helikopter, insansız hava aracı ve uydu sistemleri tasarlayan ve üreten Türk havacılık ve uzay şirketidir. Merkezi Ankara'nın Kahramankazan ilçesindedir.<span data-reference="true" data-ref-number="1" data-ref-title="Hakkımızda" class="reference-badge">[1]</span></p>
```

## 2. Bölümler (`h1`) ve alt bölümler (`h2`)
- Her ana bölüm: `<p></p><h1>Bölüm adı</h1><hr />` (boş paragraf + h1 + hr). İstisnasız; yalnız son "Dış Bağlantılar" bölümü `<hr /><h1>Dış Bağlantılar</h1>` ile açılır (bkz. §9).
- Alt bölüm: `<h2>Alt bölüm</h2>` — önünde boş paragraf ya da `hr` YOK, ardından doğrudan `<p>`, görsel ya da tablo.
- Bölüm adları cümle düzeninde (yalnız ilk kelime ve özel adlar büyük): "Eğitimi ve erken kariyeri", "Kuruluş ve şirket yapısı".
- Tipik: 3–9 `h1` bölümü (Dış Bağlantılar dahil), 0–14 `h2`.

```html
…class="reference-badge">[6]</span></p><p></p><h1>Eğitimi ve erken kariyeri</h1><hr /><p>Kacır, 1984'te İstanbul'da doğdu. …
```
```html
…class="reference-badge">[8]</span></p><p></p><h1>Uzay programı</h1><hr /><h2>Uzaya bağımsız erişim</h2><p>Savunma Sanayii İcra Komitesi'nin 2012'deki kararıyla …
```
```html
…class="reference-badge">[11]</span></p><h2>İnsanlı uzay uçuşları</h2><p>Türkiye'nin ilk astronotu <a target="_blank" …
```

## 3. Kaynak rozetleri (atıf)
Biçim (nitelik sırası sabit):
`<span data-reference="true" data-ref-number="N" data-ref-title="KAYNAK BAŞLIĞI" class="reference-badge">[N]</span>`
- `N` = `references` dizisindeki sıra (`number`, 1'den başlar); `data-ref-title` = o kaynağın `title`'ı **birebir** (nitelik kaçışıyla).
- Rozet cümle sonu noktalamasından SONRA, boşluksuz gelir; birden çok rozet yan yana. Sonraki cümle bir boşlukla başlar.
- Aynı kaynak madde boyunca aynı numarayla tekrar kullanılır. Numaralar ilk geçiş sırasına göre verilir. Her kaynak en az bir kez atıf almalı.

```html
…yer aldı.<span data-reference="true" data-ref-number="3" data-ref-title="Mehmet Fatih Kacır – Yönetim Kurulu Üyesi Özgeçmişi" class="reference-badge">[3]</span><span data-reference="true" data-ref-number="4" data-ref-title="Özgeçmiş" class="reference-badge">[4]</span> Bakanlığı döneminde …
```
```html
…yörüngeye taşıması amacıyla ŞİMŞEK-1 ve ŞİMŞEK-2 fırlatma araçlarını geliştirmektedir.<span data-reference="true" data-ref-number="3" data-ref-title="Roketsan, Uluslararası Uzay Federasyonu'na Üye Oldu" class="reference-badge">[3]</span><span data-reference="true" data-ref-number="4" data-ref-title="Mikro Uydu Fırlatma Sistemi" class="reference-badge">[4]</span><span data-reference="true" data-ref-number="5" data-ref-title="Türkiye'nin uzaydaki yolunu 'ŞİMŞEK' açacak" class="reference-badge">[5]</span></p>
```
```html
…Ankara'nın Kahramankazan ilçesindedir.<span data-reference="true" data-ref-number="1" data-ref-title="Hakkımızda" class="reference-badge">[1]</span></p>
```

## 4. Ansiklopedi bağlantısı — VAR OLAN madde (mavi)
Yayındaki bir maddeye bağlantı. Maddenin `id`'sini `search` ile bul. Nitelik sırası sabit; `href` = `https://uzaycaginda.org/ansiklopedi/<slug>`, `data-wiki-id` = o maddenin `id`'si (ikisi aynı maddeye ait olmalı). Türkçe ek, kesme işaretiyle bağlantının DIŞINDA. Konu başına ilk geçişte bir kez.

```html
<a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://uzaycaginda.org/ansiklopedi/milli-uzay-programi" data-wiki-id="5bb063ad-d1b5-451c-98b3-3cebc85bdfcd">Milli Uzay Programı</a>'nın
```
```html
<a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://uzaycaginda.org/ansiklopedi/aselsan" data-wiki-id="6efeaf32-a149-4b54-8f50-4284090590b5">ASELSAN</a> (yüzde 15)
```
```html
<a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://uzaycaginda.org/ansiklopedi/tusas" data-wiki-id="725278e1-a1b2-4243-a592-8bd3a7e3f54b">TUSAŞ</a> ve Roketsan,
```

## 5. Ansiklopedi bağlantısı — HENÜZ YAZILMAMIŞ madde (kırmızı)
Henüz yazılmamış ama yazılması gereken bir konuya bağlantı (sitede kırmızı görünür; madde yazılınca kendiliğinden maviye döner). `data-wiki-id` YERİNE `data-preview-description` = hedefi tanımlayan tek cümle (fareyle üzerine gelince görünür). `href`'teki slug, o madde yazılınca alacağı slug olmalı. Kırmızı bağlantıyı az ve yalnız gerçekten madde olmayı hak eden konulara ver.

```html
<a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://uzaycaginda.org/ansiklopedi/tubitak" data-preview-description="Türkiye Bilimsel ve Teknolojik Araştırma Kurumu (TÜBİTAK), Türkiye'de bilimsel ve teknolojik araştırmaları destekleyen ve yürüten kamu kurumudur.">TÜBİTAK</a>
```
```html
<a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://uzaycaginda.org/ansiklopedi/jeff-bezos" data-preview-description="Jeff Bezos, Amazon'un ve uzay şirketi Blue Origin'in kurucusu olan Amerikalı girişimcidir.">Jeff Bezos</a>
```
```html
<a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://uzaycaginda.org/ansiklopedi/new-shepard" data-preview-description="New Shepard, Blue Origin'in geliştirdiği, altı kişilik kapsül taşıyan, tamamen yeniden kullanılabilir ve pilotsuz yörünge altı roket sistemidir.">New Shepard</a>
```

## 6. Zaman damgası (zaman-duyarlı işaret) — `data-ts-*`
Eskiyebilecek bilgiyi saran `span`. Kaynak rozetleri span'ın KAPANIŞINDAN SONRA gelir; span içinde bağlantı olabilir. Nitelik sırası sabit: `data-ts-id`, `data-ts-type`, `data-ts-from`, [`data-ts-to`], `data-ts-expires`.
- `data-ts-id`: her işaret için YENİ UUID v4 (küçük harf). Başka maddede ya da aynı maddede tekrar kullanılamaz (veritabanında tekildir; çakışan işaret sessizce kaybolur). Aşağıdaki örneklerdeki kimlikler gerçek maddelere aittir; kopyalama, her seferinde yenisini üret (ör. kod çalıştırabiliyorsan `python3 -c "import uuid;print(uuid.uuid4())"`).
- Kullanılan türler (sitede kullanılan iki tür):
  - `as_of` ("… itibarıyla"): bugün geçerli olup değişebilecek bilgi (görevdeki kişi, sayılar, durum). `data-ts-from` = bilginin geçerli olduğu tarih (çoğu zaman maddeyi yazdığın/doğruladığın gün); `data-ts-to` = gözden geçirme tarihi (3–12 ay sonrası; her `as_of`'ta yazılır); `data-ts-expires` = `<to>T23:59:59Z`.
  - `scheduled` ("… tarihinde planlanan"): gelecekte planlanan olay. Yalnız `data-ts-from` = planlanan tarih (bilinmiyorsa dönemin son günü, ör. "2027'nin ilk aylarına" → `2027-03-31`); `data-ts-to` YOK; `data-ts-expires` = `<from>T00:00:00Z`.
- Tarihler `YYYY-AA-GG`. `data-ts-expires` sunucuda yeniden hesaplanır.

```html
<span data-ts-id="f584ee94-71e6-49a8-944c-85e440d649c2" data-ts-type="as_of" data-ts-from="2026-10-06" data-ts-to="2027-06-30" data-ts-expires="2027-06-30T23:59:59Z">Haziran 2023'ten bu yana Türkiye Cumhuriyeti Sanayi ve Teknoloji Bakanı olarak görev yapmaktadır.</span><span data-reference="true" data-ref-number="1" …
```
```html
<p><span data-ts-id="aa6456ec-b45a-4d04-8ed5-2865929069f5" data-ts-type="as_of" data-ts-from="2026-10-06" data-ts-to="2027-03-31" data-ts-expires="2027-03-31T23:59:59Z">Şirketin 2025 cirosu, bir önceki yıla göre dolar bazında yüzde 50 artarak 2 milyar doları aştı; aynı yıl yaklaşık 750 milyon dolarlık ihracat yapıldı.</span><span data-reference="true" data-ref-number="8" data-ref-title="Milli füzelerde çıta daha da yukarı çıkacak" class="reference-badge">[8]</span></p>
```
```html
<span data-ts-id="308dc212-d22d-4eba-be81-887cd12caf85" data-ts-type="scheduled" data-ts-from="2027-03-31" data-ts-expires="2027-03-31T00:00:00Z">MK1'in ilk fırlatması, New Glenn'in rampa kazası nedeniyle 2027'nin ilk aylarına kaydı.</span>
```
(ayrıca `iac`: `<span data-ts-id="7917b1cd-6539-4eb6-8bc4-9c1fdcb89534" data-ts-type="scheduled" data-ts-from="2027-09-27" data-ts-expires="2027-09-27T00:00:00Z">78. Uluslararası Uzay Kongresi'nin 27 Eylül-1 Ekim 2027 tarihlerinde Poznań'da …</span>`)

## 7. Tablolar
Biçim: `<div class="tableWrapper"><table><colgroup>` + sütun başına bir `<col></col>` + `</colgroup><tbody>`; ilk satır başlık hücreleri `<th colspan="1" rowspan="1"><p>…</p></th>`, diğerleri `<td colspan="1" rowspan="1"><p>…</p></td>`; `</tbody></table></div>`. `thead` YOK. Hücre içinde kaynak rozeti/bağlantı olabilir. Önünde/arkasında `<p>`, `<h2>` ya da başka blok.
Zaman çizelgesi tablosu: iki sütun "Yıl | Gelişme", kısa cümlecikler, noktasız; genellikle maddenin son bölümünün sonunda (Dış Bağlantılar'dan önce).

```html
<div class="tableWrapper"><table><colgroup><col></col><col></col></colgroup><tbody><tr><th colspan="1" rowspan="1"><p>Yıl</p></th><th colspan="1" rowspan="1"><p>Gelişme</p></th></tr><tr><td colspan="1" rowspan="1"><p>1988</p></td><td colspan="1" rowspan="1"><p>Şirketin kuruluşu</p></td></tr><tr><td colspan="1" rowspan="1"><p>2012</p></td><td colspan="1" rowspan="1"><p>Uzaya bağımsız erişim görevinin Roketsan'a verilmesi</p></td></tr>…<tr><td colspan="1" rowspan="1"><p>2026</p></td><td colspan="1" rowspan="1"><p>HÜRSAT-2 fırlatma anlaşması</p></td></tr></tbody></table></div>
```
```html
<div class="tableWrapper"><table><colgroup><col></col><col></col><col></col><col></col></colgroup><tbody><tr><th colspan="1" rowspan="1"><p>Araç</p></th><th colspan="1" rowspan="1"><p>Faydalı yük</p></th><th colspan="1" rowspan="1"><p>Yörünge</p></th><th colspan="1" rowspan="1"><p>Durum</p></th></tr><tr><td colspan="1" rowspan="1"><p>ŞİMŞEK-1</p></td><td colspan="1" rowspan="1"><p>400 kg</p></td><td colspan="1" rowspan="1"><p>Yaklaşık 500 km</p></td><td colspan="1" rowspan="1"><p>Geliştirme; ilk fırlatma 2027 sonu hedefleniyor</p></td></tr>…</tbody></table></div>
```
```html
<div class="tableWrapper"><table><colgroup><col></col><col></col></colgroup><tbody><tr><th colspan="1" rowspan="1"><p>Özellik</p></th><th colspan="1" rowspan="1"><p>Değer</p></th></tr><tr><td colspan="1" rowspan="1"><p>Fırlatma kütlesi</p></td><td colspan="1" rowspan="1"><p>Yaklaşık 4.250 kg</p></td></tr><tr><td colspan="1" rowspan="1"><p>Güç</p></td><td colspan="1" rowspan="1"><p>8,4 kW</p></td></tr>…</tbody></table></div>
```

## 8. Görseller

Görseli önce `upload_image` ile yükle (bkz. [ansiklopedi.md](ansiklopedi.md)). Yanıt: `{ asset_id, src, w480, orig, srcset, width, height, thumbhash }`. İçeriğe bu değerlerle şu bloğu yaz (nitelik sırası sabit, tek satır):

```html
<div class="image-with-source-container" data-image-size="medium" data-image-position="right"><img class="editor-image-atomic" src="{src}" alt="{kısa Türkçe betimleme}" width="{width}" height="{height}" srcset="{srcset}" sizes="(max-width: 768px) 100vw, 952px" data-thumbhash="{thumbhash}" data-orig="{orig}" data-source-name="{Yazar / Kurum · Lisans}" data-source-description="{Türkçe açıklama (tarih)}" data-source-link="{Commons dosya sayfası ya da kaynak sayfa}" /></div>
```

Yayından gerçek bir örnek (adresler kısaltıldı):

```html
<h2>Tesisler ve büyüklük</h2><div class="image-with-source-container" data-image-size="small" data-image-position="right"><img class="editor-image-atomic" src="https://depolama.uzaycaginda.org/media-public/rte-images/…/img-…_w480.webp" alt="Roketsan'ın güdümlü füzeleri" width="960" height="1280" srcset="…_w480.webp 480w, …_orig.jpg 960w" sizes="(max-width: 768px) 100vw, 952px" data-thumbhash="XOcJDQCZd12IR2gHmW2Yl2n0QEiP" data-orig="…_orig.jpg" data-source-name="Kingbjelica · CC BY-SA 4.0" data-source-description="Roketsan'ın TEKNOFEST 2019 standında sergilenen güdümlü füzeler" data-source-link="https://commons.wikimedia.org/wiki/File:Roketsan_product_types%2C_Teknofest_2019.jpg" /></div><p>Şirketin ana tesisleri …
```

- **Yer:** Blok düzeyindedir, `<p>` içine konmaz. En olağan yer bir alt başlığın (`</h2>`) hemen ardı; sonra `</h1><hr />` ve `</p>` gelir.
- **Boyut ve konum** (`data-image-size` / `data-image-position`): Dikey görsel `small`; yatay görsel `medium`; geniş panorama `large` + `center`. Sitede en sık `medium-right`, sonra `medium-left` ve `small-right` kullanılır.
- **`data-source-name`:** "Yazar / Kurum · Lisans" (ör. "NASA · Kamu malı", "Kingbjelica · CC BY-SA 4.0", "WIPO / Emmanuel Berrod · CC BY 4.0").
- **`data-source-description`:** Türkçe açıklama ve tarih.
- **`data-source-link`:** Commons dosya sayfası; görselin kendi adresi değil.
- **Lisans:** Yalnız özgür lisanslı görsel kullan (kamu malı, CC BY, CC BY-SA). Logo ya da telifli fotoğraf kullanma; uygun görsel yoksa görselsiz yaz.
- **Kapak:** Kapak görseli içerikte ayrıca kullanılmaz. Kapak `featured_image_url` ve `infobox_data.image_url` alanlarına yazılır.

## 9. Dış Bağlantılar (kapanış)
Maddeler böyle biter: `<hr /><h1>Dış Bağlantılar</h1><ul>` + her bağlantı `<li><p><a …>Metin</a></p></li>` + `</ul><p></p>`. Bağlantı nitelikleri §4 ile aynı sıra, `data-*` yok. İngilizce kaynağa " (İngilizce)" eki. 2–4 bağlantı (resmî site önce).

```html
<hr /><h1>Dış Bağlantılar</h1><ul><li><p><a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://www.tccb.gov.tr/kabine/sanayi-ve-teknoloji-bakani">Mehmet Fatih Kacır – T.C. Cumhurbaşkanlığı Kabine Sayfası</a></p></li><li><p><a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://www.sanayi.gov.tr">T.C. Sanayi ve Teknoloji Bakanlığı</a></p></li></ul><p></p>
```
```html
<hr /><h1>Dış Bağlantılar</h1><ul><li><p><a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://plan.space">Plan-S Resmî Web Sitesi</a></p></li><li><p><a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://space.skyrocket.de/doc_sdat/connecta-iot.htm">Connecta IoT — Gunter's Space Page (İngilizce)</a></p></li></ul><p></p>
```
```html
<hr /><h1>Dış Bağlantılar</h1><ul><li><p><a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://www.turksat.com.tr/en/satellite-fleet/turksat-6a">Türksat — TÜRKSAT 6A (İngilizce)</a></p></li><li><p><a target="_blank" rel="noopener noreferrer nofollow" class="text-primary-400 hover:text-primary-300 underline cursor-pointer" href="https://uzay.tubitak.gov.tr/turksat-6a/">TÜBİTAK UZAY — TÜRKSAT 6A</a></p></li></ul><p></p>
```

## 10. Tipik ölçüler (yayındaki maddeler)
| ölçü | aralık | ortanca civarı |
|---|---|---|
| `content_html` | 10.473 – 86.542 karakter | ~21.000 |
| kaynak sayısı | 11 – 72 (bir istisna: 0/1) | ~22 |
| `h1` (Dış Bağlantılar dahil) | 3 – 13 | 6–7 |
| `h2` | 0 – 35 | 4–6 |
| içerik görseli | 0 – 16 | 2 |
| tablo | 0 – 5 | 1 |
| `meta_description` | 195 – 300 karakter | ~250 (2 cümle) |

## 11. Kaynak (`references`) nesneleri
Alanlar ve örnek: [ansiklopedi.md](ansiklopedi.md) "Kaynak nesneleri". `data-ref-title` ile kaynağın `title`'ı harfi harfine aynı olmalı (düz kesme işaretiyle; `&#x27;` değil). Kaynak rozetini `{…}` ya da başka bir işaretle sarma; rozet tek başına durur.
