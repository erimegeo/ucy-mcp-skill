# Hata kodları

Araç hataları `HTTP <durum> <KOD>: <ileti>` biçiminde gelir. Güncel liste: https://uzaycaginda.org/dokumanlar/mcp-baslangic.md

**Genel kural:**
- **401 ve 403:** Tekrar deneme. Anahtar ya da yetki düzelmeden sonuç değişmez; kullanıcıya hangi iznin eksik olduğunu söyle.
- **429 ve 503:** Bekleyip (`Retry-After` varsa o kadar) bir kez daha dene.
- **409:** Durumu yeniden oku, sonra karar ver.
- **400:** Girdiyi düzelt; aynı girdiyle tekrar deneme.

## Kimlik ve erişim

| Kod | Anlamı | Ne yap |
|---|---|---|
| `MISSING_TOKEN` (401) | `Authorization` başlığı yok | Bağlantı kurulmamış; OAuth istemcisi (ChatGPT) yanıttaki adresten girişi kendisi başlatır |
| `MALFORMED_TOKEN` (401) | Başlık `Bearer <anahtar>` biçiminde değil | Kurulumu düzelt; claude.ai'da anahtar "Bearer" olmadan yapıştırılır |
| `UNKNOWN_TOKEN` (401) | Anahtar tanınmıyor | Kullanıcı yeni anahtar oluşturur |
| `EXPIRED_TOKEN` (401) | Anahtarın süresi dolmuş | Kullanıcı yeni anahtar oluşturur |
| `REVOKED_TOKEN` (401) | Anahtar iptal edilmiş | Kullanıcı yeni anahtar oluşturur |
| `AUTH_BLOCKED` (429) | Çok fazla başarısız deneme | `Retry-After` kadar bekle |
| `BROWSER_REJECTED` (403) | İstek tarayıcıdan geldi | Bağlantıyı istemciden (uygulama, terminal, sunucu) kur |
| `MCP_ACCESS_DISABLED` (403) | Hesabın MCP erişimi kapalı | Kullanıcı https://uzaycaginda.org/hesap/duzenle#mcp adresinden başvurur |
| `VERIFICATION_REQUIRED` (403) | Hesabın kimliği doğrulanmamış | Kullanıcı https://uzaycaginda.org/hesap-dogrula adresinden doğrular |
| `BODY_TOO_LARGE` (413) | İstek 1 MB'tan büyük | İçeriği böl |
| `USER_BANNED` (403) | Hesap askıda | — |
| `SOURCE_NOT_ALLOWED` (403) | Anahtar belirli ağlarla sınırlı, istek o ağdan gelmiyor | Kullanıcı anahtarı kontrol eder |
| `TOO_MANY_KEYS` | En çok 10 etkin anahtar | Kullanıcı birini iptal eder |

## Yetki

| Kod | Anlamı |
|---|---|
| `ACTION_NOT_ALLOWED` (403) | Anahtarın bu işlem için izni yok ya da kullanıcı bu içerik türünü ayarlarından kapatmış (şemadaki `action` listesine bak) |
| `NO_STARSHIP_PERMISSION` (403) | Hesabın Starship paylaşma yetkisi yok |
| `NO_NEWS_PERMISSION` (403) | Hesabın haber yazma yetkisi yok |
| `PUBLISH_NOT_ALLOWED` (403) | İşlem yayına alacak, editöre gönderecek ya da yayındaki içeriği değiştirecek ama "Doğrudan paylaşım" izni yok. Dolanma: kullanıcı taslağı sitede kendisi paylaşır. Ansiklopedide `status: "draft"` ile taslak kaydedilebilir |
| `NOT_AUTHOR` (403) | Kayıt sana ait değil, tam yetki de yok |
| `ON_HOLD` (403) | Haber incelemede, düzenlenemez |

## Bulunamadı ve durum çakışması

| Kod | Anlamı |
|---|---|
| `NOT_FOUND` (404) | Kayıt yok ya da görmeye yetkin yok (başkasının taslağı yokmuş gibi görünür) |
| `NOT_ARCHIVABLE` (409) | Starship `delete`: yalnız yayındaki ya da onay bekleyen güncelleme; haber `archive`: yalnız yayındaki haber |
| `NOT_ARCHIVED` (409) | `restore`: yalnız arşivdeki kayıt geri getirilebilir |
| `DUPLICATE_SOURCE` (409) | Starship: bu kaynak için zaten güncelleme var; `existing_id` döner |
| `NEWS_ID_CONFLICT`, `SLUG_CONFLICT` (409) | Haber zaten oluşmuş olabilir ya da adres üretilemedi. Önce `list` ile bak, yoksa tekrar dene |
| `REVISION_CONFLICT` (409) | Ansiklopedi sayfası sen okuduktan sonra değişti; `current_revision_number` döner. Yeniden `get` et |

