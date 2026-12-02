# Mobil uygulama yayınlama rehberi

App Store ve Google Play'e uygulama gönderirken işe yarayan pratikler. Hepsi gerçek mağaza incelemelerinden ve yükleme hatalarından çıkarıldı; amaç aynı yerlere takılmadan ilk seferde onay almak.

Üç bölüm var: tercih ettiğim araçlar, mağazalara göre iyi pratikler ve gönderim öncesi kontrol listesi.

Notlar Aralık 2026 tarihli. Mağaza kuralları ve Expo sık değişiyor; bir kuralı uygulamadan önce güncel belgeye bak.

## 1. Tercih ettiğim araçlar

Tek başına geliştiren biri için ölçüt: tek kod tabanı, az sunucu, az bakım.

### Çatı

| Konu | Tercih | Neden |
|---|---|---|
| Çatı | **Expo + React Native**, TypeScript | iOS ve Android tek koddan çıkıyor; bir platformdan diğerine uyarlama günler sürüyor. |
| Gezinme | **Expo Router** | Ekranlar `app/` klasöründeki dosyalardan oluşuyor; ayrıca rota tanımı yazılmıyor. |
| Yerel projeler | **Continuous Native Generation** (`expo prebuild`) | `ios/` ve `android/` klasörleri `app.json`'dan üretiliyor, elle düzenlenmiyor. Yerel ayar gerekiyorsa küçük bir "config plugin" yazılıyor. |
| Geliştirme derlemesi | `expo-dev-client` | Reklam, satın alma gibi yerel kod içeren kütüphaneler Expo Go'da çalışmıyor. |
| Paket kurulumu | `npx expo install <paket>` | Expo sürümüyle uyumlu paket sürümünü kendisi seçiyor. |

### Oyun ve arayüz

| Konu | Tercih |
|---|---|
| Çizim | `@shopify/react-native-skia` (oyun sahnesi, efektler) |
| Animasyon ve dokunma | `react-native-reanimated`, `react-native-gesture-handler` |
| Durum yönetimi | `zustand` |
| Cihazda saklama | `react-native-mmkv` (basit işler için AsyncStorage), hassas veri için `expo-secure-store` |
| Ses ve titreşim | `expo-audio`, `expo-haptics`; sesli okuma için `expo-speech` |
| Dil | `expo-localization` ve kendi JSON dosyaların. Uygulamayı baştan en az iki dilli kur. |
| Yazı tipleri ve ikonlar | `@expo-google-fonts/*`; iOS'ta SF Symbols, Android'de Material Symbols |

### Gelir ve mağaza servisleri

| Konu | Tercih |
|---|---|
| Reklam | `react-native-google-mobile-ads` (AdMob): bölüm arası ve ödüllü reklam |
| Satın alma | `expo-iap` (iOS'ta StoreKit, Android'de Play Billing) |
| İzleme izni (iOS) | `expo-tracking-transparency` |
| Puan isteme | `expo-store-review` |
| Liderlik tablosu, başarım | iOS'ta Game Center, Android'de Play Games Services (küçük bir yerel modülle) |
| Bulut yedeği | iOS'ta iCloud anahtar-değer deposu, Android'de Play Games kayıtlı oyunlar |

### Sunucu

Mümkünse sunucu kurma: hesap yok, ilerleme cihazda, uygulama internetsiz çalışıyor. Bu hem bakımı hem de mağaza incelemesini çok kolaylaştırıyor (hesap silme, veri saklama, demo hesabı gibi konular hiç açılmıyor).

Sunucu gerekiyorsa **Supabase**: giriş, veritabanı, dosya saklama ve sunucu fonksiyonları tek yerde.

### Derleme, yayın ve kalite

| Konu | Tercih |
|---|---|
| iOS derleme | Kendi Mac'inde `xcodebuild` ile arşiv, yükleme Transporter ile. EAS Build de iyi bir seçenek; Mac'in yoksa tek yol o. |
| Android derleme | `./gradlew :app:bundleRelease`, Play App Signing ve ayrı bir yükleme anahtarı |
| Mağaza metinleri ve görselleri | Depoda Markdown dosyası olarak; ekran görüntüleri betikle üretiliyor. App Store Connect için `asc` komut satırı aracı, Play için Android Publisher API. |
| Kod kalitesi | `npx tsc --noEmit`, `npx expo lint`, uygulama mantığı için `jest` |
| Web sayfaları | Gizlilik, destek ve tanıtım sayfaları depodaki `docs/` klasöründe, GitHub Pages ve kendi alan adınla yayında |
| Yapay zekâ yardımcısı | VS Code içinde Claude Code. Depoya bir `AGENTS.md` koyup kuralları (Expo belgelerine bak, lint ve typecheck çalıştır) oraya yaz. |

