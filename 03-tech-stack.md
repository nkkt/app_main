# Tech Stack: Windows + iPhone + Yapay Zekâ ile iOS ve Android

> Hedef: tek kod tabanından iki mağazaya; sunucusuz; Mac'siz; Claude ve Cursor'un en iyi bildiği araçlarla; görsel olarak "stüdyo kalitesi".
>
> Durum: Aralık 2026. Expo SDK 58 (React Native 0.88, iOS 27 için hazırlanmış). Sürüm numarası yazmak yerine her zaman `npx expo install` kullan; doğru sürümü o seçer.

---

## 1. Neden React Native + Expo (ve neden Flutter/Unity değil)

| Kriter | Expo + React Native | Flutter | Unity |
|---|---|---|---|
| Mac'siz iOS derleme | EAS Build ile hazır, sertifikaları kendisi yönetir | Codemagic vb. ile mümkün, kurulum daha uğraştırıcı | Bulut build mümkün ama ağır |
| Yapay zekânın kod kalitesi | En yüksek (TypeScript + React, eğitim verisinde en yaygın) | İyi | Orta (C#, editör ayarları sohbetle yönetilemiyor) |
| Gerçek iPhone'da anlık deneme | Dev client + hızlı yenileme | Var | Yavaş döngü |
| Kart, grafik, animasyon | Skia + Reanimated + victory-native | Çok iyi | Arayüz için zayıf |
| 2D casual oyun | Skia ile yeterli | Flame ile iyi | En iyi ama bu ölçek için fazla |
| Uygulama + oyun aynı yığında | Evet | Evet | Hayır |

**Karar:** Expo + React Native + TypeScript. Yalnızca 3D ya da ağır fizik gerektiren bir oyun çıkarsa o proje için Unity ayrıca değerlendirilir (bu kapsamda beklenmiyor).

---

## 2. Katman katman yığın

### Çatı ve derleme
| Katman | Seçim | Not |
|---|---|---|
| Dil | TypeScript (`strict`) | |
| Çatı | Expo SDK 58 + React Native (New Architecture, Hermes) | Legacy Architecture SDK 55'ten beri yok |
| Gezinme | Expo Router | Dosya tabanlı rota, `app/` |
| Yerel proje | Continuous Native Generation (`expo prebuild`) | `ios/` `android/` depoda değil |
| Geliştirme derlemesi | `expo-dev-client` | Expo Go yerine; yerel modüller için şart |
| iOS + Android derleme | **EAS Build** | Mac gerekmez |
| Mağazaya yükleme | **EAS Submit** | TestFlight ve Play test kanalına doğrudan |
| Kod içi güncelleme | EAS Update (opsiyonel) | Yalnızca JS düzeltmeleri; mağaza kurallarına aykırı özellik değişikliği için kullanılmaz |
| Otomasyon | EAS Workflows (opsiyonel) | Git etiketiyle build + submit |

### Arayüz ve görsel kalite
| Katman | Seçim | Kullanım |
|---|---|---|
| Stil | **NativeWind** (Tailwind sınıfları) + `src/ui/tokens.ts` | Yapay zekâ Tailwind'i çok iyi yazar; token'lar tailwind config'e bağlanır |
| Yerel bileşenler | `@expo/ui` (SwiftUI / Jetpack Compose) | Ayar ekranı, seçici, anahtar gibi "tam yerel" his gereken yerler. SDK 56'dan beri üretime hazır |
| 2D çizim | `@shopify/react-native-skia` | Oyun sahnesi, özel kartlar, ilerleme halkası, efektler |
| Grafik | **`victory-native`** (Skia + D3 + Reanimated) | Çizgi, alan, çubuk, pasta; dokunmatik değer okuma |
| Animasyon | `react-native-reanimated` | Tüm animasyonlar UI thread'de |
| Dokunma | `react-native-gesture-handler` | Oyun girişi, kaydırma, sürükleme |
| Gradyan / cam | `expo-linear-gradient`, `expo-blur`, `expo-glass-effect` (iOS 26+) | Premium kart yüzeyleri |
| Hazır animasyon | `lottie-react-native` | Boş durum, başarı, onboarding |
| Görsel | `expo-image` | Önbellekli, hızlı |
| Uzun liste | `@shopify/flash-list` | Geçmiş, seviye listesi |
| Alt sayfa | `@gorhom/bottom-sheet` | Ayar, mağaza, detay |
| Font | `@expo-google-fonts/*` + `expo-font` | En fazla 2 aile |
| İkon | `expo-symbols` (iOS SF Symbols), `@expo/vector-icons` (Material Symbols) | |
| Haptik | `expo-haptics` | Her önemli dokunuşta |
| Paylaşım kartı | `react-native-view-shot` + `expo-sharing` | Viral büyüme |

### Durum, veri ve servisler
| Katman | Seçim |
|---|---|
| Durum yönetimi | `zustand` (+ `persist` ara katmanı MMKV ile) |
| Cihazda saklama | `react-native-mmkv`; hassas veri `expo-secure-store` |
| Yerel veritabanı (gerekirse) | `expo-sqlite` (+ istenirse Drizzle) |
| Dil | `expo-localization` + `i18next` / `react-i18next`, en az TR + EN |
| Ses | `expo-audio` (`enableBackgroundPlayback: false`), sesli okuma `expo-speech` |
| Bildirim (gerekirse) | `expo-notifications` (yalnızca yerel; push sunucusu yok) |
| Puan isteme | `expo-store-review` |
| Sunucu (yalnızca zorunluysa) | Supabase (giriş, Postgres, depolama, edge function) |
| Hata takibi (önerilir) | `@sentry/react-native` (Expo eklentisiyle); gizlilik beyanına eklenir |

### Gelir
| Katman | Seçim |
|---|---|
| Reklam | `react-native-google-mobile-ads` (AdMob): bölüm arası + ödüllü; UMP onay formu |
| İzleme izni (iOS) | `expo-tracking-transparency` |
| Satın alma | `expo-iap` (StoreKit 2 / Play Billing) |
| Abonelik ağırlıklı uygulama | Alternatif: RevenueCat (`react-native-purchases`); paywall ve makbuz doğrulamayı sunucusuz çözer |
| Liderlik / başarım | Game Center (iOS), Play Games Services (Android) — küçük yerel modülle |
| Bulut yedeği | iCloud anahtar-değer (iOS), Play Games kayıtlı oyunlar (Android) |

### Kalite ve test
| Konu | Araç |
|---|---|
| Tip kontrolü | `npx tsc --noEmit` |
| Lint | `npx expo lint` (ESLint flat config) + Prettier |
| Birim test | `jest-expo` + `@testing-library/react-native` |
| Uçtan uca (opsiyonel) | Maestro (YAML akışları; Android'de Windows'ta yerel, iOS'ta Maestro Cloud) |
| Sağlık kontrolü | `npx expo-doctor` |

### Web sayfaları ve mağaza materyali
| Konu | Araç |
|---|---|
| Gizlilik / destek / tanıtım | `docs/` → GitHub Pages + kendi alan adın (`app-ads.txt` kökte) |
| Mağaza metinleri | `store/*.md` (depoda, sürüm kontrollü) |
| Ekran görüntüsü | Gerçek iPhone + Android'den çekim → Figma/Canva şablonuyla başlık ekleme; gerekli boyutları App Store Connect gösterir |
| İkon | 1024×1024 PNG, köşesiz, saydamlıksız; `expo` ikon/splash ayarlarıyla tüm boyutlar üretilir |

### Yapay zekâ çalışma ortamı
| Araç | Rol |
|---|---|
| Cursor | Ana editör; `AGENTS.md` + `.cursor/rules/*.mdc` + `.cursor/skills/` |
| Claude Code | Terminalde/VS Code eklentisinde büyük işler, çok dosyalı değişiklik, yayın hazırlığı; `CLAUDE.md` + `.claude/skills/` |
| Expo agent skills | `npx @expo/agent-cli@latest install <skill>` ile Expo'nun resmi becerileri |
| MCP (opsiyonel) | Expo dokümanlarına erişen MCP sunucusu varsa bağla; yoksa ajana doküman linki ver |

---

## 3. Windows kurulumu (bir kerelik)

1. **Node.js LTS** (winget: `winget install OpenJS.NodeJS.LTS`)
2. **Git** (`winget install Git.Git`)
3. **Cursor** ve isteğe bağlı **VS Code + Claude Code**
4. **Android Studio** → SDK Manager'dan güncel Android SDK + bir emülatör (Pixel, Android 16)
5. **Java 17** Android Studio ile gelir; `JAVA_HOME` ve `ANDROID_HOME` ortam değişkenlerini ayarla
6. **EAS CLI:** `npm i -g eas-cli` → `eas login`
7. **iPhone:** Ayarlar → Gizlilik ve Güvenlik → **Geliştirici Modu**'nu aç (development build kurulumu için)
8. Hesaplar: Apple Developer Program (yıllık 99 USD), Google Play Console (tek sefer 25 USD), Expo hesabı (ücretsiz plan ile başla; build kuyruğu/kota yetmezse ücretli plan)

## 4. İlk proje komutları

```powershell
npx create-expo-app@latest sudoku-daily --template default
cd sudoku-daily

# arayüz ve oyun çekirdeği
npx expo install expo-dev-client @shopify/react-native-skia react-native-reanimated react-native-gesture-handler victory-native
npx expo install expo-linear-gradient expo-blur expo-glass-effect expo-image expo-haptics expo-symbols expo-font
npx expo install lottie-react-native @shopify/flash-list @gorhom/bottom-sheet react-native-view-shot expo-sharing
npx expo install nativewind tailwindcss

# veri, dil, servisler
npx expo install zustand react-native-mmkv expo-secure-store expo-localization i18next react-i18next
npx expo install expo-audio expo-store-review

# gelir (gerekince)
npx expo install react-native-google-mobile-ads expo-tracking-transparency expo-iap

# kalite
npx expo install -- --save-dev jest-expo @testing-library/react-native
npx expo-doctor
```

```powershell
# EAS
eas build:configure
eas device:create                                  # iPhone'u kaydet (QR ile)
eas build -p ios --profile development            # iPhone'a kurulacak dev build
eas build -p android --profile development
npx expo start --dev-client                        # günlük geliştirme
```

## 5. `eas.json` şablonu

```json
{
  "cli": { "appVersionSource": "remote" },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "env": { "APP_ENV": "development" }
    },
    "preview": {
      "distribution": "internal",
      "env": { "APP_ENV": "preview" }
    },
    "production": {
      "autoIncrement": true,
      "env": { "APP_ENV": "production" }
    }
  },
  "submit": {
    "production": {
      "ios": { "ascAppId": "<App Store Connect uygulama kimliği>" },
      "android": { "track": "internal" }
    }
  }
}
```

`APP_ENV !== "production"` olduğunda reklam servisi otomatik olarak Google test birimlerini kullanır.

## 6. `app.config.ts` iskeleti (kritik alanlar)

```ts
import { ExpoConfig } from "expo/config";

const config: ExpoConfig = {
  name: "Sudoku Daily",              // cihaz adı = mağaza adının başı
  slug: "sudoku-daily",
  scheme: "sudokudaily",
  userInterfaceStyle: "automatic",
  ios: {
    bundleIdentifier: "com.marka.sudokudaily",
    supportsTablet: true,
    infoPlist: {
      ITSAppUsesNonExemptEncryption: false,
    },
  },
  android: {
    package: "com.marka.sudokudaily",
  },
  plugins: [
    "expo-router",
    ["expo-audio", { enableBackgroundPlayback: false, microphonePermission: false }],
    ["react-native-google-mobile-ads", {
      iosAppId: process.env.ADMOB_IOS_APP_ID,
      androidAppId: process.env.ADMOB_ANDROID_APP_ID,
    }],
    ["expo-tracking-transparency", {
      userTrackingPermission: "Size daha uygun reklamlar göstermek için kullanılır.",
    }],
  ],
};

export default config;
```

Eklenti seçenek adları sürüme göre değişebilir; ajan eklerken ilgili paketin SDK 58 dokümanına bakar.

## 7. Güncel mağaza teknik şartları (Aralık 2026)

| Konu | Şart |
|---|---|
| Google Play hedef API | Yeni uygulama ve güncellemeler Android 16 (API 36)+ |
| Google Play paket | `.aab` |
| Google kişisel hesap | Yayından önce 12 testçi × 14 gün kapalı test; kimlik doğrulama |
| Apple derleme | Xcode 26+ / iOS 26 SDK zorunlu (EAS'ın güncel imajı karşılar; SDK 58 ile Xcode 27 imajları devreye giriyor) |
| Apple yaş derecelendirmesi | Güncel soru seti ve yeni içerik tanımlayıcıları App Store Connect'te doldurulur |
| Her iki mağaza | Gizlilik politikası URL'si, veri beyanları, hesap varsa uygulama içinden silme |

## 8. Maliyet tablosu (solo başlangıç)

| Kalem | Tutar |
|---|---|
| Apple Developer Program | 99 USD / yıl |
| Google Play Console | 25 USD, tek sefer |
| Expo / EAS | Ücretsiz planla başla; aylık build kotası ve kuyruk beklemesi yetmezse ücretli plan (güncel fiyat expo.dev/pricing) |
| Alan adı + GitHub Pages | Alan adı yıllık ücret; barındırma ücretsiz |
| Sunucu | 0 (varsayılan); gerekirse Supabase ücretsiz katmanı |
| Cursor / Claude | Kendi abonelik planın |

## 9. Bilinçli olarak kullanılmayanlar

| Kullanılmayan | Neden |
|---|---|
| Expo Go ile geliştirme | Yerel modüller (AdMob, IAP, MMKV) çalışmaz; Expo Go mağaza güncellemeleri de zaman zaman gecikiyor |
| `react-native init` (Expo'suz) | Mac'siz iOS derleme ve imzalama yükü |
| Eski `Animated` API, `react-native-chart-kit`, SVG tabanlı ağır grafikler | Performans ve görsel kalite |
| Redux | Bu ölçek için fazla tören; zustand yeterli |
| Firebase'in tamamı | Sunucusuz hedefle çelişir, gizlilik beyanını büyütür; yalnızca gerekirse tek modül |
| Unity | Bu kapsamdaki 2D casual oyunlar için gereksiz ağırlık; Mac'siz akışı zorlaştırır |
