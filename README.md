# IT911: IT Destek Talebi Portalı

Çalışanların teknik sorunlarını tek bir sayfadan bildirebildiği, talepleri **Microsoft Forms, Excel ve Power Automate** ile otomatik kaydeden ve önceliğe göre IT ekibine ileten bir destek portalı.

![HTML](https://img.shields.io/badge/HTML%20%7C%20CSS%20%7C%20JS-e34f26) ![Power Automate](https://img.shields.io/badge/Power%20Automate-0066ff) ![Microsoft Forms](https://img.shields.io/badge/Microsoft%20Forms-008272) ![Excel](https://img.shields.io/badge/Excel-217346)

## Amaç

Destek talepleri e-posta ve mesajlara dağıldığında takip edilemez, öncelik belirlenemez ve ölçülemez. IT911 talebi tek formda toplar, kayıt altına alır ve aciliyetine göre doğru kişiye yönlendirir.

## Nasıl çalışır?

```
Çalışan → IT911 sayfası → Microsoft Forms → Power Automate → Excel tablosu
                                                  │
                                                  └─ Öncelik koşulu
                                                       ├─ Yüksek → IT ekibine acil e-posta
                                                       └─ Orta / Düşük → normal bildirim
```

1. Çalışan sayfadaki **Destek talebi oluştur** düğmesiyle formu açar.
2. Form alanları: ad soyad, e-posta, işletim sistemi, kategori, açıklama ve öncelik.
3. Power Automate akışı yeni yanıtı yakalar ve Excel tablosuna bir satır ekler. Her talebe zaman damgalı bir `TicketID` (örnek: `TKT-261202143012`) verilir, durum **Açık** olarak başlar.
4. Akış önceliği kontrol eder. **Yüksek** öncelikli talepler için IT ekibine yüksek önemli bildirim gider.

## Öncelik ve yanıt süreleri

| Öncelik | Örnek durum | İlk yanıt | Çözüm hedefi |
|---|---|---|---|
| Kritik | Sistem tamamen erişilemiyor | 30 dk | 4 saat |
| Yüksek | Çalışmayı engelleyen arıza | 2 saat | 1 iş günü |
| Orta | Kısmi sorun, alternatif var | 4 saat | 3 iş günü |
| Düşük | Bilgi veya istek | 1 iş günü | 5 iş günü |

## Excel veri modeli

`TicketID` · `AdSoyad` · `Eposta` · `IsletimSistemi` · `Kategori` · `Aciklama` · `Oncelik` · `OlusturmaTarihi` · `Durum` · `CozumTarihi` · `CozumSuresi`

`CozumSuresi`, çözüm ve oluşturma tarihleri arasındaki farktan saat cinsinden hesaplanır.

## Kullanılan teknolojiler

- **Arayüz:** HTML, CSS, JavaScript (tek dosya, açık/koyu tema, mobil uyumlu)
- **Talep toplama:** Microsoft Forms
- **Veri:** Excel (SharePoint / OneDrive tablosu)
- **Otomasyon:** Power Automate (tetikleyici, Excel satırı ekleme, koşul, e-posta)
- **Kullanıcı bazlı takip:** Power Apps (geliştirme aşamasında)

## Kurulum

1. Bir Microsoft Forms formu oluşturun (alanlar yukarıda).
2. SharePoint veya OneDrive'da yukarıdaki sütunlarla bir Excel **tablosu** hazırlayın.
3. Power Automate'te akışı kurun: *Yeni yanıt gönderildiğinde → Yanıt ayrıntılarını al → Tabloya satır ekle → Koşul (öncelik içerir "Yüksek") → E-posta gönder*.
4. `index.html` dosyasındaki `CONFIG` bölümüne kendi Forms ve Excel bağlantılarınızı yazın. Sayfanın altındaki **Yönetici ayarları** alanından da tarayıcıya girebilirsiniz.
5. Dosyayı herhangi bir statik barındırmada (GitHub Pages, SharePoint) yayınlayın.

## Durum ve sonraki adımlar

- [x] Talep sayfası, kategori kartları, öncelik tablosu, SSS
- [x] Forms → Excel otomatik kayıt, `TicketID` üretimi
- [x] Önceliğe göre ayrışan bildirim akışı
- [ ] Power Apps ile her kullanıcının yalnızca kendi taleplerini görmesi
- [ ] IT yönetici paneli ve durum güncelleme ("Çözüldü" butonu)
- [ ] SLA süresi aşan taleplere otomatik uyarı

## Notlar

Gerçek Forms, Excel ve Power Apps bağlantıları güvenlik nedeniyle bu depoda tutulmaz. `index.html` içindeki `CONFIG` bölümü bilerek boştur, bağlantılarınızı kendiniz girin.