## Girdi

| Kod | Anlamı |
|---|---|
| `INVALID_INPUT` (400) | Girdi şemaya uymuyor |
| `ID_REQUIRED` (400) | `id` verilmemiş |
| `ID_OR_SLUG_REQUIRED` (400) | `get`: `id` ya da `slug` gerekli |
| `PAGE_ID_REQUIRED` (400) | Ansiklopedi `archive` / `unarchive`: `page_id` gerekli |
| `BASE_REVISION_REQUIRED` (400) | Ansiklopedi `update`: `base_revision_number` gerekli |
| `QUERY_INVALID` (400) | Ansiklopedi `search`: `query` 2–100 karakter |
| `COVER_URL_INVALID` (400) | Ansiklopedi kapağı sitenin deposunda değil: önce `upload_image` (`purpose: "cover"`) |
| `CATEGORY_PARENT_REQUIRED` (400) | Ansiklopedi `custom_categories`: yeni kategoride `parent_id` gerekli |
| `ROLE_REQUIRED` (403) | Ansiklopedi `check_record`: sitede admin ya da editör rolü gerekir |
| `REVISION_AHEAD` (409) | Ansiklopedi `check_record`: `revision_number` sayfanın güncel sürümünden büyük |
| `DATE_INVALID` (400) | Rapor `date`: `YYYY-AA-GG`, bugün ya da son 365 gün içinde |
| `TITLE_REQUIRED`, `TITLE_TOO_LONG` (400) | Başlık boş ya da uzun (Starship 120, haber 200, makale 500) |
| `EXCERPT_REQUIRED`, `EXCERPT_TOO_LONG` (400) | Özet boş ya da uzun (haber 300, makale 400) |
| `CONTENT_EMPTY`, `CONTENT_TOO_LONG` (400) | İçerik boş ya da sınırı aşıyor (Starship görünen 400 / saklanan 2000; haber 60.000; makale 200.000) |
| `CATEGORY_INVALID` (400) | Haber kategorisi 19 kategoriden biri değil; makalede kategori kodu geçersiz (`options`) |
| `SOURCES_REQUIRED`, `SOURCES_INVALID` (400) | Haber kaynakları eksik ya da geçersiz; 1–10 https kaynak |
| `SOURCE_REQUIRED` (400) | Starship `source_url` verilmemiş |
| `SOURCE_INVALID` (400) | Kaynak geçerli bir https adresi değil |
| `SOURCE_NOT_IN_CONTENT` (400) | Starship kaynak adresi içerikte bağlantı olarak yok |
| `HOST_NOT_ALLOWED` (400) | Bir bağlantı izin verilen sitelerden değil ya da https değil |
| `NO_CHANGES` (400) | Haber `update`: değişecek alan yok |
| `IMAGES_INVALID` (400) | `images` liste değil ya da çok görsel (haber 10, makale 20) |

## Makale

| Kod | Anlamı | Ne yap |
|---|---|---|
| `VERSION_REQUIRED` (400) | `content` değişiyor ama `version` yok | `get` ile oku, `version`'ı ver |
| `STALE_VERSION` (409) | Makale sen okuduktan sonra değişmiş | Yeniden `get` et, değişikliği yeni hâline uygula |
| `ARTICLE_LOCKED` (409) | Makaleyi başka bir yazar düzenliyor | Bekle; kullanıcıya kimin düzenlediğini söyle |
| `ARTICLE_OPEN_IN_EDITOR` (409) | Makale kullanıcının kendi editör sekmesinde açık | Sekmeyi kapatmasını iste, ~2 dakika sonra dene |
| `ARTICLE_SUSPENDED` (423) | Yönetici makaleyi durdurmuş | Yazılamaz; kullanıcıya söyle |
| `ARTICLE_DELETED` (409) | Makale çöp kutusunda | İstenirse `restore` |
| `ON_APPROVAL_REQUIRED` (400) | `submit`: onaydan sonra ne olacağı seçilmemiş | Kullanıcıya sor: `publish` (kendiliğinden yayın) mi, `wait` (kendisi yayınlar ya da zamanlar) mı |
| `ALREADY_APPROVED` (409) | Makale onaylı | Kullanıcı https://uzaycaginda.org/paylasimlarim?durum=onaylanan sayfasından yayınlar ya da zamanlar |
| `INVITE_LIMIT` (429) | Günde en çok 20 ortak yazar eklenebilir | Bekle |
| `TERMS_REQUIRED` (400) | Gönderim koşulları onaylanmamış | İletideki metni kullanıcıya göster; onaylarsa `accept_terms: true` |
| `ALREADY_IN_REVIEW` (409) | Zaten incelemede | Bir şey yapma |
| `CONTENT_REQUIRED`, `CATEGORY_REQUIRED` (400) | `submit`: içerik ya da kategori boş | Tamamla |
| `NO_DRAFT_COPY` (400, 409) | Yayındaki makalenin taslak kopyası yok | Önce `update` |
| `DRAFT_COPY_EXISTS` (409) | `unpublish`: taslak kopyası duruyor | Kullanıcıya sor: `submit` mi, `delete_draft` mı |
| `NOT_PUBLISHED`, `NOT_DELETED` (409) | Makale yayında / çöp kutusunda değil | Durumu `get` ile oku |
| `REFERENCE_INVALID` (400) | Kaynağın türü ya da alanı geçersiz | İletideki alanı düzelt; türler `options`'ta |
| `TAGS_INVALID` (400) | Etiket listesi geçersiz | En çok 30, virgülsüz |
| `AUTHOR_NOT_FOUND` (400) | Kullanıcı adı yok | Adı kullanıcıya doğrulat |
| `NOTHING_TO_UPDATE` (400) | Değişecek alan verilmemiş | — |
| `SAVE_FAILED` (500) | Kayıt tamamlanamadı | `get` ile bak, gerekirse yeniden dene |

