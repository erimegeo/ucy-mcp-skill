# Bilgi kutusu (infobox_data) alanları

Sitenin bilgi kutusu şeması ve yayındaki maddelerin gerçek verisinden çıkarıldı (Aralık 2026).

## Kurallar
- `infobox_data` düz bir nesnedir; **bütün değerler string** (sayı ve tarih alanı da metin: `"4 Haziran 2023"`, `"76 (Eylül 2026)"`).
- İki tür anahtar var:
  1. **Hazır (preset) anahtarlar**: maddenin `article_type`'ına ait aşağıdaki İngilizce anahtarlar. Etiketi site basar (ör. `role` → "Rolü / Unvanı"). Sırası şemadaki sıradır; `_field_order`'a YAZILMAZ.
  2. **Serbest anahtarlar**: Türkçe, büyük harfle başlayan okunur başlıklar (ör. `"Doğum"`, `"Resmî Unvan"`, `"İngilizce Adı"`). Etiket = anahtarın kendisi. Her serbest anahtar `_field_order` dizisinde **mutlaka** yer alır; sıralama bu diziye göredir. `_field_order`'da olup nesnede bulunmayan anahtar yazmayın.
- Görüntülenme sırası: önce preset alanlar (şema sırası), sonra `_field_order` sırasıyla serbest alanlar.
- `image_url`: bilgi kutusunun görseli. Kapak görselini `upload_image` (`purpose: "cover"`) ile yükleyip dönen `src`'yi hem `featured_image_url`'e hem `infobox_data.image_url`'e yazın (yayındaki her maddede ikisi aynıdır). Kapak yoksa yazmayın.
- Başka türün preset anahtarını kullanmayın (ör. `space_agency` maddesinde `launch_date`): o tür için serbest anahtar sayılır ve `_field_order`'da olmalıdır.
- Boş değer yazmayın (site boşları gizler).
- Tipik: 5–8 preset + 3–6 serbest alan. Kısa değerler (bir satır); listeler virgül/noktalı virgülle.

## Gerçek örnekler (yayından birebir, image_url hariç)

`space_history` (alper-gezeravci):
```json
{"role":"Askerî pilot, astronot","Doğum":"2 Aralık 1979, Silifke, Mersin","Rütbe":"Tuğgeneral (2026)","Eğitim":"Hava Harp Okulu (2001); Air Force Institute of Technology (yüksek lisans, 2008)","nationality":"Türk","_field_order":["Doğum","Eğitim","Rütbe","Uzayda geçirdiği süre","Görevdeki rolü"],"achievements":"Uzaya giden ilk Türk astronot","organization":"Türk Hava Kuvvetleri; Türkiye Uzay Ajansı (Yönetim Kurulu üyesi)","Görevdeki rolü":"Görev uzmanı","missions_participated":"Axiom Mission 3 (2024)","Uzayda geçirdiği süre":"21 gün 15 saat 41 dakika"}
```
`spacecraft_mission` (turksat-6a):
```json
{"Kütle":"Yaklaşık 4.250 kg","agency":"Ulaştırma ve Altyapı Bakanlığı, Türksat","status":"Görevde","payload":"16 Ku bant ve 2 X bant aktarıcı (yedekler hariç)","vehicle":"Falcon 9","Platform":"TstarG-100","duration":"15 yıl (tasarım ömrü)","operator":"Türksat A.Ş.","Fırlatma":"9 Temmuz 2024, 02.30 TSİ","orbit_type":"Yer eşzamanlı yörünge, 42° Doğu","launch_site":"Cape Canaveral, SLC-40","Üreticiler":"TÜBİTAK UZAY (proje yöneticisi), TUSAŞ, ASELSAN, CTech","_field_order":["Üreticiler","Fırlatma","Hizmete giriş","Kütle","Platform","Yerlilik oranı"],"mission_type":"Haberleşme uydusu","Hizmete giriş":"21 Nisan 2025","Yerlilik oranı":"%80'in üzerinde"}
```
`event` (iac — preset yok, hepsi serbest):
```json
{"Sıklık":"Yıllık","Tam Adı":"Uluslararası Uzay Kongresi","Kısaltma":"IAC","77. Kongre":"5-9 Ekim 2026, Antalya","78. Kongre":"27 Eylül-1 Ekim 2027, Poznań","Düzenleyen":"Uluslararası Uzay Federasyonu (IAF)","İlk Kongre":"30 Eylül-2 Ekim 1950, Paris","_field_order":["Tam Adı","İngilizce Adı","Kısaltma","Düzenleyen","Destekleyen Kuruluşlar","Sıklık","İlk Kongre","77. Kongre","78. Kongre","Rekor Katılım","Resmi Web Sitesi"],"Rekor Katılım":"11.200+ delege, Milano (2024)","İngilizce Adı":"International Astronautical Congress","Resmi Web Sitesi":"iafastro.org/events/iac","Destekleyen Kuruluşlar":"IAA, IISL, SGAC"}
```

