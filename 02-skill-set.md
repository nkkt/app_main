# Skill Set: Claude Code + Cursor Ajan Becerileri

> **Nedir:** Her bölüm, ajanın belirli bir işi her seferinde aynı kaliteyle yapması için ayrı bir "skill"dir. Kurallar (`AGENTS.md`) *her zaman* geçerlidir; skill'ler *o iş yapılırken* yüklenir.
>
> **Nereye konur:** Her `## skill:` bölümünü ayrı bir klasöre `SKILL.md` olarak kaydet:
> - Claude Code: `.claude/skills/<ad>/SKILL.md`
> - Cursor: `.cursor/skills/<ad>/SKILL.md` (Cursor `.agents/skills/` klasörünü de okur; iki aracı tek yerden beslemek için orayı kullanabilirsin)
>
> **Expo'nun resmi agent skill'leri:** Expo, bazı modüller için hazır ajan becerileri yayımlıyor (`npx @expo/agent-cli@latest install <skill>`). Varsa onları da kur; aşağıdakilerle çakışmaz.
>
> Kullanım: sohbette "`/new-app` ile Sudoku Daily için proje kur" ya da "`premium-ui` skill'ine göre istatistik ekranını yap" demen yeterli.

---

## skill: idea-scout

````markdown
---
name: idea-scout
description: Solo + yapay zekâ ile hızlı yayınlanabilecek oyun/uygulama fırsatlarını mağaza listelerindeki erken sinyallerden bulur ve puanlar. "fikir ara", "trend raporu", "ne yapsam" isteklerinde kullan.
---

# Fikir taraması

## Kapsam
- Basit oyunlar: hyper-casual, hybrid-casual, bulmaca, idle, arcade, kısa sim.
- Güncel konu/teknoloji etrafında tüketici uygulamaları.
- Türkiye + ABD + çok ülke özetleri birlikte.

## Dışarıda
Sürekli sunuculu kompleks oyunlar (GTA/PUBG ölçeği), bankacılık/kurumsal, genel asistan kopyası (ChatGPT/Muse), lisanslı kısa dizi stüdyosu.

## Kaynaklar (yalnızca bunlar)
App Store ve Google Play kamu listeleri (TR, US, çok ülke), chart takip siteleri, resmi mağaza sayfaları, şirket/resmi kurum duyuruları, Product Hunt, kamuya açık X gönderileri.

## Adımlar
1. Önceki raporu (`research/` altındaki en son tarihli dosya) oku. İçeriğini tekrar yazma; önceki seçimlerin güncel durumunu en fazla 1 satırla ver.
2. Erken sinyal ara (zirvede uzun süredir duranları değil):
   - listede ani sıçrama
   - birden fazla ülkede aynı anda tırmanış
   - hızla biriken değerlendirme sayısı
   - küçük geliştiricinin birden fazla ülkede top 10'a girmesi
   - çok yeni bir oyunun ülke listesinde belirgin yükselişi
3. Her aday için 1–5 puan ver:
   | Ölçüt | Not |
   |---|---|
   | Yükseliş hızı | |
   | Rekabet yoğunluğu (ters) | |
   | Solo+AI yapılabilirlik ve süre | |
   | Sunucu maliyeti (ters) | |
   | Organik/viral potansiyel | |
   | Gelir modeli uyumu | reklam / IAP / ön ödeme / abonelik |
   | Takvim penceresi | |
4. Zirvede olmak tek başına puan kazandırmaz.
5. Her aday için: sinyal (kaynak linkiyle), bizim versiyonumuzun farkı, MVP kapsamı (en fazla 5 madde), tahmini yapım süresi + 10–14 gün mağaza tamponu (planlama tahmini, resmi SLA değil).

## Çıktı
`research/YYYY-MM-DD-fikir-taramasi.md`:
1. Önceki seçimlerin durumu (kısa tablo)
2. Yeni ve değişen sinyaller (raporun ana gövdesi)
3. Puan tablosu
4. İlk 3 öneri ve neden

## Yasaklar
- Kaynağı olmayan indirme, ciro veya TikTok izlenme sayısı yazma.
- Tahmini "veri" gibi sunma; tahminse "tahmin" de.
````

---

## skill: new-app

````markdown
---
name: new-app
description: Sıfırdan yeni bir Expo oyun/uygulama projesi kurar; klasör yapısı, tasarım sistemi, i18n, EAS profilleri ve mağaza klasörleri dahil. "yeni proje", "yeni uygulama kur" isteklerinde kullan.
---