Dosya gönderme bağlantısı (`upload_url`) JSON döner: `UPLOAD_LINK_INVALID` (401; süresi dolmuş, aynı `id` ile yenisini iste), `FILE_REQUIRED` (400; gövde boş), `IMAGE_TYPE_INVALID` (400), `IMAGE_TOO_LARGE` (50 MB), `LENGTH_REQUIRED` (411; `curl --data-binary @dosya` kullan), `UPLOAD_FAILED` (500; yeniden dene).

## Görsel

Haber, makale ve Starship'te görsel hatası işlemi durdurmaz: kayıt görselsiz yapılır, yanıtta `image: "skipped"` ve `image_error` gelir. Ansiklopedi `upload_image`'da ise hata olarak döner.

| Kod | Anlamı | Ne yap |
|---|---|---|
| `IMAGE_URL_INVALID` | Adres https değil, geçersiz ya da izin verilmeyen bir adres (sitenin kendisi, özel ağ) | Doğrudan, herkese açık https dosya adresi ver |
| `IMAGE_FETCH_FAILED` | Görsel indirilemedi | Başka bir boyut ya da küçük resim (thumb) adresi dene; Commons'ta 1280–2560 px |
| `IMAGE_TOO_LARGE` | 10 MB'tan büyük ya da çözünürlük çok yüksek | Daha küçük sürümü ver |
| `IMAGE_TYPE_INVALID` | Desteklenmeyen biçim (ör. SVG, HTML sayfası) | JPEG, PNG, WebP, GIF ya da AVIF dosyasının kendisini ver |
| `IMAGE_TIMEOUT` | İndirme zamanında bitmedi (haber görsel adımı ~60 sn) | Daha küçük dosya ver ya da sonra `update` ile ekle |
| `IMAGE_PROCESS_FAILED`, `IMAGE_REJECTED` | Görsel işlenemedi ya da kabul edilmedi | Başka görsel dene |
| `IMAGE_NOT_PLACED` | `images`: görselin içerikte yer tutucusu (`<p>{{gorsel:N}}</p>`) yok | Yer tutucuyu ekle |
| `IMAGE_SOURCE_INVALID` | Görselin kaynak sayfası adresi geçersiz; makalede dış görselde hiç verilmemiş | https sayfa adresi ver |

Not: Haberde hareketli GIF durağan görsele dönüşür (yalnız ilk kare kalır). Animasyon önemliyse görsel yerine metinde kaynağa bağlantı ver ve açıklamaya "animasyon" yazma.

## Sınırlar ve sunucu

| Kod | Anlamı |
|---|---|
| `RATE_LIMITED` (429) | Hız sınırı; `Retry-After` kadar bekle |
| `DAILY_QUOTA` (429) | Bu türdeki günlük içerik kotası doldu; aynı içeriği düzeltmek sürdürülebilir, yeni içerik ertesi güne kalır |
| `DAILY_CAP` (429) | Günlük işlem sınırı doldu; ertesi güne kadar yazma yapılamaz |
| `TEMPORARY_ERROR` (503) | Geçici hata; biraz sonra tekrar dene |
| `INTERNAL_ERROR` (500) | Beklenmeyen hata; bir kez tekrar dene, sürerse kullanıcıya bildir |

Yalnız otomatik pilot anahtarlarında görülenler: `NEWS_DAILY_CAP`, `AUTOPILOT_DISABLED`, `AUTOPILOT_OFF_HOURS`.
