# "Geotektonika" ilovasini APK ko'rinishida olish

> **Sizning holatingizda bu ishlar allaqachon bajarilgan:** loyiha GitHub'dagi repozitoriyingizga joylangan va APK yig'ilgan. Quyidagi qadamlar loyihani qaytadan o'zingiz yuklashingiz yoki yangilashingiz kerak bo'lsa kerak bo'ladi.

**Kerak bo'ladi:** kompyuter, brauzer (Chrome, Edge yoki boshqasi) va elektron pochta.

- Kompyuterga hech qanday dastur o'rnatilmaydi.
- Hamma ish **github.com** saytida qilinadi.
- Ilova tayyor bo'lishi uchun taxminan 20–30 daqiqa ketadi.

---

## 1-qadam. GitHub'da ro'yxatdan o'tish
1. Brauzerning manzil qatoriga `github.com` deb yozing va **Enter** ni bosing.
2. O'ng yuqoridagi **Sign up** tugmasini bosing.
3. Email, parol va lotin harflaridagi taxallusni kiriting (masalan, `bekzod-geolog`).
4. Pochtangizga kelgan kodni saytga yozing.

Akkauntingiz allaqachon bo'lsa, **Sign in** tugmasi orqali kiring.

## 2-qadam. Yangi repozitoriy (loyiha papkasi) ochish
1. O'ng yuqoridagi **+** belgisini bosing va **New repository** ni tanlang.
2. **Repository name** maydoniga `Geotektonika` deb yozing.
3. **Private** ni belgilang. Shunda kitob matni faqat sizga ko'rinadi.
4. Pastdagi yashil **Create repository** tugmasini bosing.

> Loyihada imzo kaliti va parol **yo'q**: GitHub ularni har safar APK yig'ilayotganda o'zi yaratadi va parolni yashiradi.

## 3-qadam. Fayllarni yuklash
1. Kompyuterda `Geotektonika_loyiha.zip` faylini o'ng tugma bilan bosing va **Extract All / Hammasini chiqarish** ni tanlang.
2. Ochilgan `Geotektonika` papkasiga **kiring**. Ichida `.github`, `app`, `content` papkalari va bir nechta fayl bo'lishi kerak.
3. GitHub sahifasida **uploading an existing file** havolasini bosing.
4. Papka ichidagi **hamma narsani** belgilang (**Ctrl + A**) va sichqoncha bilan brauzer oynasiga sudrab tashlang.
5. Yuklash tugashini kuting. Fayllar jami taxminan 29 MB, bir necha daqiqa ketadi.
6. Pastdagi yashil **Commit changes** tugmasini bosing.
7. **Tekshiring:** repozitoriy sahifasida `.github`, `app` va `content` papkalari ko'rinishi kerak.

`content` papkasida ikkita fayl bo'ladi: `www_1.zip` (19 MB) va `www_2.zip` (10 MB). GitHub bitta faylni 25 MB gacha qabul qiladi, shuning uchun kitob ikki qismga bo'lingan.

> **`.github` papkasi ko'rinmasa:**
> 1. **Add file → Create new file** ni tanlang.
> 2. Nom maydoniga `.github/workflows/build.yml` deb yozing (slash belgilari bilan).
> 3. Matn maydoniga loyihadagi `.github/workflows/build.yml` faylining matnini nusxalab qo'ying. Faylni Bloknot (Notepad) bilan ochsa bo'ladi.
> 4. **Commit changes** ni bosing.

## 4-qadam. APK avtomatik yig'iladi
1. Repozitoriy sahifasining yuqorisidagi **Actions** yorlig'ini bosing.
2. Sariq yoki yashil tugma ruxsat so'rasa (**I understand my workflows…**), uni bosing.
3. Ro'yxatda **APK yig'ish** paydo bo'ladi. Paydo bo'lmasa:
   - chapdan **APK yig'ish** ni tanlang;
   - o'ngdagi **Run workflow → Run workflow** ni bosing.
4. 5–10 daqiqa kuting. Sariq aylanayotgan belgi **yashil ✓** ga aylanadi.

## 5-qadam. APK'ni yuklab olish
**Eng oson yo'l:** repozitoriy sahifasining o'ng tomonidagi **Releases** bo'limini bosing. Eng yuqoridagi **Geotektonika.apk** faylini yuklab oling. Buni telefondan ham qilsa bo'ladi, lekin oldin GitHub'ga kirgan bo'lishingiz kerak.

Yoki Actions orqali:
1. Yashil ✓ belgili qatorni bosing.
2. Sahifa pastidagi **Artifacts** bo'limida **Geotektonika-APK** turadi. Shuni bosing.
3. Zip fayl yuklab olinadi. Uni oching: ichidagi **`Geotektonika.apk`** tayyor ilova.

## 6-qadam. Telefonga o'rnatish
1. `Geotektonika.apk` faylini telefonga o'tkazing: Telegram (o'zingizga yuborish), USB kabel yoki Google Drive orqali.
2. Telefonda faylni bosing. **"Noma'lum manbalardan o'rnatish"** ga ruxsat so'ralsa, ruxsat bering.
3. **O'rnatish** tugmasini bosing. Ilova menyuda **"Geotektonika"** nomi bilan paydo bo'ladi.

Talabalarga APK faylni Telegram orqali yuborish kifoya. Ilova internetsiz ishlaydi (taxminan 32 MB).

---

## Muammo chiqsa
- **Qizil ✗ belgisi chiqdi.**
  - Qatorni bosing va qizil belgili qadamni oching.
  - Oxirgi 20–30 qatorni rasmga oling (yoki nusxalang) va Claude'ga yuboring.
- **"Kitob mazmunini ochish" qadamida xato.** `content` papkasidagi ikkala zip fayl ham yuklanganini tekshiring.
- **Telefon "Ilova o'rnatilmadi" dedi.** Imzo kaliti har yig'ishda yangidan yaratiladi. Shuning uchun yangi versiyani o'rnatishdan oldin eski "Geotektonika" ilovasini telefondan o'chiring.
- **Artifacts bo'limi bo'sh.** Yig'ish hali tugamagan yoki xato bilan tugagan. Yuqoridagi birinchi bandni ko'ring.
- **Releases bo'limi bo'sh.** Fayllar `main` tarmog'iga yuklanganini tekshiring. Bo'lmasa, APK'ni Artifacts orqali oling.

## Keyinchalik yangilash
1. **Add file → Upload files** orqali `content/www_1.zip` va `content/www_2.zip` fayllarining yangisini yuklang. Nomlari bir xil bo'lsa, eskilarining o'rnini egallaydi.
2. `app/build.gradle` faylini oching (✏️ qalam belgisi) va raqamlarni oshiring:
   - `versionCode` ni 1 ga (masalan, 1 → 2);
   - `versionName` ni ham (masalan, '1.0' → '1.1').
3. **Commit changes** ni bosing. GitHub yangi APK'ni o'zi yig'adi va Releases'ga qo'yadi.
4. Telefonda eski ilovani o'chirib, yangisini o'rnating. Xatcho'plar va sozlamalar shu paytda o'chadi.

> **Eski ilova ustidan to'g'ridan-to'g'ri yangilash kerak bo'lsa**, doimiy imzo kalitini repozitoriyning **Settings → Secrets and variables → Actions** bo'limiga ikkita sir sifatida qo'yish mumkin: `GEO_KEYSTORE_B64` va `GEO_KEYSTORE_PASS`. Loyiha bunga tayyor. Kalitni yaratishda Claude yordam beradi.
