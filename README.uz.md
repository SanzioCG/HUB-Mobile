# HUB-Mobile

[English](README.md)

**U-HUB** (mebel loyihalash platformasi) uchun mobil viewer. U-HUB'da loyihalangan mebelni telefonda interaktiv 3D model
sifatida ochadi: o'lchamlar, reviziya va detal ma'lumotlari bilan. AR'da xonaga qo'yib ko'rish ham mumkin.

- **Ilova:** Expo / React Native (`apps/mobile`). Android test build'lari bor; iOS kodi yozilgan, lekin build qilinmagan.
- **3D viewer:** three.js, bitta HTML bundle (`packages/viewer`). Uni ilova, brauzer va U-HUB ishlatadi.
- **Mock API:** kontrakt bo'yicha ishlaydigan lokal server. U-HUB backend tayyor bo'lgunicha ilova shu bilan ishlab chiqiladi.

Ma'lumot formati va API'ning yagona manbasi — kontrakt [`uhub-mobile/1.10`](docs/contract/uhub-mobile-1.10.md).
Asli U-HUB `docs/mobile/VIEWER-CONTRACT.md` da; bu nusxa u bilan bir xil bo'lishi shart.
Nega alohida repo — [ADR-M001](docs/adr/ADR-M001-separate-repo.md).

![Dizayn konsepti](docs/design/mobile-design-concept.png)

_Dastlabki dizayn konsepti (M-A4). Haqiqiy telefon skrinshotlari `docs/design/` ga qo'shiladi._

## Imkoniyatlar

Faqat hozirgi Android test build'ida ishlayotganlari (ilova 0.1.0, viewer 0.6.2):

- **QR bilan juftlash.** Telefon U-HUB desktopdagi "Telefonni ulash" QR'ini skanerlaydi. QR'da server manzili va bir
  martalik kod bor; ilova qurilma tokenini oladi.
- **Loyihalar.** Raqam yoki nom bo'yicha qidiruv, holat filtri, loyiha sahifasi: buyumlar, reviziya, tasdiq holati.
- **3D viewer.**
  - Solid, Qirralar va X-ray rejimlari; old, yon, yuqori va izometriya ko'rinishlari; "Sig'dirish".
  - Korpus, fasadlar va furnitura qatlamlari; o'lchamlar; ochilish zonalari.
  - Detal kartasi: o'lcham, material, kromka, artikul.
  - Eshik, tortma va pantograf animatsiyasi, "Hammasini ochish". Eshik orqasidagi ichki tortma eshikdan keyin ochiladi.
- **Etiketka skaneri.** Detal etiketkasidagi QR'ni o'qiydi va modelda aynan o'sha detalni tanlaydi (eshik orqasida yoki
  tortma ichida bo'lsa ham).
- **Oflayn.** Ochilgan reviziyalar telefonda saqlanadi (20 tagacha reviziya yoki 500 MB, LRU) va internetsiz ochiladi.
- **`.uhub` fayllar.** U-HUB'dan eksport qilingan fayl serversiz ochiladi: Telegram yoki fayl menejerida
  "Ochish → U-HUB (test)".
- **AR (Android).** Model Chrome'dagi WebXR orqali polga haqiqiy o'lchamda qo'yiladi. AR ichida eshik va tortmalarni
  ochish mumkin. AR uchun server HTTPS orqali kerak; fayl rejimida AR yo'q.
- **Yangilanish.** JavaScript va viewer o'zgarishlari o'rnatilgan telefonlarga OTA (EAS Update) bilan yetadi, yangi APK
  kerak emas.

Hali yo'q: iOS build, Google Play relizi va ishchi HTTPS server (U-HUB DEP-1). Shu server bo'lmaguncha juftlash va AR
faqat server bilan bitta Wi-Fi tarmog'ida ishlaydi.

## Arxitektura

```
apps/mobile/              Expo ilova (Expo Router): juftlash, loyihalar, skaner, oflayn, fayllar, sozlamalar
packages/viewer/          three.js viewer → bitta HTML bundle (ilovada WebView, brauzer, U-HUB ulashish sahifasi)
mock/                     mock API server (Fastify) + fixtures (namunaviy GLB, QR etiketkalar, .uhub)
tools/sample-glb/         namunaviy GLB / .uhub generatori va glTF validator
assets/                   brand kit: logo, ilova ikonkasi, splash, ikonkalar, illyustratsiyalar (yagona manba)
releases/viewer/<ver>/    o'zgarmas viewer relizlari (index.html + manifest.json), U-HUB o'ziga oladi
scripts/check-mobile.ps1  gate
docs/                     kontrakt, ADR'lar, dizayn, batch hisobotlari, Android o'rnatish yo'riqnomasi
```

