# Site raporu (`rapor`)

Sitenin bir gününün özeti. Araç **salt okunurdur**: hiçbir şey yazmaz ve günlük yazma sınırına sayılmaz.

## Kimler kullanabilir

- İzin `Site raporu: Oku` (`rapor:read`). Bu izin **yalnız site yöneticisi hesaplarında** işler. Yönetici olmayan bir hesaba verilse bile anahtarda görünmez.
- Tam yetkili yönetici anahtarında rapor zaten açıktır.
- Otomatik pilot anahtarlarında hiçbir zaman yoktur.
- Araç listesinde `rapor` yoksa anahtarda bu izin yoktur. Yönetici değilsen kullanamazsın; kullanıcıya bunu söyle.

## Çağrı

Her işlem yalnız isteğe bağlı bir `date` alanı alır:

- `date`: `YYYY-AA-GG`, İstanbul saatine göre gün. Verilmezse bugün.
- En çok 365 gün geriye gidilebilir. Gelecek gün, takvimde olmayan gün (`2026-02-30`) ya da başka biçim `DATE_INVALID` (400) döndürür.

```json
{ "action": "summary", "date": "2026-12-10" }
```

| İşlem | Ne döner |
|---|---|
| `summary` | Bütün bölümler tek yanıtta. Akşam özeti için bunu kullan. |
| `members` | Yeni üyelikler ve toplam üye sayısı |
| `system` | Sistem durumu: bileşenlerin şu anki durumu, günün denetim sayıları ve çalışma oranı, o gün açık olan olaylar |
| `security` | Güvenlik uyarıları ve engellenen kaynaklar (yalnız sayılar ve türler) |
| `chat` | Sohbet kullanımı: mesaj ve gönderen sayıları, en hareketli herkese açık odalar |
| `posts` | O gün oluşturulan topluluk gönderileri, haberler ve Starship paylaşımları |
| `wiki` | Yeni ve yayınlanan ansiklopedi maddeleri, düzenleme sayıları, o günkü doğrulamalar (`fact_checks`: sorunsuz, düzeltilen, insana bırakılan; bırakılanların özeti) |
| `articles` | Oluşturulan ve yayınlanan makaleler |
| `autopilot` | Otomatik pilotun o gün oluşturdukları ve güncelledikleri |
| `moderation` | O gün gelen şikâyetler, yasaklar, başvurular; bekleyen onay kuyrukları |
| `engagement` | En çok vakit geçirilen sayfalar, haberler, makaleler ve maddeler; yorum sayıları |
| `broadcasts` | O gün başlayan, biten ya da planlanan yayınlar |
| `operations` | Zamanlanmış işler, e-posta gönderimi, MCP çağrıları, veritabanı boyutu |
| `online` | Girişler ve sitede aynı anda en çok açık oturum |

Bölüm işlemleri `{ day, timezone, generated_at, <bölüm> }` döndürür. Alanların tam listesi aracın şemasındaki açıklamalarda yazar.

## Okurken dikkat

- **Bekleyen kuyruklar şu anı gösterir.** `moderation` içindeki `*_pending` ve `articles_in_review` raporun üretildiği andaki durumdur. Geçmiş bir günü sorsan da bugünkü kuyruğu görürsün.
- **"O gün görülen üye" yalnız bugün için doludur.** Geçmiş günlerde `members_seen_today` boş (`null`) gelir.
- **Okunma oturum-dakikasıdır.** `engagement` bir sayfanın kaç dakika açık kaldığını sayar; açık unutulan tek bir sekme de sayılır. Yüksek bir sayıda `peak` 1 ise büyük olasılıkla tek kişidir. Bunu "çok okundu" diye sunma.
- **Dakikalık veri yaklaşık 30 gün tutulur.** Daha eski günlerde `online` ve `engagement` boş gelebilir.
- **Olmayan veri:** Sunucu hata oranı, API gecikmesi ve depolama boyutu raporda yok. Olmayan bir sayıyı tahminle doldurma.

## Gizlilik

Rapor yöneticiye özeldir. Üye ve yasaklanan kullanıcı adları, güvenlik özetleri ve iç işletim bilgisi içerir.

- Raporu ya da içinden bir parçayı herkese açık bir yere (site, topluluk, Discord kanalı, herkese açık depo) yazma.
- Özeti yalnız kullanıcının istediği özel kanala gönder.
- E-posta adresi, IP adresi ve mesaj içeriği zaten dönmez; başka bir yerden bulup ekleme.

## Akşam özeti nasıl yazılır

1. `summary` çağır (`date` vermezsen bugün).
2. Önce olağan dışı olanı yaz: başarısız zamanlanmış işler, kesinti ya da olay, kritik güvenlik uyarısı, bekleyen şikâyet ve onaylar.
3. Sonra günün sayıları: yeni üye, gönderi, madde, makale, sohbet, en yüksek eş zamanlı oturum.
4. Sıfır olan bölümleri tek satırda geç ("yeni şikâyet yok").
5. Sayıları rapordan birebir al. Yorum katıyorsan yorum olduğunu belli et.
