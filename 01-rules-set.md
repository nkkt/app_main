# Rules Set: Solo + Yapay Zekâ ile Mobil Oyun ve Uygulama

> **Nereye konur:** Bu dosyanın tamamı proje kökünde `AGENTS.md` olarak durur. Claude Code için aynı içeriği `CLAUDE.md` olarak kopyala (ya da `CLAUDE.md` içine tek satır: `@AGENTS.md`). Cursor, `AGENTS.md` ve `CLAUDE.md` dosyalarını kökte otomatik okur; ayrıca `.cursor/rules/` altına bölümleri `.mdc` olarak bölebilirsin (en altta örnek var).
>
> Tarih: Aralık 2026. Expo SDK 58 / React Native 0.88 dönemi. Mağaza kuralları sık değişir; bir kuralı uygulamadan önce güncel belgeye bak.

---

## 0. Ortam gerçekleri (ajan bunları asla unutmasın)

- Geliştirici **Windows** kullanıyor. **Mac yok.** Test cihazı: **gerçek iPhone** + Android emülatörü/telefon.
- iOS derlemesi **yalnızca EAS Build** (bulut) ile yapılır. `xcodebuild`, `pod install`, `codesign`, Xcode, iOS Simulator **önerme**.
- `ios/` ve `android/` klasörleri **elle düzenlenmez**, depoya da girmez (`.gitignore`). Her yerel ayar `app.config.ts` + config plugin ile yapılır (Continuous Native Generation).
- Günlük geliştirme **development build** (`expo-dev-client`) üzerinde yapılır; Expo Go'ya güvenme (AdMob, IAP, MMKV gibi yerel modüller orada çalışmaz).
- Komutlar PowerShell uyumlu yazılır (`&&` yerine ayrı satır, yol ayırıcı farkına dikkat).

## 1. Ürün kapsamı ve seçim kuralları

### Yapılan işler
- Basit oyunlar: hyper-casual, hybrid-casual, bulmaca, idle, arcade, kısa simülasyon.
- Normal kullanıcıya hitap eden, güncel bir konu ya da teknoloji etrafında kurulmuş tüketici uygulamaları.
- Hedef pazar: Türkiye + küresel mağazalar, aynı anda.

### Yapılmayan işler (ajan bu yönde öneri getirmez)
- GTA/PUBG ölçeğinde ya da sürekli çevrimiçi sunucu maliyeti olan oyunlar (gerçek zamanlı çok oyunculu, MMO).
- Bankacılık, fintech hesap yönetimi, kurumsal yazılım.
- ChatGPT, Gemini, Muse gibi genel asistanların kopyası.
- Lisanslı kısa dizi / içerik stüdyosu modeli.