> Yayındaki maddelerde `_field_order` ile serbest anahtarlar birebir aynı kümedir.

# Türlere göre preset anahtarlar

## `celestial_body` — Gök Cismi

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `type` | Tür | text | ör: Kayaç gezegen, Gaz devi |
| `mass` | Kütle | text |  |
| `radius` | Yarıçap | text |  |
| `diameter` | Çap | text |  |
| `orbital_period` | Yörünge Periyodu | text |  |
| `distance_from_sun` | Güneş'e Uzaklık | text |  |
| `distance` | Uzaklık | text |  |
| `atmosphere` | Atmosfer | text |  |
| `surface_temp` | Yüzey Sıcaklığı | text |  |
| `gravity` | Yerçekimi | text |  |
| `day_length` | Gün Uzunluğu | text |  |
| `moons` | Uydu Sayısı | number |  |
| `discovery_date` | Keşif Tarihi | date |  |
| `discoverer` | Keşfeden | text |  |
| `constellation` | Takımyıldız | text |  |
| `spectral_class` | Spektral Sınıf | text |  |
| `luminosity` | Işıma Gücü | text |  |
| `age` | Yaş | text |  |

## `spacecraft_mission` — Uzay Aracı / Görev

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `agency` | Ajans | text | ör: NASA, ESA, SpaceX |
| `mission_type` | Görev Türü | text | ör: İnsanlı, Keşif |
| `status` | Durum | text | ör: Tamamlandı, Devam Ediyor |
| `launch_date` | Fırlatma Tarihi | date |  |
| `duration` | Süre | text |  |
| `crew` | Mürettebat | textarea | Virgülle ayırın |
| `vehicle` | Araç | text |  |
| `spacecraft` | Uzay Aracı | text |  |
| `launch_site` | Fırlatma Alanı | text |  |
| `landing_site` | İniş Noktası | text |  |
| `target` | Hedef | text |  |
| `orbit_type` | Yörünge Türü | text |  |
| `cost` | Maliyet | text |  |
| `operator` | Operatör | text |  |
| `payload` | Yük | text |  |
| `total_flights` | Toplam Uçuş | number |  |
| `total_flight_time` | Toplam Uçuş Süresi | text |  |

## `physics_astrophysics` — Fizik ve Astrofizik

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `concept_type` | Kavram Türü | text | ör: Teori, Yasa, Fenomen |
| `formula` | Formül / Denklem | text |  |
| `discoverer` | Keşfeden / Öne Süren | text |  |
| `discovery_year` | Keşif / Önerme Yılı | text |  |
| `field` | Alt Alan | text | ör: Astrofizik, Kozmoloji, Kuantum |
| `related_theory` | İlişkili Teori | text |  |
| `units` | Ölçü Birimi | text |  |
| `significance` | Önemi | text |  |
| `applications` | Uygulamalar | textarea |  |
| `mathematical_framework` | Matematiksel Çerçeve | text |  |

