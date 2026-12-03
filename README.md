# JARVIS — Android Ovozli Qo'ng'iroq va Eslatma Agenti

## Imkoniyatlari
- Ilovadan chiqib ketsangiz ham yoki telefon ekrani qulflangan bo'lsa ham belgilangan **Toshkent vaqti (UZT)** da **JARVIS** nomidan to'liq ekranli kiruvchi qo'ng'iroq qiladi.
- Qo'ng'iroqni ko'targaningizda Toshkent vaqtiga moslab **"Assalomu alaykum, Furqatjon aka! Xayrli tong / kun / kech / tun!"** deb salomlashadi va belgilangan eslatmani **Gemini AI ovozda** (yoki internetsiz paytda telefon ichki ovozida) o'qib beradi.
- **START / STOP** boshqaruvi, **+5 daqiqa kechiktirish**, **har kuni takrorlash**, **mikrofon orqali kiritish** va **5 soniyalik tezkor sinov qo'ng'irog'i**.

## GitHub Actions orqali APK yasash (Android Studio kerak emas)
1. GitHub da yangi repozitoriy yarating (masalan: `jarvis-android`).
2. Ushbu arxiv ichidagi barcha fayl va papkalarni (`.github` papkasi bilan birga) repozitoriyga yuklang.
3. GitHub da **Actions** bo'limiga kiring — **Build JARVIS APK** jarayoni avtomatik boshlanadi (2–4 daqiqa).
4. Jarayon yashil belgi bilan tugagach, pastdagi **Artifacts -> JARVIS-Android-APK** faylini yuklab oling va ichidagi `app-debug.apk` ni telefoningizga o'rnating.
