# نورِ رمضان — Noor E Ramadan

Bahawalnagar ke liye Ramadan companion app — Urdu default, offline-first.

**Live app (GitHub Pages):** https://usmandhddi.github.io/noor-e-ramadan/

## Features

- Dashboard: next prayer, Ramadan countdown, Sehar/Iftar times (Bahawalnagar)
- Prayer times with azan sound; APK mein background azan (bundled audio, notification, stop)
- Ramadan calendar (remote `calendar.json` se update ho sakta hai)
- Quran reader with recitation audio, Indo-Pak script
- Dua library, Azkar, Hisnul Muslim, Tasbeeh, 99 Names, Qibla compass
- **Ahadees chapter-wise:** Sahih al-Bukhari, Sahih Muslim, Sunan Abu Dawud, Jami at-Tirmidhi, Sunan an-Nasa'i, Sunan Ibn Majah — pehle kitab, phir abwaab (chapters), phir us bab ki ahadees; Urdu tarjuma / Arabic text, search ke sath
- Islamic Guide: offline sawal-jawab Quran o hadith ke hawalon ke sath — written input samajhta hai (synonyms, spelling variants, typo-tolerant), aur jis zuban mein likhein (Urdu / Roman Urdu / English) usi mein jawab deta hai; chat mein language toggle bhi hai
- **Islamic (Hijri) calendar:** month view, today highlighted, Ramadan/Eid days marked, online via Aladhan (Pakistan moon sighting is final)
- **Online Ramadan auto-update:** on open, Hijri date + Bahawalnagar Sehar/Iftar timings refresh online; in Ramadan the app switches to Ramadan mode with the actual calendar
- **Eid interface:** on Eid ul Fitr / Eid ul Adha's 3 days the whole interface turns festive (Eid Mubarak theme); Settings mein preview bhi hai
- **Zakat & Ushr calculator:** nisab (gold 87.48g / silver 612.36g), 2.5% zakat; ushr 10% barani, 5% irrigated, 7.5% mixed
- Dark mode, Urdu/English toggle

## Updates kaise kaam karte hain

- `calendar.json` — app khulne par yahan se taaza Ramadan calendar le leti hai; sirf ye file badalne se sab ki app mein calendar update ho jata hai.
- `update.json` — nayi version ki maloomat (versionCode, version, apkUrl, notes). App check karke update banner dikhati hai; user aik tap par naya APK download karke purani app ke upar install kar leta hai (settings mehfooz rehti hain, Play Store ki zaroorat nahi).
- `index.html` — poori web app (single file, offline-first). GitHub Pages isi ko serve karta hai.
- `Noor-E-Ramadan.apk` — Android app (package `com.nooreramadan.app`), manual install.

Current version: **2.0 (versionCode 11)**

برائے ایصالِ ثواب: نور احمد