## 2. App Store için iyi pratikler

### Ret sebebi olan konular

| Kural | Yapılacak | Neden |
|---|---|---|
| **2.5.4** Arka plan sesi | Arka planda ses çalmıyorsan `Info.plist` içinde `UIBackgroundModes: audio` olmasın. `expo-audio` eklentisinde `enableBackgroundPlayback: false` ayarla ve her `prebuild` sonrası `Info.plist`'e bak. | Ses eklentileri bu ayarı varsayılan olarak ekliyor; sen eklemesen de ret geliyor. |
| **1.3** Çocuk kategorisi | Reklamlı ya da satın almalı uygulamayı çocuk kategorisine koyma. Koyacaksan: üçüncü taraf analiz ve reklam olmasın, bütün dış bağlantılar, ayarlar ve satın alma bir ebeveyn kapısının arkasında olsun (örneğin 2 saniye basılı tutma ve rastgele işlem sorusu). | Apple bu kategoride analiz, reklam, veri paylaşımı ve veri toplama hakkında dört soru soruyor; kapısız tek bir dış bağlantı bile ret sebebi. |
| **2.1** Bilgi talebi | İnceleme notunda şu yedi başlığı baştan yanıtla: gerçek cihazda ekran kaydı, denenen cihazlar ve işletim sistemi sürümleri, uygulamanın ne olduğu ve kime hitap ettiği, nasıl kullanıldığı, dış servisler, bölgeye göre fark, içerik hakları. | Yanıtlar notta yoksa Apple incelemeyi durdurup bunları soruyor; günler kaybediliyor. |
| **2.3.8** Ad uyuşmazlığı | Cihazda ikonun altında yazan ad, mağaza adının baş kısmı olsun (mağazada "Ad: Açıklayıcı Ek", cihazda "Ad"). | İki ad birbirine benzemiyorsa ret geliyor. |
| **5.1.1** İzin metinleri | Yalnızca gerçekten kullandığın izinlerin metni bulunsun; metin amaca özel ve her dilde olsun. Eklentilerin kendiliğinden eklediği mikrofon, Face ID gibi metinleri kapat. | Kullanılmayan ya da genel yazılmış izin metni, Apple'ın sık görülen sorunlar listesinde. |
| **2.3.3** Ekran görüntüleri | Ekran görüntüleri çalışan uygulamadan alınsın; yalnızca başlık görseli ya da açılış ekranı olmasın, fiyat içermesin. | Uygulamayı kullanım hâlinde göstermeyen görseller ret sebebi. |

### Yüklemede takılmamak için

| Konu | Yapılacak |
|---|---|
| Uygulama adı | Adı kod yazmadan önce App Store Connect'te dene. Ad alınmışsa açıklayıcı bir ek koy. Her dildeki ad ayrı ayrı benzersiz olmalı. |
| Eksik izin metni (ITMS-90683) | Bazı kütüphaneler kullanmadığın bir arayüzü (örneğin mikrofon) bağlıyor ve yükleme o iznin metnini istiyor. Eklentide kapatabiliyorsan kapat; kapatamıyorsan metni ekle ve inceleme notuna iznin hiç kullanılmadığını yaz. |
| İmza yetkileri (409, "Invalid Code Signing Entitlements") | Eklentilerin eklediği, kullanmadığın yetkileri (örneğin boş CloudKit tanımı) küçük bir config plugin ile sil. Yüklemeden önce `codesign -d --entitlements -` çıktısına bak. |
| Şifreleme sorusu ("Missing Compliance") | Özel şifreleme kullanmıyorsan `app.json`'a `ITSAppUsesNonExemptEncryption: false` koy; soru bir daha çıkmaz. |
| İnceleme notu sınırı | Not en fazla 4000 karakter. Depoda tut, uzunluğunu betikle kontrol et. |

### Bilinmesi iyi olanlar

