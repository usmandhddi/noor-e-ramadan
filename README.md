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
- Islamic Guide: offline sawal-jawab Quran o hadith ke hawalon ke sath
- Dark mode, Urdu/English toggle

## Updates kaise kaam karte hain

- `calendar.json` — app khulne par yahan se taaza Ramadan calendar le leti hai; sirf ye file badalne se sab ki app mein calendar update ho jata hai.
- `update.json` — nayi version ki maloomat (versionCode, version, apkUrl, notes). App check karke update banner dikhati hai; user aik tap par naya APK download karke purani app ke upar install kar leta hai (settings mehfooz rehti hain, Play Store ki zaroorat nahi).
- `index.html` — poori web app (single file, offline-first). GitHub Pages isi ko serve karta hai.
- `Noor-E-Ramadan.apk` — Android app (package `com.nooreramadan.app`), manual install.

Current version: **1.6 (versionCode 7)**

برائے ایصالِ ثواب: نور احمد