### Fikir seçerken sıralama ölçütleri
1. Yükseliş hızı (son gün/haftadaki ivme)
2. Rekabet yoğunluğu (düşük olan önde)
3. Solo + yapay zekâ ile yapılabilirlik ve süre (hedef: ilk sürüm 1–3 hafta)
4. Sunucu maliyeti (sıfıra yakın olan önde)
5. Organik / viral potansiyel (paylaşılabilir sonuç kartı, TikTok'a uygun an)
6. Gelir modeli (reklam, IAP, ön ödeme, abonelik)
7. Takvim penceresi (sezon, etkinlik, yeni işletim sistemi özelliği)

**Kural:** Listenin zirvesinde durmak tek başına öncelik vermez. Aranan şey *erken sinyal*: ani sıralama sıçraması, birden fazla ülkede aynı anda tırmanış, hızla biriken değerlendirme, küçük geliştiricinin birden fazla ülkede top 10'a girmesi, çok yeni bir oyunun ülke listesinde belirgin yükselişi.

**Kaynak kuralı:** Kaynağı gösterilmeyen indirme, ciro veya izlenme sayısı yazılmaz. Yapım süresi ve mağaza inceleme tamponu (10–14 gün) planlama tahminidir, resmi SLA değildir; öyle etiketlenir.

## 2. Mimari kuralları

- **Sunucu yok varsayılandır.** Hesap yok, ilerleme cihazda, uygulama internetsiz çalışır. Sunucu ancak özellik onu zorunlu kılıyorsa eklenir → Supabase.
- Hesap eklenirse: uygulama içinden **hesap silme** zorunlu; iOS'ta üçüncü taraf girişi varsa **Sign in with Apple** zorunlu; inceleme için demo hesabı hazırlanır.
- TypeScript `strict: true`. `any` yasak; gerekiyorsa `unknown` + daraltma.
- Klasör düzeni:
  ```
  app/                 # Expo Router ekranları (yalnızca ekran, iş mantığı yok)
  src/features/<ad>/   # özellik bazlı: components, hooks, store, logic
  src/game/            # oyun döngüsü, fizik, sahne (UI'dan bağımsız saf TS)
  src/ui/              # tasarım sistemi: tokens, Card, Button, Chart sarmalayıcıları
  src/services/        # ads, iap, storage, review, haptics sarmalayıcıları
  src/i18n/            # tr.json, en.json (+ diğer diller)
  store/               # mağaza metinleri, inceleme notu, gizlilik yanıtları (Markdown)
  docs/                # gizlilik, destek, tanıtım sayfaları + app-ads.txt (GitHub Pages)
  ```
- Oyun mantığı (skor, seviye, zorluk eğrisi, ekonomi) **saf fonksiyon** olarak `src/game/` veya `src/features/*/logic.ts` içinde yazılır ve `jest` ile test edilir.
- Üçüncü taraf SDK'lara doğrudan ekrandan erişilmez; `src/services/` içindeki sarmalayıcı üzerinden çağrılır (reklam gelmezse, IAP yüklenemezse davranış tek yerde yönetilir).
- Paket kurulumu her zaman `npx expo install <paket>`. `npm install` ile Expo modülü kurma.
- Yeni bir kütüphane eklemeden önce: Expo SDK 58 ve New Architecture desteğini kontrol et; desteklemiyorsa önerme.

## 3. Görsel kalite kuralları (kartlar, grafikler, ekranlar)

Hedef: ilk bakışta "profesyonel stüdyo işi" hissi. Sıradan, şablon görünümlü arayüz kabul edilmez.

- **Tek kaynak tasarım token'ları:** renk, boşluk (4'ün katları), köşe yarıçapı, gölge, tipografi ölçeği `src/ui/tokens.ts` içinde. Ekranlarda sabit renk/hex/px yazılmaz.
- **Açık ve koyu tema** baştan desteklenir; her yeni bileşen iki temada kontrol edilir.
- **Kartlar:** tutarlı yarıçap, yumuşak katmanlı gölge, ince kenarlık, gerektiğinde gradyan (`expo-linear-gradient`) ve bulanık cam (`expo-blur`; iOS 26+ için `expo-glass-effect`). Basınca hafif ölçek + haptik.
- **Grafikler:** `victory-native` (Skia tabanlı). Kurallar: eksen çizgileri silik, ızgara minimum, veri rengi tema token'ından, dokununca değer baloncuğu (`useChartPressState`), giriş animasyonu 300–600 ms. Pasta grafiği yalnızca ≤5 dilimde; aksi hâlde çubuk.
- **Animasyon:** yalnızca `react-native-reanimated` (UI thread). `Animated` (eski API) kullanılmaz. Süreler: mikro etkileşim 120–200 ms, ekran geçişi 250–350 ms, yaylı (spring) hareket tercih edilir.
- **Tipografi:** en fazla 2 yazı ailesi; başlıklar için karakterli bir font, gövde için okunaklı bir font (`@expo-google-fonts/*`). Rakam gösteren yerlerde tabular rakam.
- **İkonlar:** iOS'ta SF Symbols, Android'de Material Symbols; emoji ikon yerine kullanılmaz.
- **Paylaşım kartı:** her oyunda ve uygun her uygulamada skor/sonuç için paylaşılabilir görsel kart (`react-native-view-shot` + `expo-sharing`); kartın altında uygulama adı ve küçük logo. Bu, organik büyümenin ana aracıdır.
- **Boş, yükleniyor ve hata durumları** her ekranda tasarlanır (iskelet yükleme, açıklayıcı boş durum, tekrar dene düğmesi).
- **Erişilebilirlik:** dokunma alanı ≥ 44×44 pt, kontrast WCAG AA, `accessibilityLabel` zorunlu, Dynamic Type'ta taşma yok.
- Küçük ekran (iPhone SE boyutu), büyük ekran ve **iPad** düzeni bozulmamalı (Apple iPad'de de inceler).

## 4. Oyun kuralları

- Çizim `@shopify/react-native-skia`, döngü `useFrameCallback` (Reanimated) ile; oyun durumu shared value'larda, React state'te değil.
- 60 fps hedefi; orta sınıf Android'de takılıyorsa otomatik açılan **hafif grafik modu** (parçacık sayısı, gölge, bulanıklık azaltılır).
- İlk 10 saniyede oynanış başlar; öğretici metin değil, oynayarak öğretme.
- Ses ve titreşim ayarı ilk ekrandan kapatılabilir.
- Şans tabanlı ödül (loot box) varsa oranlar oyun içinde gösterilir.
- Oyun olarak işaretlenen Android uygulamaları sabit yön kullanabilir; yine de gerekmedikçe yön kilitleme.

## 5. Gelir kuralları

- Reklam: `react-native-google-mobile-ads`. Yalnızca **bölüm arası** ve **ödüllü** reklam; banner varsayılan değildir. Oyunun ilk 2–3 dakikasında geçiş reklamı yok.
- Test derlemelerinde **her zaman Google'ın test reklam birimleri** kullanılır; gerçek birim yalnızca `production` profilinde.
- Reklam gelmezse düğme gizlenir veya "şu an reklam yok" yazar; uygulama asla reklam bekleyerek takılmaz.
- IAP: `expo-iap`. Her IAP'li uygulamada **"Satın alımları geri yükle"** düğmesi zorunlu.
- Ürün kimlikleri ve paket adı küçük harf, iki mağazada aynı: `com.marka.uygulama`, `com.marka.uygulama.remove_ads`.
- Dijital içerik satışı yalnızca mağaza ödeme sistemiyle.
- iOS'ta kişiselleştirilmiş reklam için `expo-tracking-transparency` izni, ilk anlamlı etkileşimden sonra istenir (açılışta değil).

## 6. App Store kuralları (ret sebebi olanlar)

| Kural | Yapılacak |
|---|---|
| 2.5.4 Arka plan sesi | Arka planda ses yoksa `UIBackgroundModes` olmaz. `expo-audio` eklentisinde `enableBackgroundPlayback: false`. Her yapılandırma değişikliğinden sonra `npx expo config --type introspect` çıktısında kontrol et. |
| 1.3 Çocuk kategorisi | Reklamlı/IAP'li uygulama çocuk kategorisine konmaz. Konacaksa üçüncü taraf analiz ve reklam yok; dış bağlantı, ayar ve satın alma ebeveyn kapısının arkasında. |
| 2.1 Bilgi talebi | İnceleme notu 9 başlıklı şablonla, İngilizce, 4000 karakterin altında (`store/review-notes.md`). |
| 2.3.8 Ad uyuşmazlığı | Cihazdaki ad = mağaza adının baş kısmı ("Ad: Açıklayıcı Ek" → cihazda "Ad"). |
| 5.1.1 İzin metinleri | Yalnızca kullanılan izinlerin metni, amaca özel, her dilde. Eklentilerin otomatik eklediği mikrofon/Face ID metinleri kapatılır. |
| 2.3.3 Ekran görüntüleri | Çalışan uygulamadan; fiyat içermez; yalnızca başlık görseli olmaz. |
| Yayına hazırlık | "Yakında" ekranı, geliştirici menüsü, `console.log` kalmaz; gizlilik politikası uygulama içinden açılır. |

Yükleme hataları için:
- `ITSAppUsesNonExemptEncryption: false` her zaman `app.config.ts` içinde.
- Kullanılmayan yetkiler (boş iCloud/CloudKit, push vb.) config plugin ile silinir; EAS build loglarında "entitlements" bölümü kontrol edilir.
- ITMS-90683 (eksik izin metni): kapatılamıyorsa metin eklenir ve inceleme notuna "bu izin kullanılmıyor" yazılır.

## 7. Google Play kuralları

- Hedef API: yeni uygulama ve güncellemeler **Android 16 (API 36)** veya üstü. Expo SDK 58 varsayılanı yeterli; elle düşürme.
- Yükleme `.aab` (EAS `production` profili).
- Kişisel hesapta yayından önce **12 testçi × 14 gün kapalı test**. Testçi toplama, kod yazılırken başlar.
- "App content" altındaki tüm beyanlar dolu; reklam kimliği beyanı ile veri güvenliği formu tutarlı.
- `versionCode` her yüklemede artar (EAS `autoIncrement` + `appVersionSource: remote`).
- Mağazaya gidecek derleme **Release** olarak gerçek cihazda denenir; R8 bir SDK sınıfını siliyorsa keep kuralı eklenir.
- Testçiler "License testing" listesinde; satın alma penceresinde "Test card" yoksa onaylanmaz.
- Play Games kullanılıyorsa yapılandırma "yayınla"nır.

## 8. Gizlilik ve veri

- App Privacy (Apple) ve Data Safety (Google) **kullanılan SDK'larla birebir** doldurulur. Reklam SDK'sı varsa "Data Not Collected" seçilmez.
- `app-ads.txt` mağaza kaydındaki web sitesinin kökünde.
- Gizli anahtar, imza anahtarı, servis hesabı JSON'u, `.env` depoya girmez. EAS Secrets / ortam değişkenleri kullanılır.

## 9. Yapay zekâ ile çalışma kuralları (Claude + Cursor)

- Her görev öncesi: ilgili Expo dokümanına bak (SDK 58 sürüm sayfası). Hafızadan API yazma; emin değilsen dokümanı oku.
- Büyük değişiklikten önce kısa plan yaz, sonra uygula. Tek seferde tek özellik.
- Her değişiklikten sonra şu üçü çalışır ve temiz geçer:
  ```
  npx tsc --noEmit
  npx expo lint
  npx jest
  ```
- `npx expo-doctor` her paket ekleme/yükseltmeden sonra çalışır.
- Ajan, mağaza metni/inceleme notu/gizlilik yanıtı üretirken `store/` klasörüne yazar; kod içine gömmez.
- Ajan kaynağı olmayan pazar verisi (indirme, ciro, izlenme) uydurmaz.
- Commit mesajı kısa ve İngilizce; her mağaza sürümü bir git etiketi alır (`v1.2.0`).

## 10. Gönderim öncesi kontrol listesi (özet)

**İki mağaza**
- [ ] Release derlemesi gerçek cihazda (iPhone + Android; mümkünse iPad) denendi
- [ ] Reklam/IAP gelmediğinde uygulama takılmıyor, anlaşılır mesaj veriyor
- [ ] "Satın alımları geri yükle" çalışıyor
- [ ] Gizlilik politikası açılıyor, uygulama içinden de ulaşılıyor
- [ ] Gizlilik/veri beyanları SDK'larla uyuşuyor
- [ ] Sürüm ve derleme numarası arttı
- [ ] Açık/koyu tema, küçük/büyük ekran, TR/EN kontrol edildi

**App Store**
- [ ] `UIBackgroundModes` yok (arka plan sesi yoksa)
- [ ] Yalnızca kullanılan izin metinleri, her dilde
- [ ] Cihaz adı = mağaza adının başı
- [ ] Çocuk kategorisi bilinçli seçildi/seçilmedi
- [ ] İnceleme notu 9 başlık, < 4000 karakter
- [ ] IAP ürünleri "Ready to Submit" ve sürüme eklendi
- [ ] Ekran görüntüleri çalışan uygulamadan, fiyatsız

**Google Play**
- [ ] "App content" beyanları tam
- [ ] 12 testçi / 14 gün tamamlandı (kişisel hesap)
- [ ] Testçiler "License testing" listesinde
- [ ] Test derlemeleri gerçek reklam göstermiyor
- [ ] Play Games yapılandırması yayınlandı (kullanılıyorsa)

---

## Ek: Cursor için `.mdc` bölme örneği

Kökteki `AGENTS.md` her zaman yüklenir. Belirli dosyalarda ek kural istersen:

```markdown
<!-- .cursor/rules/ui-quality.mdc -->
---
description: Görsel kalite kuralları - kart, grafik, animasyon
globs: src/ui/**/*.tsx, app/**/*.tsx
alwaysApply: false
---
AGENTS.md içindeki "3. Görsel kalite kuralları" bölümünün aynısı buraya.
```

```markdown
<!-- .cursor/rules/store-release.mdc -->
---
description: Mağaza yayın kuralları - App Store ve Google Play
globs: app.config.ts, eas.json, store/**
alwaysApply: false
---
AGENTS.md içindeki 6, 7, 8 ve 10. bölümlerin aynısı buraya.
```
