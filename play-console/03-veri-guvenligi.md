# Veri güvenliği formu

Oyunun reklam, satın alma ve Firebase içeren sürümüne göre hazırlandı. Form, dağıtımdaki bütün sürümleri kapsar; bu SDK'lardan biri çıkarsa ya da yeni reklam ağı eklenirse güncellenmeli.

## Genel sorular

| Soru | Yanıt |
| --- | --- |
| Uygulama zorunlu veri türlerini topluyor veya paylaşıyor mu? | **Evet** |
| Bütün veriler aktarımda şifreleniyor mu? | **Evet** |
| Hesap oluşturma yöntemi | Uygulamada hesap oluşturulamaz |
| Kullanıcı veri silme talep edebilir mi? | **Şimdilik Hayır.** Oyun, analiz kaydını bulmaya yarayan kimliği henüz oyuncuya göstermiyor. Bu eklenince Evet yapılabilir |

## Veri türleri

"Toplama" verinin cihazdan çıkmasıdır, SDK'ların yaptığı da sayılır. "Zorunlu", oyuncunun kapatamadığı anlamına gelir.

| Veri türü | Toplanıyor | Paylaşılıyor | Zorunlu mu | Amaçlar | Kaynağı |
| --- | --- | --- | --- | --- | --- |
| Konum → Yaklaşık konum | Evet | Evet | Zorunlu | Uygulama işlevi, Analiz, Reklamcılık, Sahtekârlığı önleme | IP adresi: AppLovin, Unity IAP, Firebase |
| Kişisel bilgiler → Kullanıcı kimlikleri | Evet | Hayır | Zorunlu | Uygulama işlevi, Analiz | Unity IAP |
| Finansal bilgiler → Satın alma geçmişi | Evet | Hayır | Zorunlu | Uygulama işlevi, Analiz | Unity IAP, Firebase |
| Uygulama etkinliği → Uygulama etkileşimleri | Evet | Evet | Zorunlu | Analiz, Reklamcılık, Sahtekârlığı önleme | Reklam etkileşimi (AppLovin), ekran gezintisi (Firebase) |
| Uygulama etkinliği → Diğer işlemler | Evet | Hayır | **İsteğe bağlı** | Analiz | Bölüm sonuçları, izinle (Firebase) |
| Uygulama bilgileri → Kilitlenme günlükleri | Evet | Hayır | Zorunlu | Analiz | Crashlytics, Unity IAP |
| Uygulama bilgileri → Teşhis | Evet | Evet | Zorunlu | Uygulama işlevi, Analiz, Reklamcılık | Unity IAP, Firebase, AppLovin |
| Uygulama bilgileri → Diğer performans verileri | Evet | Hayır | Zorunlu | Uygulama işlevi, Analiz | Unity IAP |
| Cihaz veya diğer kimlikler | Evet | Evet | Zorunlu | Uygulama işlevi, Analiz, Reklamcılık, Sahtekârlığı önleme | Reklam kimliği ve kurulum kimlikleri (hepsi) |

Hiçbirinde "geçici olarak işleniyor" seçme.

**Toplanmıyor:** ad, e-posta, adres, telefon, kesin konum, ödeme bilgileri (kart), sağlık, mesajlar, fotoğraf ve video, ses, dosyalar, takvim, kişiler, web geçmişi.

Oyuncunun kendi isteğiyle destek için gönderdiği e-posta uygulama dışından gelir. Oyuna mesaj formu eklenirse e-posta ve mesaj türleri de beyan edilmeli.

## Dayanak ve kesinlik

- Unity satırları [Unity IAP 5.4 ve sonrası için Play beyanından](https://docs.unity.com/en-us/iap/privacy-and-consent/google-play-data-safety). Oyun 5.4.4 kullanıyor.
- Firebase satırları [Firebase](https://firebase.google.com/docs/android/play-data-disclosure) ve [Analytics](https://support.google.com/analytics/answer/11582702?hl=en) açıklamalarından ve oyunun olay listesinden.
- **AppLovin satırları çıkarım.** AppLovin'in Play formu için hazır bir tablosunu bulamadım; [gizlilik politikasındaki](https://legal.applovin.com/privacy/) veri listesini Play'in türlerine eşledim. Formu göndermeden önce AppLovin panelinden veya desteğinden teyit et.
- Tanımlar: [Google Veri güvenliği](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en)

## Politikayla birlikte tutması gereken ayarlar

- Google Analytics → Veri saklama: 14 ay.
- BigQuery bağlanırsa tablolara 14 aylık silinme süresi. Orada kendiliğinden silinmez.
- Google Signals ve Google Ads bağlantısı kapalı kalsın; açılırsa yeni veri türleri eklenir.