- **Satın alma test sürümünde çalışmıyorsa** çoğu zaman kod değil hesap eksiktir: Paid Apps sözleşmesi, vergi formu ve banka bilgisi "Active" olmalı; ürün de "Ready to Submit" durumunda olmalı (fiyat, her dilde ad ve açıklama, inceleme ekran görüntüsü).
- **İlk satın alma ürünü, uygulamanın sürümüyle birlikte** incelemeye gönderilir; sürüm sayfasında ayrıca eklemek gerekiyor.
- **Yeni AdMob reklam birimleri, uygulama mağazada yayınlanana kadar reklam vermiyor.** İnceleyen kişi reklam görmeyecek. Bu ret sebebi değil; ret sebebi olabilecek şey, reklam gelmeyince düğmenin tepkisiz kalması. Reklam yoksa düğmeyi gizle ya da "şu an reklam yok" de, uygulamayı reklama bağlı bekletme. Durumu inceleme notuna da yaz.
- **Gizlilik beyanı (App Privacy) gerçeği yansıtmalı.** Reklam SDK'sı varsa "Data Not Collected" seçilemez; Google'ın AdMob için yayımladığı listeye göre doldur.
- **Apple iPad'de de inceliyor.** Uygulama iPad'de açılıyorsa Release derlemesini iPad'de de dene.
- **TestFlight:** kendi ekibindeki (iç) testçiler incelemesiz alır. Dış testçiler için kısa bir beta incelemesi var; yeni sürüm numarasının ilk derlemesi yaklaşık bir gün, sonrakiler dakikalar sürüyor.
- **Ön sipariş:** onaylanan uygulamayı ileri bir tarihe ön siparişe açabiliyorsun. O tarihten önce yeni bir sürüm onaylanırsa ön sipariş verenler doğrudan yeni sürümü indiriyor.
- **Yayına hazır görün:** uygulamada "yakında" yazan boş ekran ya da geliştirici menüsü kalmasın; gizlilik politikasına uygulamanın içinden de ulaşılabilsin.

### İnceleme notu şablonu

İngilizce yaz ve şu başlıkları kullan:

1. Bu sürümde ne değişti (güncellemeyse).
2. Uygulama nedir, kimin için.
3. Hesap gerekiyor mu (gerekmiyorsa açıkça "no account, no login"; gerekiyorsa demo hesabı).
4. Adım adım nasıl kullanılır; satın almaya nereden ulaşılır, "geri yükle" nerede.
5. Denenen cihazlar ve işletim sistemi sürümleri.
6. Dış servisler (AdMob, StoreKit) ve olmayanlar (analiz, sunucu, hesap).
7. İstenen her izin ve neden istendiği; istenmeyenler.
8. Reklamların ne zaman çıktığı ve şu an neden görünmeyebileceği.
9. Bölge farkı var mı, içerik hakları kimde.

## 3. Google Play için iyi pratikler

Bu bölüm kurulum ve kapalı test sürecine dayanıyor; üretim incelemesinden çıkan dersleri henüz içermiyor.