# Yeni proje iskeleti

## Girdi
Uygulama adı, kısa açıklama, tür (oyun/uygulama), paket adı (küçük harf: com.marka.uygulama), gelir modeli.

## Adımlar
1. `npx create-expo-app@latest <klasor> --template default` (Expo SDK 58).
2. Çekirdek paketler: tech-stack.md'deki "kurulum komutları" listesi, `npx expo install` ile.
3. `app.json` → `app.config.ts`'e çevir. Ayarla:
   - `name` (cihaz adı = mağaza adının baş kısmı), `slug`, `scheme`
   - `ios.bundleIdentifier`, `android.package` (aynı, küçük harf)
   - `ios.infoPlist.ITSAppUsesNonExemptEncryption: false`
   - `ios.supportsTablet` bilinçli seç
   - `userInterfaceStyle: "automatic"`
   - yalnızca gerçekten kullanılan izin metinleri, TR + EN
4. Klasör yapısını AGENTS.md §2'ye göre oluştur; `src/ui/tokens.ts`, `src/i18n/{tr,en}.json`, `store/`, `docs/` dahil.
5. `eas.json` oluştur (tech-stack.md'deki şablon): development / preview / production; `appVersionSource: "remote"`, production'da `autoIncrement: true`.
6. `src/services/` altında boş sarmalayıcılar: `ads.ts`, `iap.ts`, `storage.ts`, `review.ts`, `haptics.ts`, `share.ts`.
7. `store/` içine şablon dosyalar: `listing.tr.md`, `listing.en.md`, `review-notes.md`, `privacy-answers.md`, `screenshots-plan.md`.
8. `docs/` içine `privacy.md`, `support.md`, `index.md`, `app-ads.txt`.
9. `AGENTS.md` + `CLAUDE.md` + `.cursor/rules/` ve `.claude/skills/` kopyala.
10. `.gitignore`: `ios/`, `android/`, `.env*`, `*.jks`, `*.p8`, `*.p12`, `google-service-account*.json`.
11. Kontrol: `npx expo-doctor`, `npx tsc --noEmit`, `npx expo lint`.

## Çıktı
Çalışan iskelet + "sıradaki adım: `eas build -p ios --profile development`" notu.
````

---

## skill: premium-ui

````markdown
---
name: premium-ui
description: Profesyonel görünümlü ekran, kart, liste ve bileşen tasarlar. Yeni ekran, kart, onboarding, paywall, ayarlar, sonuç ekranı yapılırken kullan.
---

# Premium arayüz

## Önce
- `src/ui/tokens.ts` oku; yeni renk/ölçü eklemen gerekiyorsa önce token'a ekle.
- Ekranın amacını tek cümleyle yaz; ekranda tek bir ana eylem olsun.

## Kart tarifi
- Yüzey: tema `surface` rengi, yarıçap `radius.lg` (16–20), kenarlık 1px `border.subtle`.
- Gölge: iki katman (yakın + uzak), koyu temada gölge yerine hafif açık kenarlık.
- Vurgu kartı: `expo-linear-gradient` ile 2 renkli, 135° gradyan; üzerinde metin kontrastı ≥ 4.5:1.
- Cam kart: iOS 26+ `expo-glass-effect`, diğerlerinde `expo-blur` + yarı saydam yüzey.
- Etkileşim: basınca `scale 0.97` spring + `Haptics.selectionAsync()`.
- İçerik hiyerarşisi: etiket (küçük, silik) → değer (büyük, tabular rakam) → değişim rozeti (yeşil/kırmızı, ok ikonu).

## Ekran tarifi
- Üstte büyük başlık (iOS large title hissi), altında 16–24 boşluk.
- Liste: `FlashList` (uzun listeler), öğeler arası 12.
- Giriş animasyonu: öğeler 40 ms aralıkla `FadeInDown` (Reanimated layout animation).
- Boş durum: illüstrasyon/Lottie + tek cümle + tek düğme.
- Yükleniyor: iskelet (shimmer), spinner değil.
- Hata: açıklama + "Tekrar dene".

## Paywall / satın alma ekranı
- Fayda listesi (3 madde, ikonlu), fiyat mağazadan çekilir (elle yazılmaz), "Geri yükle" ve gizlilik/şartlar linkleri görünür.
- Kapatma (X) düğmesi gizlenmez, geciktirilmez.

## Bitirmeden önce
- Açık + koyu tema, iPhone SE + Pro Max + iPad, TR + EN uzun metin, Dynamic Type büyük boyut.
- Sabit hex/px kalmadı.
````

---

## skill: charts

````markdown
---
name: charts
description: victory-native (Skia) ile etkileşimli, animasyonlu, profesyonel grafikler yapar. İstatistik, ilerleme, geçmiş, skor grafiği gereken her yerde kullan.
---

# Grafikler

## Seçim
| Veri | Grafik |
|---|---|
| Zaman içinde değişim | Line / Area (gradyan dolgulu) |
| Kategori karşılaştırma | Bar (yuvarlatılmış köşe) |
| Parçanın bütüne oranı (≤5 dilim) | Pie / Donut |
| Tek hedef ilerlemesi | Skia ile dairesel ilerleme halkası |
| Haftalık alışkanlık | Isı haritası (Skia rect ızgara) |
| Kart içi mini trend | Sparkline (eksensiz Line) |

## Kurallar
- Bileşenler `src/ui/charts/` altında sarmalanır: `<TrendCard>`, `<BarStat>`, `<DonutStat>`, `<ProgressRing>`, `<Sparkline>`.
- Renkler token'dan; seri başına en fazla 3 renk.
- Eksen: etiket küçük ve silik, ızgara çizgisi yok ya da çok silik.
- Etkileşim: `useChartPressState` ile dokununca dikey çizgi + değer baloncuğu + `Haptics.selectionAsync()`.
- Animasyon: ilk çizimde 300–600 ms, veri değişince geçişli.
- Font: `useFont` ile tema fontu; yüklenmeden grafik çizme (iskelet göster).
- Boş veri: "Henüz veri yok" kartı, boş eksen değil.
- Sayı biçimi: `Intl.NumberFormat(locale)`; tarih: `Intl.DateTimeFormat(locale)`.

## Bitirmeden önce
Koyu tema, 1 veri noktası, 0 veri noktası, 365 veri noktası durumlarını dene; orta sınıf Android'de akıcılık kontrol.
````

---

## skill: game-loop

````markdown
---
name: game-loop
description: Skia + Reanimated ile 2D casual oyun çekirdeği kurar (döngü, giriş, çarpışma, skor, zorluk eğrisi, oyun sonu). Yeni oyun mekaniği yapılırken kullan.
---

# Oyun döngüsü

## Yapı
- `src/game/engine.ts`: saf TS; `step(state, dt, input) => state`. React'e bağımlı değil, jest ile test edilir.
- `src/game/Scene.tsx`: `<Canvas>` (Skia) + `useFrameCallback` ile her karede `step` çağrılır; durum `useSharedValue` içinde.
- Giriş: `react-native-gesture-handler` (Tap, Pan) → shared value.
- Çarpışma: AABB/daire; karmaşık fizik gerekirse `matter-js`, yine engine katmanında.
- Sabit zaman adımı (ör. 1/60) + birikimli dt; kare düşse de oyun hızı değişmez.

## Oyun hissi (juice)
- Skor artışında sayı "zıplaması", vuruşta ekran sarsıntısı (2–4 px, 120 ms), parçacık patlaması, `Haptics.impactAsync`.
- Ses efektleri `expo-audio`; arka plan sesi kapalı (`enableBackgroundPlayback: false`).

## Döngü tasarımı
- İlk 10 sn'de oynanış; tek dokunuşla başlat.
- Zorluk eğrisi `engine.ts` içinde parametrik (hız, sıklık) ve test edilir.
- Oyun sonu ekranı: skor, en iyi skor, "Tekrar" (büyük), "Paylaş" (sonuç kartı), ödüllü reklamla "devam et" (reklam yoksa gizli).
- Günlük meydan okuma / seri (streak) varsa tarihe göre deterministik seed.

## Performans
- Parçacık havuzu (object pool), karede yeni nesne üretme.
- Hafif grafik modu: düşük FPS algılanırsa efektleri azalt.
- Orta sınıf Android'de release derlemede test et.
````

---

## skill: monetization

````markdown
---
name: monetization
description: AdMob reklamları ve expo-iap satın almalarını kurallara uygun ekler; ATT, test birimleri, geri yükleme ve hata durumları dahil. Reklam/IAP/abonelik eklenirken kullan.
---

# Gelir entegrasyonu

## Reklam (`src/services/ads.ts`)
- `react-native-google-mobile-ads`; config plugin'de iOS ve Android app ID.
- `__DEV__` veya `preview` profilinde `TestIds`; gerçek birim yalnızca `production` (EAS ortam değişkeni ile).
- Tür: bölüm arası (seviye sonu, en fazla 2 dakikada bir, ilk oturumun ilk 2–3 dakikasında yok) + ödüllü (devam, ipucu, 2× ödül).
- Önceden yükle; yüklenmediyse ödüllü düğmeyi gizle. Hiçbir akış reklama bağlı beklemez.
- iOS: `expo-tracking-transparency` ile ATT, ilk anlamlı etkileşimden sonra; reddedilirse kişiselleştirilmemiş reklam.
- AB/Türkiye için Google UMP onay formu (kütüphanenin consent API'si).
- `docs/app-ads.txt` güncel.

## Satın alma (`src/services/iap.ts`)
- `expo-iap`; ürün kimlikleri `com.marka.uygulama.<urun>` küçük harf, iki mağazada aynı.
- Fiyat her zaman mağazadan; yerel biçimli string kullan.
- "Reklamları kaldır" (non-consumable) varsayılan ilk ürün.
- "Geri yükle" ayarlar ekranında ve paywall'da.
- Satın alma durumunu cihazda sakla (MMKV) + açılışta mağazadan doğrula.
- Hata/iptal: kullanıcıya kısa mesaj, sessiz başarısızlık yok.

## Mağaza tarafı hatırlatmaları
- Apple: Paid Apps sözleşmesi, vergi, banka "Active"; ürün "Ready to Submit"; ilk ürün sürümle birlikte incelemeye eklenir.
- Google: testçiler "License testing" listesinde; "Test card" görünmüyorsa onaylama.
- Gizlilik beyanlarını reklam SDK'sına göre güncelle (`privacy-review` skill'i).
````

---

## skill: share-card

````markdown
---
name: share-card
description: Skor, sonuç, istatistik veya kişisel özet için paylaşılabilir, markalı görsel kart üretir. Viral/organik büyüme özelliği eklenirken kullan.
---

# Paylaşım kartı

- Kart bileşeni ekranda görünmeyen bir `View` içinde 1080×1920 (story) ve 1080×1080 (kare) oranlarında çizilir.
- `react-native-view-shot` ile PNG → `expo-sharing` ile paylaşım sayfası.
- İçerik: büyük sonuç (skor/yüzde/rozet), kısa meydan okuma cümlesi ("Sen kaç yaparsın?"), tarih, alt şeritte uygulama adı + logo + mağaza ifadesi.
- Tasarım: tam ekran gradyan, büyük tipografi, kenarlarda güvenli boşluk (story arayüzü üstü/altı kapatır).
- Dil: kullanıcının dilinde.
- Kişisel veri (ad, konum) kullanıcı açıkça eklemedikçe karta girmez.
- Paylaşım sonrası `expo-store-review` isteği için uygun an (en fazla yılda birkaç kez, olumlu bir anın ardından).
````

---

## skill: store-listing

````markdown
---
name: store-listing
description: App Store ve Google Play için ad, alt başlık, açıklama, anahtar kelime, ekran görüntüsü planı ve inceleme notu hazırlar. Yayına hazırlık aşamasında kullan.
---

# Mağaza metinleri

## Dosyalar (`store/`)
- `listing.tr.md`, `listing.en.md`: ad (≤30), alt başlık (≤30), promosyon metni (≤170), açıklama, anahtar kelimeler (iOS, ≤100, virgülle, boşluksuz), Play kısa açıklama (≤80).
- `screenshots-plan.md`: 5–8 ekran, her birinde tek fayda başlığı; görüntüler çalışan uygulamadan, fiyat yok.
- `review-notes.md`: İngilizce, < 4000 karakter, 9 başlık:
  1. Bu sürümde ne değişti
  2. Uygulama nedir, kimin için
  3. Hesap gerekiyor mu ("no account, no login" ya da demo hesabı)
  4. Adım adım kullanım; satın alma ve "Restore" nerede
  5. Denenen cihazlar ve OS sürümleri
  6. Dış servisler (AdMob, StoreKit) ve olmayanlar (analytics, server, account)
  7. İstenen her izin ve nedeni; istenmeyenler
  8. Reklamların ne zaman çıktığı ve yeni reklam birimlerinin yayın öncesi boş dönebileceği
  9. Bölge farkı, içerik hakları

## Kurallar
- Ad, kod yazmadan önce App Store Connect'te denenir; alınmışsa açıklayıcı ek.
- Cihaz adı = mağaza adının baş kısmı.
- Rakip marka adı anahtar kelimede kullanılmaz.
- Uzunlukları betikle kontrol et (`scripts/check-store-text.ts`).
````

---

## skill: privacy-review

````markdown
---
name: privacy-review
description: Kullanılan SDK'lara göre App Privacy, Data Safety, izin metinleri, gizlilik politikası ve app-ads.txt'yi tutarlı hâle getirir. Yeni SDK eklenince ve her yayın öncesi kullan.
---

# Gizlilik denetimi

1. `package.json` içindeki veri toplayan SDK'ları listele (reklam, analiz, crash, giriş).
2. Her SDK için üreticinin resmi beyan listesine göre toplanan veri türlerini çıkar.
3. `store/privacy-answers.md` içine Apple App Privacy ve Google Data Safety yanıtlarını yaz.
4. `npx expo config --type introspect` ile iOS izin metinlerini ve Android izinlerini çıkar; kullanılmayanları config plugin ile kaldır.
5. Play "Advertising ID" beyanı ↔ Data Safety tutarlılığı.
6. `docs/privacy.md` metnini SDK listesiyle eşle (TR + EN).
7. Çocuk kategorisi seçiliyse: üçüncü taraf analiz/reklam yok, ebeveyn kapısı var mı kontrol et.
````

---

## skill: release-preflight

````markdown
---
name: release-preflight
description: Mac olmadan, EAS ile iOS ve Android sürümünü gönderime hazırlar ve kontrol listesini doğrular. "yayına hazırla", "build al", "mağazaya gönder" isteklerinde kullan.
---

# Yayın öncesi kontrol ve gönderim (Windows + EAS)

## 1. Kod
```
npx expo-doctor
npx tsc --noEmit
npx expo lint
npx jest
```

## 2. Yapılandırma denetimi (Mac'siz)
`npx expo config --type introspect` çıktısında kontrol et:
- `ios.infoPlist.UIBackgroundModes` yok (arka plan sesi yoksa)
- yalnızca kullanılan `NS*UsageDescription` anahtarları
- `ITSAppUsesNonExemptEncryption: false`
- `ios.entitlements` içinde kullanılmayan yetki yok
- Android `permissions` listesinde gereksiz izin yok

## 3. Derleme
```
eas build -p all --profile production
```
EAS log'unda "Entitlements" ve "Info.plist" bölümlerine göz at.

## 4. Gerçek cihaz testi
- iOS: `eas submit -p ios` → TestFlight → iPhone'da (ve varsa iPad'de) dene.
- Android: `eas submit -p android` → kapalı test kanalı → gerçek telefonda Release dene.
- Reklam yokken ve IAP yüklenemezken akışlar takılmıyor mu?

