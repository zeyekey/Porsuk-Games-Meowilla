# Veri güvenliği formu

Oyunun reklam, satın alma, Firebase ve **isteğe bağlı Google/Apple girişi** içeren sürümüne göre hazırlandı. Giriş verileri 24 Aralık 2026'da koda göre doğrulandı, telefonda henüz denenmedi. Girişsiz bir sürüm yayımlanırsa bu satırlar ve hesap yanıtları geri alınmalı. Form, dağıtımdaki bütün sürümleri kapsar; bu SDK'lardan biri çıkarsa ya da yeni reklam ağı eklenirse güncellenmeli.

## Genel sorular

| Soru | Yanıt |
| --- | --- |
| Uygulama zorunlu veri türlerini topluyor veya paylaşıyor mu? | **Evet** |
| Bütün veriler aktarımda şifreleniyor mu? | **Evet** |
| Hesap oluşturma yöntemi | **OAuth** |
| Hesap silme adresi | `https://zeyekey.github.io/Meowilla/data-request/#delete` (sayfa yayına alınınca) |
| Kullanıcı veri silme talep edebilir mi? | **Evet**, iki koşulla: yüklenen sürümde Ayarlar → Gizlilik'te oyuncu kodu görünüyor ve gelen talepleri aşağıdaki adımlarla biri siliyor. Biri eksikse Hayır seç |

## Veri türleri

"Toplama" verinin cihazdan çıkmasıdır, SDK'ların yaptığı da sayılır. "Zorunlu", oyuncunun kapatamadığı anlamına gelir.

| Veri türü | Toplanıyor | Paylaşılıyor | Zorunlu mu | Amaçlar | Kaynağı |
| --- | --- | --- | --- | --- | --- |
| Konum → Yaklaşık konum | Evet | Evet | Zorunlu | Uygulama işlevselliği, Analiz, Reklam veya pazarlama, Sahtekarlığı önleme, güvenlik ve kanunlara uygunluk | IP adresi: AppLovin, Unity IAP, Firebase |
| Kişisel bilgiler → Ad | Evet | Hayır | **İsteğe bağlı** | Uygulama işlevselliği, Hesap yönetimi | Google/Apple girişi |
| Kişisel bilgiler → E-posta adresi | Evet | Hayır | **İsteğe bağlı** | Uygulama işlevselliği, Hesap yönetimi | Google/Apple girişi |
| Kişisel bilgiler → Diğer bilgiler | Evet | Hayır | **İsteğe bağlı** | Hesap yönetimi | Google profil resminin adresi (Firebase Auth saklar) |
| Kişisel bilgiler → Kullanıcı kimlikleri | Evet | Hayır | Zorunlu | Uygulama işlevselliği, Analiz, Hesap yönetimi | Unity IAP, giriş kimliği |
| Finansal bilgiler → İşlem geçmişi | Evet | Hayır | Zorunlu | Uygulama işlevselliği, Analiz | Unity IAP; satın alma adımları ve harcama aralığı, izinle (Firebase) |
| Uygulama etkinliği → Uygulama işlemleri | Evet | Evet | Zorunlu | Analiz, Reklam veya pazarlama, Sahtekarlığı önleme, güvenlik ve kanunlara uygunluk | Reklam etkileşimi (AppLovin); ekran gezintisi, reklam ağı ve reklam geliri, izinle (Firebase) |
| Uygulama etkinliği → Diğer işlemler | Evet | Hayır | **İsteğe bağlı** | Uygulama işlevselliği, Analiz | Bulut kaydı (girişle); bölüm sonuçları ve hareketleri, kurulumdan beri geçen gün, izinle (Firebase) |
| Uygulama bilgileri → Kilitlenme günlükleri | Evet | Hayır | Zorunlu | Analiz | Unity IAP (her zaman), Crashlytics (izinle) |
| Uygulama bilgileri → Teşhisler | Evet | Evet | Zorunlu | Uygulama işlevselliği, Analiz, Reklam veya pazarlama | Unity IAP, Firebase, AppLovin |
| Uygulama bilgileri → Uygulama performansıyla ilgili diğer veriler | Evet | Hayır | Zorunlu | Uygulama işlevselliği, Analiz | Unity IAP |
| Cihaz veya diğer kimlikler | Evet | Evet | Zorunlu | Uygulama işlevselliği, Analiz, Reklam veya pazarlama, Sahtekarlığı önleme, güvenlik ve kanunlara uygunluk | Reklam kimliği ve kurulum kimlikleri (hepsi) |

Hiçbirinde "geçici olarak işleniyor" seçme.

**Toplanmıyor:** adres, telefon, kesin konum, ödeme bilgileri (kart), sağlık, mesajlar, fotoğraf ve video, ses, dosyalar, takvim, kişiler, web geçmişi.

Oyuncunun kendi isteğiyle destek için gönderdiği e-posta uygulama dışından gelir. Oyuna mesaj formu eklenirse e-posta ve mesaj türleri de beyan edilmeli.

## Silme talebi gelince

1. Talepteki oyuncu kodunu al. Bu, Firebase uygulama örneği kimliğidir.
2. Google Analytics'teki kullanıcı etkinliği raporunda bu kimliği bul ve kullanıcıyı sil. Aynı işlem User Deletion API ile de yapılabilir. [Google](https://support.google.com/analytics/answer/9019185?hl=en)
3. BigQuery bağlıysa bu kimliğe ait satırları orada ayrıca sil (`user_pseudo_id` alanı).
4. Satın alma verisi istenirse Unity'nin IAP destek formundan silme iste. Unity bu talebi oyuncudan değil geliştiriciden kabul eder. [Unity](https://docs.unity.com/en-us/iap/privacy-and-consent/overview)
5. Oyuncu hesabını web'den sildirmek isterse Firebase konsolunda Authentication'da hesabı e-postasıyla bul, önce Realtime Database'deki kaydını, sonra hesabı sil. Oyun içindeki "Hesabı sil" bunu kendisi yapar.
6. 30 gün içinde oyuncuya sonucu yaz.

Yayından önce bir test cihazının koduyla bu adımları bir kez dene.

## Dayanak ve kesinlik

- Unity satırları [Unity IAP 5.4 ve sonrası için Play beyanından](https://docs.unity.com/en-us/iap/privacy-and-consent/google-play-data-safety). Oyun 5.4.4 kullanıyor.
- Firebase satırları [Firebase](https://firebase.google.com/docs/android/play-data-disclosure) ve [Analytics](https://support.google.com/analytics/answer/11582702?hl=en) açıklamalarından ve oyunun olay listesinden.
- **AppLovin satırları çıkarım.** AppLovin'in Play formu için hazır bir tablosunu bulamadım; [gizlilik politikasındaki](https://legal.applovin.com/privacy/) veri listesini Play'in türlerine eşledim. Formu göndermeden önce AppLovin panelinden veya desteğinden teyit et.
- Tanımlar: [Google Veri güvenliği](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en)

## Politikayla birlikte tutması gereken ayarlar

- Google Analytics → Veri saklama: 14 ay.
- BigQuery bağlanırsa tablolara 14 aylık silinme süresi. Orada kendiliğinden silinmez.
- Google Signals ve Google Ads bağlantısı kapalı kalsın; açılırsa yeni veri türleri eklenir.
