# Ansiklopedi HTML biçimi

Bu kılavuz, sitede yayında olan maddelerin `content_html`'inden çıkarıldı; örnek parçalar gerçek maddelerden birebir alındı (uzun yerler `…` ile kısaltıldı). Yeni madde ve düzenlemeler bu biçimden şaşmamalı. Site HTML'i temizler, ama biçimi senin yerine düzeltmez. Biçimi bozuk bir madde sitede kırık görünür: rozetler çalışmaz, bölümler ayrılmaz.

Genel:
- HTML tek satırdır: etiketler arasında satır sonu ya da girinti yok.
- Kullanılan etiketler: `p strong em h1 h2 hr a span ul li div table caption colgroup col tbody tr th td img`; gerektiğinde `sub sup` (§12), veri grafiği için `div[data-type="chart"]` (§13) ve uzun alıntı için `figure blockquote figcaption` (§14). `h3`, `br` ve satır içi `style` kullanılmaz. Editördeki bilgi kutucuğu (`div[data-callout]`) ve katlanır bölüm (`details`) ansiklopedi maddesinde kullanılmaz: katlanan içerik okurdan ve aramadan saklanır.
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
- Türler (yayındaki maddelerde şimdiye dek yalnız ilk ikisi var):
  - `as_of` ("… itibarıyla"): bugün geçerli olup değişebilecek bilgi (görevdeki kişi, sayılar, durum). `data-ts-from` = bilginin geçerli olduğu tarih (çoğu zaman maddeyi yazdığın/doğruladığın gün); `data-ts-to` = gözden geçirme tarihi (3–12 ay sonrası; her `as_of`'ta yazılır); `data-ts-expires` = `<to>T23:59:59Z`.
  - `scheduled` ("… tarihinde planlanan"): gelecekte planlanan olay. Yalnız `data-ts-from` = planlanan tarih (bilinmiyorsa dönemin son günü, ör. "2027'nin ilk aylarına" → `2027-03-31`); `data-ts-to` YOK; `data-ts-expires` = `<from>T00:00:00Z`.
  - `valid_until` ("… tarihine kadar geçerli"): bilgi bilinen bir tarihe kadar geçerli (süreli anlaşma, geçici kapanış, bitiş tarihi açıklanmış görev). Yalnız `data-ts-to` = bitiş tarihi; `data-ts-from` YOK; `data-ts-expires` = `<to>T23:59:59Z`.
  - `valid_range` ("… arasında geçerli"): bilgi iki tarih arasında geçerli (bir istasyondaki ekibin görev dönemi, bir gözlem kampanyası). `data-ts-from` = başlangıç, `data-ts-to` = bitiş; `data-ts-expires` = `<to>T23:59:59Z`.
- Süresi dolan `valid_until`, `valid_range` ve `scheduled` işaretinin metni sitede üstü çizili görünür; `as_of` üstü çizilmez, yalnız gözden geçirilmesi istenir. Bugün doğru olup ileride değişebilecek bilgi `as_of`'tur; bitiş tarihi kesin bilinmiyorsa `valid_until` kullanma.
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
Biçim örnekleri (yayında henüz yok; kimlikleri her seferinde yeniden üret):
```html
<span data-ts-id="{yeni UUID}" data-ts-type="valid_until" data-ts-to="2027-06-30" data-ts-expires="2027-06-30T23:59:59Z">…</span>
<span data-ts-id="{yeni UUID}" data-ts-type="valid_range" data-ts-from="2026-09-01" data-ts-to="2027-03-31" data-ts-expires="2027-03-31T23:59:59Z">…</span>
```
(ayrıca `iac`: `<span data-ts-id="7917b1cd-6539-4eb6-8bc4-9c1fdcb89534" data-ts-type="scheduled" data-ts-from="2027-09-27" data-ts-expires="2027-09-27T00:00:00Z">78. Uluslararası Uzay Kongresi'nin 27 Eylül-1 Ekim 2027 tarihlerinde Poznań'da …</span>`)

## 7. Tablolar
Biçim: `<div class="tableWrapper"><table>` (okurun sıralayabileceği tabloda `<table data-sortable="true">`), isteğe bağlı `<caption>Başlık</caption>` (tablonun ilk çocuğu), `<colgroup>` + sütun başına bir `<col></col>` + `</colgroup><tbody>`; ilk satır başlık hücreleri `<th colspan="1" rowspan="1"><p>…</p></th>`, diğerleri `<td colspan="1" rowspan="1"><p>…</p></td>`; `</tbody></table></div>`. `thead` YOK. Hücre içinde kaynak rozeti/bağlantı olabilir. Önünde/arkasında `<p>`, `<h2>` ya da başka blok.
Zaman çizelgesi tablosu: iki sütun "Yıl | Gelişme", kısa cümlecikler, noktasız; genellikle maddenin son bölümünün sonunda (Dış Bağlantılar'dan önce).

**Ne zaman tablo:** Vikipedi'deki gibi tablo, satırı ve sütunu anlamlı veri içindir. Öğe başına iki ya da daha çok bilgi (tarih, araç, sonuç), karşılaştırma, teknik özellik, bütçe ve pay, görev ya da fırlatma kaydı, zaman çizelgesi tabloyla verilir. Tek bilgili öğeler listedir (§15); açıklama ve neden-sonuç düzyazıdır. Tabloyu düzen için kullanma: görselleri yan yana dizmek ya da bağlantı ızgarası kurmak için tablo yapılmaz. Yayındaki maddelerin 116'sında toplam 198 tablo var, ortalaması 10 satır.

**Sık türler:**
- Teknik özellikler: "Özellik | Değer".
- Kayıt ve karşılaştırma: her satır bir öğe (görev, araç, ülke, tesis), sütunlar onun bilgileri; gerekirse sonda kısa bir "Not" sütunu.
- Sayısal: bütçe, pay, katkı, fırlatma sayısı.
- Zaman çizelgesi: "Yıl | Gelişme" (yukarıda).

**Kurallar:**
- Tablonun ne gösterdiğini önündeki cümle ya da alt başlık söyler. Bölümde birden çok tablo varsa ya da tablo tek başına okunacak bir veri tablosuysa ona kısa bir başlık ver: `<caption>ESA 2026 bütçesinin alanlara dağılımı</caption>`, `<table>`'ın hemen içinde, `<colgroup>`'tan önce. Başlık düz metindir (rozet, bağlantı, kalın yok), ilk harfi büyük, sonunda nokta yok, en çok 200 karakter; bölüm başlığını ya da önündeki cümleyi tekrarlamaz. Kısaltma ya da işaret kullanıyorsan önündeki cümlede açıkla.
- Başlık hücreleri kısadır, ilk harfi büyüktür, sonunda nokta olmaz. Birim başlıkta durur, hücrede tekrarlanmaz: "Katkı (milyon avro)", "Kütle (kg)".
- Sayılar Türkçe biçimde ve sütun boyunca aynı hassasiyetle yazılır: `2.438,5`, `%29,5`. Tarihler metindeki gibidir: "2 Mart 2019".
- Boş hücre bırakma: bilgi yoksa ya da o satıra uymuyorsa `—` yaz.
- Kaynak rozeti, desteklediği hücrede `</p>`'den önce gelir. Satırın tamamı tek kaynaktansa rozet satırın son hücresinde, tablonun tamamı tek kaynaktansa önündeki cümlede olabilir.
- Satırlar anlamlı bir sırayla yazılır (tarih, büyüklük, alfabe): okurun ilk gördüğü sıra budur.
- **Sıralanabilir tablo** (`<table data-sortable="true">`): okur bir sütun başlığına tıklar, satırlar o sütuna göre artan, ikinci tıkta azalan dizilir. Kayıt, karşılaştırma ve sayısal tablolarda kullan (görevler, araçlar, ülkeler, bütçe kalemleri). Kullanma: "Özellik | Değer" tablosu, sırası anlam taşıyan zaman çizelgesi, sonunda "Toplam" satırı olan tablo (sıralayınca toplam satırı araya karışır). Birleştirilmiş hücreli tablo sıralanmaz.
- Sıralanabilir tabloda sütun tutarlı olsun: sayı sütununda her hücre sayıyla başlar (önünde "Yaklaşık", `~`, `%` olabilir, birim arkada: `Yaklaşık 4.500 kg`, `%29,5`, `5,97 × 10²⁴ kg`, `4,6 milyar yıl`); tarih sütununda tarihler "2 Mart 2019", "Mart 2019" ya da yalnız yıl. Böyle yazılan sütun sayı ya da tarih sırasıyla, öbürleri Türkçe alfabeyle sıralanır; `—` hücreler hep en altta kalır. Hücredeki kaynak rozeti sıralamayı bozmaz.
- Her satırı bir ad tanımlıyorsa (özellik adı, ülke) ilk sütun da başlık hücresi olabilir (editörde "Başlık sütunu"): `<tr><th colspan="1" rowspan="1"><p>Fırlatma kütlesi</p></th><td colspan="1" rowspan="1"><p>…</p></td></tr>`. Zorunlu değil; yayındaki tablolar yalnız ilk satırı başlık yapıyor.
- Hücre birleştirmeden (`colspan`/`rowspan` 1'den büyük) kaçın: okumayı ve ekran okuyucuyu zorlaştırır. Yayındaki hiçbir tabloda yok.
- Tablo içinde tablo, boş ayraç satırı, renk ya da tablonun ortasında ikinci başlık satırı kullanma. Farklı başlık gerekiyorsa iki tablo yap.
- 30 satırı aşan tabloyu döneme ya da türe göre bölmeyi düşün; her parça kendi alt başlığıyla gelir. 6–7'den çok sütun dar ekranda yana kayar.

Başlıklı, sıralanabilir tablo:
```html
<div class="tableWrapper"><table data-sortable="true"><caption>ESA 2026 bütçesinin alanlara dağılımı</caption><colgroup><col></col><col></col><col></col></colgroup><tbody><tr><th colspan="1" rowspan="1"><p>Alan</p></th><th colspan="1" rowspan="1"><p>2026 bütçesi (milyon avro)</p></th><th colspan="1" rowspan="1"><p>Pay</p></th></tr><tr><td colspan="1" rowspan="1"><p>Dünya gözlemi</p></td><td colspan="1" rowspan="1"><p>2.438,5</p></td><td colspan="1" rowspan="1"><p>%29,5</p></td></tr><tr><td colspan="1" rowspan="1"><p>Navigasyon</p></td><td colspan="1" rowspan="1"><p>1.207,2</p></td><td colspan="1" rowspan="1"><p>%14,6</p></td></tr>…</tbody></table></div>
```
Zaman çizelgesi (sıralanmaz, başlıksız):
```html
<div class="tableWrapper"><table><colgroup><col></col><col></col></colgroup><tbody><tr><th colspan="1" rowspan="1"><p>Yıl</p></th><th colspan="1" rowspan="1"><p>Gelişme</p></th></tr><tr><td colspan="1" rowspan="1"><p>1988</p></td><td colspan="1" rowspan="1"><p>Şirketin kuruluşu</p></td></tr><tr><td colspan="1" rowspan="1"><p>2012</p></td><td colspan="1" rowspan="1"><p>Uzaya bağımsız erişim görevinin Roketsan'a verilmesi</p></td></tr>…<tr><td colspan="1" rowspan="1"><p>2026</p></td><td colspan="1" rowspan="1"><p>HÜRSAT-2 fırlatma anlaşması</p></td></tr></tbody></table></div>
```
Yayından örnekler (başlık ve sıralama gelmeden önce yazıldılar): hücrede kaynak rozeti ve boş hücre yerine `—` (`crew-dragon`); birim başlıkta, Türkçe sayı biçimi (`esa`):
```html
<div class="tableWrapper"><table><colgroup><col></col><col></col><col></col><col></col></colgroup><tbody><tr><th colspan="1" rowspan="1"><p>Görev</p></th><th colspan="1" rowspan="1"><p>Kapsül</p></th><th colspan="1" rowspan="1"><p>Fırlatma</p></th><th colspan="1" rowspan="1"><p>Not</p></th></tr><tr><td colspan="1" rowspan="1"><p>Demo-1</p></td><td colspan="1" rowspan="1"><p>—</p></td><td colspan="1" rowspan="1"><p>2 Mart 2019</p></td><td colspan="1" rowspan="1"><p>İnsansız; istasyona otonom kenetlenme<span data-reference="true" data-ref-number="10" data-ref-title="SpaceX Crew Dragon Splashdown Marks Success of First NASA Commercial Crew Flight Test" class="reference-badge">[10]</span></p></td></tr>…</tbody></table></div>
```
```html
<div class="tableWrapper"><table><colgroup><col></col><col></col><col></col></colgroup><tbody><tr><th colspan="1" rowspan="1"><p>Alan</p></th><th colspan="1" rowspan="1"><p>2026 bütçesi (milyon avro)</p></th><th colspan="1" rowspan="1"><p>Pay</p></th></tr><tr><td colspan="1" rowspan="1"><p>Dünya gözlemi</p></td><td colspan="1" rowspan="1"><p>2.438,5</p></td><td colspan="1" rowspan="1"><p>%29,5</p></td></tr><tr><td colspan="1" rowspan="1"><p>Navigasyon</p></td><td colspan="1" rowspan="1"><p>1.207,2</p></td><td colspan="1" rowspan="1"><p>%14,6</p></td></tr>…</tbody></table></div>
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
- **Grafik ve diyagram:** §13.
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

## 12. Formüller (matematik, fizik) ve kimya
Bu bölümdeki örnekler editörün ürettiği biçimdir; yayındaki maddelerde henüz formül yok.

**Ne zaman:** Konunun kendisi bir yasa, denklem ya da tepkimeyse (roket denklemi, Kepler yasaları, kaçış hızı, yakıt tepkimesi) formül yaz. Formülü süs olsun diye koyma: bir kurum ya da kişi maddesinin formüle ihtiyacı yoktur. Formülü kaynaktan al; onu veren cümleye kaynak rozetini koy. Formülü görsel olarak ekleme.

**Biçim:** Formül boş bir öğedir. LaTeX kaynağı `data-latex` niteliğinde durur, site sunucuda çizer.
- Satır içi, cümlenin akışında (`<p>` içinde): `<span data-type="inline-math" data-latex="…"></span>`
- Ayrı satırda, ortalanmış (blok düzeyinde, `<p>` içine konmaz): `<div data-type="block-math" data-latex="…"></div>`
- `data-latex` içinde `&` → `&amp;` (hizalamadaki `&` dahil), `<` → `&lt;`, `>` → `&gt;`, `"` → `&quot;`. Ters bölü tektir (`\frac`); JSON'a yazarken JSON kaçışı ayrıca gelir.

```html
<p>Bir roketin yakıtını yakarak kazanabileceği hız değişimi Tsiolkovski roket denklemiyle verilir:<span data-reference="true" data-ref-number="3" data-ref-title="…" class="reference-badge">[3]</span></p><div data-type="block-math" data-latex="\Delta v = v_e \ln \frac{m_0}{m_f}"></div><p>Burada <span data-type="inline-math" data-latex="v_e"></span> etkin egzoz hızı, <span data-type="inline-math" data-latex="m_0"></span> yakıtlı ilk kütle, <span data-type="inline-math" data-latex="m_f"></span> yakıt bittikten sonraki kütledir.</p>
```
```html
<div data-type="block-math" data-latex="\begin{aligned} v_\mathrm{y} &amp;= \sqrt{\frac{GM}{r}} \\ v_\mathrm{k} &amp;= \sqrt{\frac{2GM}{r}} \end{aligned}"></div>
```

**LaTeX kuralları:**
- Site, Vikipedi'deki gibi LaTeX'in matematik alt kümesini çizer (KaTeX; amsmath ortamları dahil): `\frac`, `\sqrt`, `\sum`, `\int`, `\vec`, `\hat`, `\dot`, `\mathrm`, `\text`, `aligned`, `align`, `gather`, `cases`, `pmatrix`, `\tag`. Belge komutları (`\documentclass`, `\usepackage`), `\label`, `\ref`, `\eqref` ve `$` sarmalayıcıları yazma.
- `align`, `equation` ve `gather` yalnız ayrı satırda (`block-math`) çalışır. Birden çok satırı hizalarken `aligned` kullan, satırları `\\` ile ayır.
- Değişkenler eğik kalır; birimler, çok harfli adlar ve diferansiyel `d` dik yazılır: `\mathrm{km/s}`, `\mathrm{d}t`, `v_\mathrm{k}`. Sayı ile birim arasına ince boşluk: `7{,}8\,\mathrm{km/s}`.
- Kısayollar: `\SI{7{,}8}{km/s}`, `\si{m/s^2}`, `\dv{x}{t}`, `\pdv{f}{x}`, `\abs{x}`, `\norm{\vec v}`, `\vb{F}`. Bunlar siunitx ve physics paketlerinin küçük bir alt kümesidir; birimler düz yazılır (`\SI{3}{km}` çalışır, `\SI{3}{\kilo\metre}` çalışmaz).
- Türkçe ondalık virgül süslü parantez içinde: `3{,}14` (düz `3,14` virgülden sonra boşluk bırakır). Binlik ayırıcı metindeki gibi nokta: `299.792.458`.
- Formül içinde Türkçe sözcük gerekiyorsa `\text{…}`.
- Formülden sonra her sembolü metinde açıkla (ilk örnekteki gibi). Formülün içine noktalama koyma; formülü tanıtan cümle iki noktayla biter.
- Hatalı LaTeX sayfayı bozmaz ama formül sitede kırmızı kaynak metin olarak görünür. Yazmadan önce süslü parantezlerin dengeli, komutların doğru olduğunu kontrol et.
- Basit birim üssü ve kimyasal formül düz metinde kalabilir: `km<sup>2</sup>` ya da `km²`, `CO<sub>2</sub>` ya da `CO₂`. Denklem ve tepkime formül öğesiyle yazılır.

**Kimya:** Tepkime ve kimyasal formüller aynı öğelerde mhchem `\ce{…}` ile yazılır; sayılar kendiliğinden alt simge olur.
- Ok `->`, denge `<=>`, ok üstünde koşul `->[\text{ısı}]`; yük `SO4^2-`, `Fe^3+`; izotop `^{14}_{6}C`; hâl `(k)`, `(s)`, `(g)`, `(suda)`; hidrat `CuSO4 * 5H2O`; birimli nicelik `\pu{3 km/s}`.
- Nitelik içinde `>` → `&gt;`:

```html
<p>Raptor motoru sıvı metanı sıvı oksijenle yakar:</p><div data-type="block-math" data-latex="\ce{CH4 + 2O2 -&gt; CO2 + 2H2O}"></div>
```
- Matematikle karışık ifadede (denge sabiti gibi) `\ce{}` formülün içinde kullanılır: `K = \frac{[\ce{H+}][\ce{A-}]}{[\ce{HA}]}`.

## 13. Grafik ve diyagram
Konuyu bir veri görseli en iyi anlatıyorsa (bir yıldızın tayfı, ışık eğrisi, yıllara göre fırlatma sayısı, gezegenlerin uzaklık–dönem ilişkisi) maddeye grafik koy. İki yol var:
- **Veri grafiği (`data-type="chart"`):** sayısal veri bir kaynakta tablo hâlinde duruyorsa. Görsel üretmezsin; veriyi HTML'e yazarsın, site grafiği kendisi çizer ve altına veri tablosu koyar.
- **Görsel:** yörünge şeması, roket boy karşılaştırması, Hertzsprung–Russell diyagramı gibi çizim isteyen ya da çok veri taşıyan grafikler için Commons'tan görsel (aşağıda).

**Veri grafiği.** Blok düzeyinde boş bir öğedir (`<p>` içine konmaz). Grafik verisi JSON olarak `data-chart` niteliğinde durur:
```html
<div data-type="chart" data-chart="{…JSON…}"></div>
```
JSON alanları:
- `type`: `"line"` (çizgi; noktalar x'e göre sıralanır), `"scatter"` (serpme, nokta) ya da `"bar"` (çubuk).
- `title`: başlık, en çok 160 karakter. `caption`: grafiğin altındaki kısa not, en çok 500 karakter; yoksa `""`.
- `x`, `y`: `{"label": "Dalga boyu", "unit": "nm", "scale": "linear"}`. `unit` yoksa `""`. `scale` `"linear"` ya da `"log"`; log yalnız çizgi ve serpmede, log eksende her değer sıfırdan büyük olmalı. Çubukta ölçek hep doğrusaldır.
- `series`: `[{"name": "…", "points": [[x, y], …]}]`. x ve y JSON sayısıdır, tırnaksız (`"5"` kabul edilmez). Ondalık nokta: `0.241`. Çubukta x, kategori adı olabilir (`["Falcon 9", 12]`). Tek seride `name` boş kalabilir; birden çok seride her seriye ad ver, lejantta görünür.
- `source`: `{"name": "…", "url": "https://…"}`. Bağlantı yalnız `https://`. Verinin alındığı kaynak buraya yazılır ve grafiğin altında görünür.

Sınırlar: çizgi ve çubukta en çok 6 seri, serpmede 3; seri başına en çok 500, toplam en çok 1000 nokta; çubukta en çok 40 kategori; `data-chart` değeri en çok 64.000 karakter. Sınırı aşan ya da bozuk veri sitede "Grafik gösterilemiyor" notu olarak görünür.

Nitelik kuralı geçerlidir: JSON'daki her `"` → `&quot;`; metinde `&`, `<`, `>` varsa `&amp;`, `&lt;`, `&gt;`. Kesme işareti düz `'` kalır. Tek satır, nitelik sırası `data-type` sonra `data-chart`. Örnek (iki eksen logaritmik serpme):

```html
<div data-type="chart" data-chart="{&quot;type&quot;:&quot;scatter&quot;,&quot;title&quot;:&quot;Gezegenlerin yörünge dönemi ve Güneş'e uzaklığı&quot;,&quot;caption&quot;:&quot;İki eksen de logaritmik; noktaların düz bir çizgiye dizilmesi Kepler'in üçüncü yasasını gösterir.&quot;,&quot;x&quot;:{&quot;label&quot;:&quot;Yarı büyük eksen&quot;,&quot;unit&quot;:&quot;AB&quot;,&quot;scale&quot;:&quot;log&quot;},&quot;y&quot;:{&quot;label&quot;:&quot;Yörünge dönemi&quot;,&quot;unit&quot;:&quot;yıl&quot;,&quot;scale&quot;:&quot;log&quot;},&quot;series&quot;:[{&quot;name&quot;:&quot;Gezegenler&quot;,&quot;points&quot;:[[0.387,0.241],[0.723,0.615],[1,1],[1.524,1.881],[5.203,11.862],[9.537,29.457]]}],&quot;source&quot;:{&quot;name&quot;:&quot;NASA Planetary Fact Sheet&quot;,&quot;url&quot;:&quot;https://nssdc.gsfc.nasa.gov/planetary/factsheet/&quot;}}"></div>
```

Kurallar:
- Veriyi uydurma, tahminle tamamlama, eğriden göz kararı okuma. Her değer `source`'taki kaynakta yazılı olmalı; kaynak verinin birimini ve tarihini doğrula.
- Kaynaktaki kadar hassasiyet: kaynak 3 basamak veriyorsa 3 basamak yaz. Çok noktalı veride (tayf) gerekirse kaynağın kendi örneklemesini kullan; seyreltme yapacaksan `caption`'da söyle.
- Eksen adı Türkçe ve birimli olsun. Birim, eksen adında değil `unit`'te durur.
- Grafiğin gösterdiği ana sonuç metinde de kaynaklı olarak yazılır; metin grafiğe dayanmaz.
- Bozuk grafik kaydı engellemez: madde kaydedilir, yanıtın `warnings` alanında "N. grafik sayfada gösterilemeyecek: …" döner ve sitede grafiğin yerinde bir not görünür. Böyle bir uyarı gelirse grafiği hemen düzeltip yeniden yaz. Yazmadan önce JSON'un geçerli olduğunu, sayıların tırnaksız olduğunu ve sınırları aşmadığını kontrol et.

**Görsel grafik.** Vikipedi'de olduğu gibi:
- Wikimedia Commons'ta özgür lisanslı grafiği bul; çoğu SVG'dir. SVG yüklenemez: PNG küçük resmini en az 1280 px genişlikte kullan (`…/thumb/…/x.svg/1600px-x.svg.png`), yoksa eksen yazıları okunmaz.
- §8'deki görsel bloğuyla ekle. Okunabilsin diye `data-image-size="large"` + `data-image-position="center"` ya da `medium` kullan; `small` kullanma.
- `alt`: grafiğin ne gösterdiği, kısaca (ör. "Güneş ışınımının dalga boyuna göre şiddeti"). `data-source-description`: eksenler ve birimleri, verinin kaynağı ve tarihi. `data-source-name`: hazırlayan · lisans.
- Dergi makalelerindeki şekiller çoğu zaman özgür lisanslı değildir; lisansı dosya sayfasında doğrula. Verisi doğrulanamayan grafik kullanma.
- Uygun özgür grafik yoksa ve veri kaynakta tablo hâlinde duruyorsa veri grafiği kullan; o da yoksa veriyi tabloyla ver (§7) ya da grafiksiz yaz.

## 14. Alıntı
Seyrek kullan: bir kişinin bilinen sözü ya da bir belgenin kilit cümlesi. Kısa alıntı tırnak içinde cümlede kalır. Uzun alıntı blok düzeyinde, kaynak rozeti alıntı metninin sonunda:

```html
<figure class="attributed-quote"><blockquote><p>Alıntı metni.<span data-reference="true" data-ref-number="5" data-ref-title="…" class="reference-badge">[5]</span></p></blockquote><figcaption>Kişi, bağlam (yıl)</figcaption></figure>
```

## 15. Listeler
Vikipedi'deki gibi madde esas olarak düzyazıdır; liste yalnız bilgi gerçekten liste yapısındaysa kullanılır. Yayındaki maddelerin 19'unda madde imli (`ul`), 3'ünde numaralı (`ol`) liste var; iç içe liste yok.

**Ne zaman liste:**
- Aynı türden, kısa ve paralel öğeler: bir aracın ana bileşenleri, bir kurumun birimleri ya da hizmetleri, bir anlaşmanın ilkeleri.
- Önceki paragrafın ayrıntısı olan öğeler: paragraf konuyu anlatır, liste ayrıntıyı sıralar.
- Sıranın anlamı varsa numaralı liste (`ol`): adımlar, aşamalar, resmî belgedeki sırasıyla hedefler. Sıra önemli değilse madde imli liste (`ul`).

**Ne zaman liste değil:**
- Neden-sonuç, karşılaştırma ya da açıklama isteyen bilgi düzyazıdır. Bir paragrafı maddelere bölme.
- Öğe başına ikiden fazla bilgi varsa (yıl, araç, yörünge, durum) tablo kullan (§7). Uzun kronoloji zaman çizelgesi tablosudur.
- "Diğer", "Çeşitli", "Popüler kültürde" gibi derleme listesi yazma. Bir öğe ancak düzyazıda yer alacak kadar önemliyse listeye girer.
- Tek öğeli liste yazma.

**Biçim:**
- `<ul><li><p>…</p></li>…</ul>` ya da `<ol><li><p>…</p></li>…</ol>`. Her öğe kendi `<p>`'sindedir. Liste blok düzeyindedir, `<p>` içine konmaz.
- Listeden önce onu tanıtan bir cümle gelir; çoğu zaman iki noktayla biter ("…başlıca ekipmanlar şunlardır:").
- Öğeler aynı biçimdedir: ya hepsi cümle parçasıdır (küçük harfle başlar, sonunda nokta yok) ya hepsi tam cümledir (büyük harf, nokta). Özel adlar her zaman büyük harfle yazılır.
- Terim ve açıklama: `<strong>Terim</strong>: açıklama`. Vikipedi'deki tanım listesinin karşılığı budur.
- Kaynak rozeti, desteklediği öğenin sonuna (`</p>`'den önce) gelir. Bütün liste tek kaynaktansa rozet tanıtan cümlenin sonunda olabilir.
- En çok bir düzey iç içe liste: alt liste, üst öğenin `<p>`'sinden sonra aynı `<li>` içinde durur: `<li><p>…</p><ul><li><p>…</p></li></ul></li>`. Liste türlerini gereksiz yere karıştırma.

Yayından örnekler (kısaltıldı):

```html
<p>…başlıca ekipmanlar şunlardır:<span data-reference="true" data-ref-number="1" data-ref-title="Türkiye'nin İlk Ay Uzay Aracı'nın Entegrasyon Faaliyetleri Tamamlandı" class="reference-badge">[1]</span></p><ul><li><p>uzay aracı yönetim ekipmanı ve faydalı yük arayüz ekipmanı</p></li><li><p>kimyasal itki arayüz ekipmanı ve sıcaklık izleme arayüz ekipmanı</p></li><li><p>güç düzenleme ve dağıtım ünitesi</p></li>…</ul>
```
```html
<ul><li><p><strong>Veri Paylaşım Hizmet Platformu</strong>: üye ülkeler arasında uydu verilerinin paylaşılması</p></li><li><p><strong>Asya-Pasifik Uzay Bilimi Gözlemevi</strong>: üye ülkelerde kurulan teleskoplarla uydu, uzay enkazı ve Dünya'ya yakın cisimlerin izlenmesi</p></li>…</ul>
```
```html
<ol><li><p><strong>Barışçıl amaçlar</strong>: iş birliği kapsamındaki faaliyetler yalnızca barışçıl amaçlarla yürütülür.</p></li><li><p><strong>Şeffaflık</strong>: imzacılar uzay politikaları ve planladıkları faaliyetler hakkında bilgi paylaşır.</p></li>…</ol>
```