| Konu | Yapılacak | Neden |
|---|---|---|
| Kişisel hesap kuralı | Testçileri erkenden topla ve iki haftayı takvime baştan koy. | Yeni kişisel geliştirici hesabı, uygulamayı herkese açmadan önce en az 12 testçiyle 14 gün kapalı test yapmak zorunda. |
| Beyanlar | Play Console'da "App content" altındaki bütün beyanları doldur: reklam kimliği, veri güvenliği, içerik derecelendirmesi, hedef kitle, reklam. Reklam kimliği beyanı ile veri güvenliği formu tutarlı olsun. | AdMob pakete reklam kimliği iznini kendisi ekliyor; beyan eksikse sürüm incelemeye gönderilemiyor ("Incomplete advertising ID declaration"). |
| Sürüm numaraları | Her yüklemede `versionCode` artır. Görünen sürüm adı serbest; iki platformda aynı adı kullan. | Aynı `versionCode` ikinci kez yüklenemiyor, başka bir test kanalına bile. |
| Release derlemesi | Mağazaya gidecek derlemeyi Release olarak gerçek cihazda dene. Gerekirse kod küçültücü (R8) için "keep" kuralı ekle. | Debug'da sorunsuz çalışan uygulama Release'de açılışta çökebiliyor: R8, bir SDK'nın kullandığı sınıfı silebiliyor. Release'e özgü lint hataları da derlemeyi durduruyor. |
| Test satın almaları | Testçileri Play Console'da "License testing" listesine ekle. Satın alma penceresinde "Test card" yazmıyorsa onaylama. | Test kanalında olmak satın almayı ücretsiz yapmıyor; gerçek karttan para çekilir. |
| Test sürümünde reklam | Test derlemelerinde Google'ın test reklam birimlerini kullan ya da testçi cihazlarını AdMob'da test cihazı olarak kaydet. | Testçilerin gerçek reklam izlemesi, uygulama mağazada yokken gelir oluşturur; geçersiz trafik hesabın kapanmasına yol açabilir. |
| Kimlikler | Paket adını ve ürün kimliklerini baştan küçük harfle, iki mağazada da çalışacak biçimde seç. | Paket adı ilk yüklemeden sonra değiştirilemiyor; ürün kimliklerinde büyük harf kabul edilmiyor. |
| Play Games | Yapılandırmayı "yayınla" ve kullanıyorsan kayıtlı oyunları aç. | Taslak hâldeyken giriş çalışıyor ama liderlik tablosu açılmıyor, bulut yedeği takılıyor. |
| Cihaz çeşitliliği | Düşük ve orta sınıf Android cihazlarda dene; gerekirse cihaza göre açılan hafif bir grafik modu ekle. | Üst sınıf telefonda akıcı olan ekran orta sınıfta takılabiliyor. |
| Console uyarıları | "Deprecated APIs for edge-to-edge" ve "Remove orientation restrictions" uyarılarını oku ama panik yapma. | İkisi de engelleyici değil, öneri. İlki çoğunlukla kütüphanelerden geliyor ve Expo sürümü yükseldikçe azalıyor. İkincisinde oyun olarak işaretlenen uygulamalar Android 16'daki zorunlu döndürmenin dışında. |

## 4. İki mağaza için ortak hazırlık

- **Web sayfaları:** gizlilik politikası, destek ve tanıtım sayfası, her dilde. İki mağaza da adres istiyor.
- **`app-ads.txt`:** AdMob bunu, mağaza kaydındaki web sitesinin kök adresinde arıyor (`alanadin.com/app-ads.txt`).
- **Hesap işleri kod kadar zaman alıyor:** Apple'da sözleşme, vergi ve banka; Play'de kimlik doğrulama, ödeme profili ve testçi kuralı. İlk uygulamada bunlara günler ayır.
- **Mağaza metinlerini depoda tut:** ad, alt başlık, açıklama, anahtar kelimeler, inceleme notu, gizlilik yanıtları. Bir sonraki sürümde ve bir sonraki uygulamada kopyalayıp uyarlarsın.
- **Gizli anahtarlar depoya girmesin:** imza anahtarı, servis hesabı dosyası, API anahtarları ev dizininde dursun.

## 5. Gönderim öncesi kontrol listesi

**Her iki mağaza**
- [ ] Release derlemesi gerçek cihazda denendi (telefon ve tablet).
- [ ] Reklam gelmediğinde ve satın alma ürünü yüklenemediğinde uygulama takılmıyor, anlaşılır mesaj veriyor.
- [ ] "Satın alımları geri yükle" düğmesi var ve çalışıyor.
- [ ] Gizlilik politikası adresi açılıyor; uygulamanın içinden de ulaşılıyor.
- [ ] Gizlilik ve veri beyanları kullanılan SDK'larla uyuşuyor.
- [ ] Sürüm ve derleme numarası artırıldı.

**App Store**
- [ ] `Info.plist` içinde `UIBackgroundModes` yok (arka planda ses çalmıyorsan). Her `prebuild` sonrası yeniden bak.
- [ ] Yalnızca gerçekten kullanılan izinlerin metni var; metinler amaca özel ve her dilde.
- [ ] Cihazdaki ad, mağaza adının başıyla aynı.
- [ ] Çocuk kategorisi bilinçli seçildi ya da seçilmedi.
- [ ] İnceleme notu yedi başlığı yanıtlıyor ve 4000 karakterin altında.
- [ ] Satın alma ürünleri "Ready to Submit" ve sürüme eklendi.
- [ ] Ekran görüntüleri çalışan uygulamadan; fiyat içermiyor.

**Google Play**
- [ ] "App content" altındaki bütün beyanlar dolu.
- [ ] Kişisel hesapsa 12 testçi ve 14 günlük kapalı test tamamlandı.
- [ ] Testçiler "License testing" listesinde.
- [ ] Test derlemeleri gerçek reklam göstermiyor.
- [ ] Play Games yapılandırması yayınlandı (kullanıyorsan).