Qismlar qanday bog'langan:

- U-HUB har buyum reviziyasi uchun bitta GLB eksport qiladi. Ilova uni yuklab, `revision_id` bo'yicha keshlaydi va
  viewer'ga beradi. Ilova geometriyani hisoblamaydi — faqat ko'rsatadi va animatsiya kliplarini ijro etadi.
- Viewer shu repoda build qilinadi va `releases/viewer/<versiya>/` ga reliz qilinadi. Ilova aynan shu relizni o'z ichiga
  oladi, U-HUB esa mijozga ulashish sahifasi uchun uni o'ziga ko'chiradi (kontrakt, 8-bo'lim). Chiqarilgan versiya qayta
  yozilmaydi.
- Arxitektura qarorlari:
  - [ADR-M001](docs/adr/ADR-M001-separate-repo.md) — alohida repo, viewer shu yerda.
  - [ADR-M002](docs/adr/ADR-M002-glb-delivery.md) — GLB yetkazish va oflayn kesh.
  - [ADR-M003](docs/adr/ADR-M003-in-app-ar.md) — AR.
- Modellar U-HUB'dan telefonga qanday keladi: [HUB-MOBILE-INTEGRATION.md](docs/contract/HUB-MOBILE-INTEGRATION.md).

## Talablar

- Node 24 LTS (`.nvmrc`), npm 11+. Aniq versiyalar `package.json` → `engines` da.
- Gate uchun: Windows, PowerShell 5.1+.
- Telefon build'lari uchun: [expo.dev](https://expo.dev) akkaunti (EAS).

## Ishga tushirish

```powershell
npm install
npm run fixtures      # namunaviy GLB va QR etiketka PNG'lari → mock/fixtures/
npm run mock          # mock API: http://0.0.0.0:8787 (port mock/.env da)
npm run viewer        # viewer dev: http://localhost:5173
```

Ilovani Expo Go'da ishga tushirish (telefon va kompyuter bitta Wi-Fi'da):

```powershell
cd apps/mobile
npm start
```

Mock bilan juftlash: kompyuterda `http://<kompyuter IP>:8787/dev/qr` ni oching va ilovada "QR bilan ulash" orqali
juftlash QR'ini skanerlang. Juftlash kodi — `123456`. AR uchun HTTPS (Cloudflare tunnel) — [mock/README.md](mock/README.md).

Android test build (APK) va OTA yangilanish — [docs/INSTALL-ANDROID.md](docs/INSTALL-ANDROID.md):

```powershell
npm run build:android:preview             # yangi APK (EAS Build) — faqat native o'zgarishda kerak
npm run update:preview -- "nima o'zgardi"  # preview kanaliga OTA yangilanish
```

Viewer relizi (avval `packages/viewer/src/version.ts` dagi `VIEWER_VERSION` ni oshiring):

```powershell
npm run release:viewer
```

## Gate

Typecheck, lint va formatlash, asset tekshiruvi, barcha testlar (mobil, viewer, mock, generator), GLB generatsiya va
glTF validator, viewer build, `expo-doctor` va viewer'ni ilovaga nusxalash:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/check-mobile.ps1 -Quiet
```

GitHub xuddi shu qadamlarni `main` ga har push va har pull request'da yurgizadi (`.github/workflows/ci.yml`), qo'shimcha
`npm audit --omit=dev --audit-level=high`: ilova bilan birga ketadigan kutubxonada yuqori yoki kritik zaiflik bo'lsa,
tekshiruv qizil bo'ladi. Expo SDK'ning eng yangi patch'idan orqada qolgan paketlar u yerda faqat ogohlantirish
(`npx expo install --check`): ularni yangilash yangi APK talab qiladi.

## Hujjatlar

- [Kontrakt `uhub-mobile/1.10`](docs/contract/uhub-mobile-1.10.md) va [integratsiya yo'riqnomasi](docs/contract/HUB-MOBILE-INTEGRATION.md)
- [ADR'lar](docs/adr/)
- [Asset'lar va brand kit](docs/design/ASSETS.md)
- [Android o'rnatish, OTA, keystore zaxirasi](docs/INSTALL-ANDROID.md)
- [Batch hisobotlari va holat](docs/reports/)
