# Registon LC · Keldim–Ketdim (davomat ilovasi)

Ishxona atrofida (100 m) "Keldim" / "Ketdim" tugmalari orqali xodimlarning ish vaqtini yozib boradigan veb-ilova (PWA).

## Imkoniyatlar
- Xodim ism va telefon bilan bir marta ro‘yxatdan o‘tadi, keyin ilova uni o‘zi taniydi (Firebase Anonymous Auth).
- "Keldim" / "Ketdim" tugmalari faqat belgilangan ishxona koordinatasidan 100 m ichida ishlaydi (GPS, Haversine formulasi).
- Kelganda illustratsiyali salomlashish; 9:00 dan keyin kechiksa muloyim eslatma; erta kelganga rahmat.
- Ketganda xayrlashish ekrani; kech (19:00 dan keyin) yoki 9 soatdan ko‘p ishlagan xodimga "Malades!" xabari.
- Soat 12:00–14:00 oralig‘ida har kuni boshqa taom bilan hazilomuz "tushlik" xabari (emoji va bug‘ animatsiyasi).
- Rahbar paneli: bugun kim ishda, haftalik soatlar (reja 40 soat va farqi), "Malades" bildirishnomasi, xodimlar ro‘yxati, ishxona joyini belgilash.
- Registon LC logotipi ranglarida dizayn, qorong‘i rejim, telefonga o‘rnatiladigan (PWA).

## Texnologiyalar
HTML, CSS, JavaScript · Firebase Authentication (Anonymous) · Cloud Firestore · GitHub Pages (hosting) · Service Worker + Web App Manifest.

## Fayllar
- `index.html` — butun ilova
- `firebase-config.js` — Firebase sozlamalari
- `manifest.webmanifest`, `sw.js`, `icon-*.png` — PWA
- `firestore.rules` — ma’lumotlar xavfsizlik qoidalari

## Cheklovlar
- 100 m tekshiruvi telefonda bajariladi (soxta GPS bilan aldash mumkin); ishlab chiqarish uchun server tekshiruvi kerak.
- Rahbarga "push" bildirishnoma hozircha yo‘q, xabar panel ichida ko‘rinadi.
