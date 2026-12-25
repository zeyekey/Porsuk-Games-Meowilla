# Kurulum sırası

Kaynaklar 22 Aralık 2026'da okundu. Console ekranlarının yeri değişmiş olabilir.

## 1. Geliştirici hesabı

- **Kişisel hesap:** yasal ad, ülke ve geliştirici e-postası Play'de görünür. Oyunda satış olduğu için **tam adres de görünür**. [Google](https://support.google.com/googleplay/android-developer/answer/13628312?hl=en-GB)
- **Kurumsal hesap:** şirket adı, adres, telefon, e-posta ve D-U-N-S numarası görünür. D-U-N-S ücretsizdir, çıkması 30 günü bulabilir.
- **Tacir beyanı:** reklam ve satış geliri olduğu için "trader" (tacir) seçeneği uygun görünüyor. Yeni hesaplarda açılışta, eskilerde 1 Şubat 2027'ye kadar istenir. 1 Mart 2027'den sonra bireysel tacirin telefonu ve adresi herkese görünür. AB/AEA ve Birleşik Krallık'ta dağıtım yoksa "tacir değil" seçilebilir. [Google](https://support.google.com/googleplay/android-developer/answer/17594752?hl=en)

## 2. Politika sayfası

1. [Meowilla deposundaki](https://github.com/zeyekey/Meowilla) sayfalarda e-posta, yasal ad ve adresi doldur.
2. O depoda GitHub Pages'i aç.
3. Açılan politika adresini üç yere gir: Play Console, AppLovin/AdMob rıza formu ve oyundaki `SdkSettings` (`privacyPolicyUrl`). Veri talebi sayfasını da `dataExportRequestUrl` ve `dataErasureRequestUrl` alanlarına gir.

Play, politikanın herkese açık, giriş istemeyen, ülkeye göre kapatılmayan bir web sayfası olmasını ister; PDF kabul etmez. Bağlantı oyunun içinde de bulunmalı. [Google](https://support.google.com/googleplay/android-developer/answer/10144311?hl=en)

**Reklam için `app-ads.txt`:** bu dosya web sitesinin kökünde durmalı (`site.com/app-ads.txt`). GitHub Pages'in proje adresi (`…github.io/Meowilla/`) kök sayılmaz; kendi alan adın gerekir ya da `zeyekey.github.io` adında ayrı bir depo. [Google](https://support.google.com/admob/answer/9363762?hl=en)

## 3. Uygulamayı oluştur

| Alan | Yanıt |
| --- | --- |
| Uygulama adı | [Mağaza girişi](04-magaza-girisi.md) sayfasındaki ad |
| Paket adı | `com.porsukgames.meowilla` (sonradan değiştirilemez) |
| Varsayılan dil | İngilizce (en-US); diğer diller mağaza girişinden eklenir |
| Uygulama / oyun | Oyun |
| Ücretsiz / ücretli | Ücretsiz |
| İletişim e-postası | porsukgamesofficial@gmail.com |

## 4. İlk sürüm

- İmzalı AAB. Hedef API 36 zorunlu; proje 36'ya ayarlı. [Google](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en)
- Önce dahili test kanalına yükle. Ürünler ve lisans anahtarı bundan sonra açılır. Ürün listesi ve gelir ayarları özel `catblocksjam` deposunda, `Docs/launch/PLAY_GELIR_KURULUMU.md` dosyasında.

## 5. Beyanlar

[Uygulama içeriği](02-uygulama-icerigi.md) ve [Veri güvenliği](03-veri-guvenligi.md) yanıtlarını gir.

## 6. Kapalı test

13 Kasım 2023'ten sonra açılan **kişisel** hesaplarda üretime çıkmadan önce en az 12 kişi, 14 gün kesintisiz kapalı testte kalmalı. Ardından üretim erişimi başvurusu yapılır; inceleme genelde 7 gün veya daha az sürer. Başvuruda testçileri nasıl bulduğun, geri bildirimleri ve bunlara göre ne değiştirdiğin sorulur. Test boyunca not tut. [Google](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en)

## 7. Ülkeler

Öneri: ilk açılış **Türkiye, Kanada, Avustralya**.

| Ülke | Neden bekliyor |
| --- | --- |
| Japonya | Satıcının adı, adresi ve telefonu gösterilmeli; Google'a tahsilat yetkisi verilmeli, süresi kaçarsa **bütün ülkelerdeki ödemeler durur**. Oyunda Japonca da yok. [Google](https://support.google.com/paymentscenter/answer/17595997?hl=en) |
| Brezilya | Oyuna 18 yaş altı erişebilecekse Google'ın yaş bilgisi arayüzü (Play Age Signals) gerekiyor, oyunda yok. [Google](https://support.google.com/googleplay/android-developer/answer/6223646?hl=en) |
| Güney Kore | Satış için işletme kaydı ve e-ticaret izin numarası isteniyor. [Google](https://support.google.com/googleplay/android-developer/answer/6223646?hl=en) |
| Vietnam | Çevrim içi oyunlarda lisans kuralı var; bu oyunu kapsayıp kapsamadığı belirsiz. |
| ABD | Teksas'ta şimdi, Kaliforniya'da Ocak 2027'den itibaren yaş bilgisi kuralları var. [Google](https://developer.android.com/distribute/age-appropriate-experiences/regional-protections) |
| AB ve Birleşik Krallık | Reklam rıza formu cihazda denenmeli; AB temsilcisi gerekip gerekmediği avukata sorulmalı. |

Türkiye'de oyun platformlarına yaş derecelendirmesi zorunluluğu getiren 7578 sayılı Kanun'un ilgili maddesi 1 Kasım 2026'da yürürlüğe girdi. Yükümlülük esas olarak mağazada, ama derecelendirme anketi doldurulmamış oyun sunulamaz. [Hukuki özet](https://alpkemalgozel.av.tr/steam-kapanacak-mi-oyun-platformlarina-ne-olacak/)

## 8. Avukata sorulacaklar

- Politika metni, hukuki sebepler ve yurt dışına aktarım (KVKK madde 9) yöntemi.
- VERBİS kaydı. Genel kuralda 50'den az çalışanı **ve** 100 milyon TL'den düşük bilançosu olanlar muaf. [Özet](https://www.erdem-erdem.av.tr/bilgi-bankasi/verbis-kayit-yukumlulugune-iliskin-istisna-kriteri-degistirildi)
- 13-17 yaş arası oyuncularda izin sorusunun yeterli olup olmadığı.