## `astronomy` — Astronomi

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `observation_type` | Gözlem Türü | text | ör: Optik, Radyo, Kızılötesi |
| `magnitude` | Parlaklık (Kadir) | text |  |
| `constellation` | Takımyıldız | text |  |
| `right_ascension` | Sağ Açıklık | text |  |
| `declination` | Dik Açıklık | text |  |
| `distance` | Uzaklık | text |  |
| `observation_period` | Gözlem Periyodu | text |  |
| `first_observation` | İlk Gözlem | text |  |
| `instrument` | Kullanılan Araç | text | ör: Teleskop, Uydu |
| `wavelength` | Dalga Boyu | text |  |

## `space_agency` — Uzay Ajansı / Kuruluş

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `type` | Tür | text | ör: Devlet Ajansı, Özel Şirket |
| `founded` | Kuruluş Yılı | text |  |
| `headquarters` | Merkez | text |  |
| `director` | Başkan / Direktör | text |  |
| `country` | Ülke | text |  |
| `budget` | Bütçe | text |  |
| `employees` | Çalışan Sayısı | number |  |
| `website` | Web Sitesi | text |  |
| `notable_missions` | Önemli Görevler | textarea |  |
| `parent_organization` | Bağlı Kuruluş | text |  |

## `space_history` — Uzay Tarihi / Kişi

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `era` | Dönem | text | ör: Uzay Yarışı, Modern Dönem |
| `date` | Tarih | date |  |
| `nationality` | Uyruk | text |  |
| `birth_date` | Doğum Tarihi | date |  |
| `death_date` | Ölüm Tarihi | date |  |
| `role` | Rolü / Unvanı | text | ör: Astronot, Fizikçi, Mühendis |
| `achievements` | Başarılar | textarea |  |
| `missions_participated` | Katıldığı Görevler | textarea |  |
| `awards` | Ödüller | textarea |  |
| `organization` | Kuruluş | text |  |

## `space_technology` — Uzay Teknolojisi

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `technology_type` | Teknoloji Türü | text | ör: İtki, İletişim, Yaşam Destek |
| `developer` | Geliştirici | text |  |
| `development_year` | Geliştirme Yılı | text |  |
| `status` | Durum | text | ör: Aktif, Geliştirme Aşamasında |
| `application` | Uygulama Alanı | text |  |
| `specifications` | Teknik Özellikler | textarea |  |
| `power_source` | Güç Kaynağı | text |  |
| `materials` | Malzemeler | text |  |
| `efficiency` | Verimlilik | text |  |
| `trl` | Teknoloji Hazırlık Seviyesi (TRL) | text | 1-9 |

## `astrobiology` — Astrobiyoloji

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `research_type` | Araştırma Türü | text | ör: Laboratuvar, Saha, Gözlem |
| `target_body` | Hedef Cisim | text | ör: Mars, Europa, Enceladus |
| `biosignature` | Biyoişaret | text |  |
| `habitability_criteria` | Yaşanabilirlik Kriterleri | textarea |  |
| `detection_method` | Tespit Yöntemi | text |  |
| `key_findings` | Önemli Bulgular | textarea |  |
| `related_missions` | İlişkili Görevler | textarea |  |
| `organisms` | İlgili Organizmalar | text |  |
| `conditions` | Koşullar | text | ör: Sıcaklık, Basınç, Radyasyon |

## `space_law` — Uzay Hukuku / Politika

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `treaty_name` | Antlaşma / Yasa Adı | text |  |
| `date_signed` | İmza Tarihi | date |  |
| `date_effective` | Yürürlük Tarihi | date |  |
| `signatories` | İmzacılar | textarea |  |
| `governing_body` | Düzenleyici Kuruluş | text |  |
| `scope` | Kapsam | text |  |
| `key_provisions` | Temel Hükümler | textarea |  |
| `status` | Durum | text | ör: Yürürlükte, Önerildi |
| `amendments` | Değişiklikler | textarea |  |

