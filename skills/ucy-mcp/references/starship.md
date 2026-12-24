# `starship` aracı

Güncel belgeler: https://uzaycaginda.org/dokumanlar/starship-anlik.md ve https://uzaycaginda.org/dokumanlar/mcp-baslangic.md

Starship anlık akışı (`/starship/anlik`), SpaceX Starship programıyla ilgili kısa ve kaynak adresli güncellemeleri zaman çizelgesi olarak gösterir. Yeni güncellemeler sitenin Discord kanalına da gidebilir.

## İşlemler ve izinler

| İzin | İşlem | Ne yapar |
|---|---|---|
| Oku | `list` | Yayındaki en yeni güncellemeler ve kendi taslakların. Alan: `limit` (1–50, varsayılan 20). |
| Oluştur | `create` | Yeni güncelleme. |
| Oluştur, Düzenle | `upload_image` | Bilgisayardaki görsel için yükleme bağlantısı; dönen `url` `image_url`'e yazılır, `create`'te aynı `id` verilir. |
| Düzenle | `update` | Başlığı, içeriği ya da kaynağı değiştirir. Alanlar: `id` zorunlu; `title`, `content`, `source_url`, `image_url`, `image_source_url`, `remove_image` (verilmeyen değişmez). |
| Sil | `delete` | Arşivler: geri alınabilir, sitede görünmez olur, Discord mesajı silinir. Alan: `id`. |
| Sil | `restore` | Arşivdekini geri getirir: doğrudan paylaşım izni varsa yayınlanır, yoksa taslağa döner. Alan: `id`. |

- **`list` yanıtı:** Her satırda `id`, `title`, `text` (görünen metin), `links`, `source_url`, `status`, `created_at` ve `author_username` gelir.
- **Ön koşul:** Hesabın Starship paylaşma yetkisi olmalı; yoksa `NO_STARSHIP_PERMISSION`.
- **Doğrudan paylaşım:**
  - Bu izin varsa güncelleme hemen yayınlanır.
  - Yoksa taslak (`draft`) kalır: kullanıcı https://uzaycaginda.org/starship/anlik sayfasının başındaki **Taslaklarınız** bölümünden okuyup yayınlar. Yayındaki güncelleme de değiştirilemez (`PUBLISH_NOT_ALLOWED`).
  - Yanıtta `id`, `status`, `url` ve taslakta `next_step` gelir.
- **Başkasının güncellemesi:** Yalnız tam yetkiyle işlenebilir.
- **Yayındakini düzenleme:** Yayındaki bir güncelleme düzenlenince Discord'daki eski mesaj silinir ve güncel hâliyle yeniden gönderilir.

## `create` alanları ve kuralları

| Alan | Zorunlu | Kural |
|---|---|---|
| `title` | evet | En çok 120 karakter. |
| `content` | evet | HTML. Görünen metin en çok 400 karakter. Bağlantılar ve biçimlendirme görünmez ama saklanan uzunluğa sayılır; toplam saklanan uzunluk en çok 2000 karakter. Yalnız güvenli biçimlendirme kalır: kalın, italik, bağlantı. |
| `source_url` | evet | Geçerli bir https adresi. İçerikte **bağlantı olarak** da geçmeli, yoksa `SOURCE_NOT_IN_CONTENT`. |
| `image_url` | hayır | Doğrudan görsel dosyası (https; JPEG, PNG, WebP, GIF, AVIF; en çok 10 MB). Verilmezse site kaynak sayfanın önizleme görselini dener (X/Twitter hariç). |
| `image_source_url` | hayır | Görselin yayımlandığı sayfa; verilmezse `source_url`. |

- **Aynı kaynak:** Aynı kaynak için yalnız bir güncelleme olabilir. İkincisi `DUPLICATE_SOURCE` (409) verir ve varsa mevcut güncellemenin `existing_id` değeri döner. Bu durumda yeni güncelleme açma; gerekiyorsa mevcut olanı `update` et.
- **Kaynak karşılaştırması:** Adresteki `www.`, `utm_` parametreleri, `#` parçası ve sondaki `/` karşılaştırmada yok sayılır.
- **Görsel künyesi:** Görselin altında kaynağı ("Görsel: <alan adı>") otomatik gösterilir.
- **Görsel alınamazsa:** Güncelleme yalnız metinle yapılır; yanıtta `image: "skipped"` ve `image_error` gelir.
- **Görselsiz paylaşım seçeneği yok:** `image_url` vermezsen site kaynak sayfanın önizleme görselini dener. Bu bazen yalnız bir logo olur. Uygun bir görsel biliyorsan `image_url` ile kendin ver.

## Üslup

- Tek bir gelişmeyi anlatan kısa bir haber notu yaz. Başlık olayı söylesin. Metin 1–3 cümle olsun ve kaynağa bağlantı versin.
- Kaynağın söylemediğini ekleme. Kesinleşmemiş tarih ya da plan varsa öyle yaz ("SpaceX henüz tarih vermedi").
- Paylaşmadan önce `list` ile aynı gelişmenin başka bir kaynakla zaten paylaşılıp paylaşılmadığına bak. Aynı kaynağı site zaten `DUPLICATE_SOURCE` ile durdurur; `list` farklı kaynaktan gelen aynı haberi yakalamak içindir.

## Örnek

```json
{
  "action": "create",
  "title": "Ship 43 altı motorlu statik ateşlemeyi tamamladı",
  "content": "<p>SpaceX, Ship 43'ün altı Raptor motorunun hepsini tam süre çalıştırdığını <a href=\"https://x.com/SpaceX/status/…\">duyurdu</a>. Şirket uçuş tarihi vermedi.</p>",
  "source_url": "https://x.com/SpaceX/status/…"
}
```

(`…` olan yerler örnek için kısaltıldı.)