## 5. Mağaza paneli
- App Store Connect: metinler, ekran görüntüleri, App Privacy, yaş derecelendirmesi (güncel içerik tanımlayıcıları dahil), IAP ürünleri sürüme ekli, inceleme notu.
- Play Console: App content beyanları, Data Safety, içerik derecelendirmesi, hedef kitle; kişisel hesapta 12×14 kapalı test tamam mı.

## 6. Etiket
`git tag vX.Y.Z` ve `store/CHANGELOG.md` güncelle.

## Rapor
Kontrol listesini (AGENTS.md §10) işaretli hâlde döndür; eksik varsa gönderimi önerme.
````

---

## skill: store-rejection-fix

````markdown
---
name: store-rejection-fix
description: App Store veya Google Play ret/uyarı mesajını analiz eder, kök nedeni bulur, düzeltir ve yanıt metnini yazar. Ret e-postası veya Console uyarısı yapıştırıldığında kullan.
---

# Ret çözümü

1. Mesajdaki kural numarasını (ör. 2.1, 2.3.8, 5.1.1) veya Play politika adını çıkar.
2. AGENTS.md §6–7 tablosunda eşleşen satırı bul; yoksa güncel resmi yönergeyi oku.
3. Kök nedeni kodda/yapılandırmada göster (dosya + satır).
4. Düzeltmeyi uygula, `release-preflight` adım 1–2'yi çalıştır.
5. Resolution Center / Play yanıtı için İngilizce, kısa, kibar, maddeli yanıt yaz: ne değişti, nerede görülebilir, gerekiyorsa ekran kaydı.
6. Bu dersi `store/lessons.md` dosyasına tek satır ekle; tekrar eden bir ders ise AGENTS.md'ye kural olarak öner.
````