## `future_concepts` — Gelecek Teknoloji / Kavram

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `concept_type` | Kavram Türü | text | ör: Teorik, Deneysel, Kavramsal |
| `theoretical_basis` | Teorik Temel | text |  |
| `feasibility` | Uygulanabilirlik | text | ör: Düşük, Orta, Yüksek |
| `timeline` | Tahmini Zaman Çizelgesi | text |  |
| `proposed_by` | Önerenler | text |  |
| `proposed_year` | Öneri Yılı | text |  |
| `energy_requirements` | Enerji Gereksinimleri | text |  |
| `challenges` | Zorluklar | textarea |  |
| `current_research` | Mevcut Araştırmalar | textarea |  |
| `scale` | Ölçek | text | ör: Gezegen, Yıldız Sistemi, Galaktik |

## `planetary_science` — Gezegen Bilimi

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `planet_type` | Gezegen Türü | text | ör: Kayaç, Gaz Devi, Buz Devi |
| `composition` | Bileşim | text |  |
| `atmosphere_composition` | Atmosfer Bileşimi | text |  |
| `surface_features` | Yüzey Özellikleri | text |  |
| `internal_structure` | İç Yapı | text |  |
| `magnetic_field` | Manyetik Alan | text |  |
| `geological_activity` | Jeolojik Aktivite | text |  |
| `water_presence` | Su Varlığı | text |  |
| `temperature_range` | Sıcaklık Aralığı | text |  |
| `habitability` | Yaşanabilirlik | text | ör: Yaşanabilir Bölge, Yaşanılamaz |

## `basic_concept` — Temel Kavram

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `term_turkish` | Türkçe Terim | text |  |
| `term_english` | İngilizce Terim | text |  |
| `term_symbol` | Sembol / Kısaltma | text |  |
| `category_field` | Alan | text | ör: Fizik, Astronomi, Kozmoloji |
| `unit` | Birim | text | ör: m/s, kg, AU |
| `formula` | Formül | text | ör: E=mc² |
| `discovered_by` | Keşfeden / Tanımlayan | text |  |
| `discovery_year` | Keşif / Tanım Yılı | text |  |
| `related_concepts` | İlgili Kavramlar | text |  |

## `space_medicine` — Uzay Tıbbı

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `topic_turkish` | Konu (TR) | text |  |
| `topic_english` | Konu (EN) | text |  |
| `affected_system` | Etkilenen Sistem | text | ör: Kas-iskelet, Kardiyovasküler |
| `risk_level` | Risk Seviyesi | text | ör: Düşük, Orta, Yüksek, Kritik |
| `exposure_duration` | Maruz Kalma Süresi | text |  |
| `countermeasures` | Karşı Önlemler | text |  |
| `research_missions` | Araştırma Görevleri | text | ör: ISS, Skylab |
| `key_studies` | Önemli Çalışmalar | text |  |

## `earth_space` — Dünya ve Uzay

| anahtar | etiket | tür | ipucu |
|---|---|---|---|
| `phenomenon_turkish` | Olgu (TR) | text |  |
| `phenomenon_english` | Olgu (EN) | text |  |
| `region` | Etki Alanı | text | ör: Manyetosfer, İyonosfer, Yer yüzeyi |
| `cause` | Neden | text | ör: Güneş rüzgarı, CME |
| `frequency` | Sıklık | text | ör: Sürekli, ~11 yıl döngü |
| `measurement` | Ölçüm Yöntemi | text |  |
| `monitoring_missions` | İzleme Görevleri | text | ör: SOHO, DSCOVR |
| `impact_on_earth` | Dünya Etkisi | text |  |

## `event` — Etkinlik

Hazır (preset) alan YOK: bütün alanlar serbest anahtar + `_field_order`.

## `general` — Genel

Hazır (preset) alan YOK: bütün alanlar serbest anahtar + `_field_order`.

