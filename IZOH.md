# Bu loyiha nima va qanday ishlaydi

**Maqsad:** Telefoningizga kelgan har bir SMS'ni avtomatik ravishda
Telegram botga (va u orqali belgilangan chat/guruhga) yuboradi. Garov
uchun — "menga SMS kelmayapti" degan da'voni tekshirish imkonini beradi,
chunki SMS kelgan zahoti Telegram'da ko'rinadi, uni yashirib yoki o'chirib
bo'lmaydi.

**Qanday qurilgan:** Bu — haqiqiy Android ilovasi (.apk). Node.js'ning o'zi
APK yasay olmaydi, shuning uchun **Capacitor** degan vosita ishlatiladi —
u oddiy web-sahifani (`www/index.html`) haqiqiy Android ilova qobig'iga
o'raydi, ichiga esa maxsus yozilgan Java kodi (native plugin) qo'shiladi,
chunki SMS o'qish kabi ishlar faqat Java/Kotlin orqali qilinadi, JavaScript
orqali emas.

**Qanday build qilinadi (APK yasaladi):** Telefonda (Termux'da) Android
Studio yo'q, shuning uchun build jarayoni **GitHub Actions** orqali
bulutda amalga oshiriladi: siz kodni GitHub'ga yuklaysiz, GitHub'ning
bepul serveri avtomatik ravishda Android SDK/Gradle bilan APK'ni yig'ib,
tayyor faylni sizga beradi.

---

## Fayllar va ularning vazifasi

### `package.json`
Node.js loyihasining "pasport"i — loyiha nomi va unga kerakli kutubxonalar
(`@capacitor/core`, `@capacitor/android`) ro'yxati. `npm install`
buyrug'i aynan shu faylga qarab kerakli paketlarni o'rnatadi.

### `capacitor.config.json`
Capacitor'ga: "ilovaning ID'si (`com.yourname.smsforwarder`), nomi (`SMS
Forwarder`) va web fayllar qayerda (`www/`) ekanini aytadi. Bu ID orqali
Android tizimi ilovani boshqa ilovalardan ajratadi.

### `www/index.html`
Ilova ochilganda ko'rinadigan yagona ekran. Vazifasi — faqat **holatni
ko'rsatish**: SMS ruxsati berilganmi, Chat ID nima, batareya cheklovi
o'chirilganmi. Agar batareya cheklovi hali yoqilgan bo'lsa, uni
o'chirish uchun tugma chiqaradi. Bot Token/Chat ID bu yerda **so'ralmaydi**
— ular koddan avtomatik olinadi (pastda tushuntiriladi).

### `native-android-plugin/com/yourname/smsforwarder/SmsReceiver.java`
**Asosiy "miya".** Android tizimi yangi SMS kelganda signal (broadcast)
yuboradi — bu fayl aynan o'sha signalni ushlab oladi:
1. SMS matni va kim yuborganini o'qiydi
2. Internet bor-yo'qligini tekshiradi (`isOnline`)
3. Agar internet bo'lsa — Telegram Bot API'ga to'g'ridan-to'g'ri
   HTTP so'rov yuborib, xabarni jo'natadi (`trySend`)
4. Agar internet yo'q yoki yuborish muvaffaqiyatsiz bo'lsa — xabarni
   telefon xotirasidagi `pending_sms.json` faylga **navbatga** saqlaydi
   va keyinroq qayta urinish uchun vazifa rejalashtiradi (`scheduleRetry`)

`goAsync()` ishlatilishining sababi: ilova foydalanuvchi tomonidan
yopilgan/background'da bo'lsa ham, Android bu jarayonni darhol
to'xtatib qo'ymasligi, SMS yuborishga ulgurishi uchun.

### `native-android-plugin/com/yourname/smsforwarder/QueueWorker.java`
`SmsReceiver` navbatga qo'ygan, yuborilmay qolgan SMS'larni qayta
yuborishga harakat qiladi. Bu **WorkManager** degan Android tizim
mexanizmi orqali ishlaydi — ilova ochiq bo'lishi shart emas, hatto
telefon o'chib-yongandan keyin ham, internet qaytganda avtomatik
ishga tushadi.

### `native-android-plugin/com/yourname/smsforwarder/BootReceiver.java`
Telefon qayta yoqilganda ishga tushadi. Ikki vazifasi bor: (1) doimiy
fon xizmatini (`KeepAliveService`) qayta ishga tushirish, (2) agar
yuborilmagan SMS navbati bo'lsa, uni qayta yuborishga urinish.

### `native-android-plugin/com/yourname/smsforwarder/KeepAliveService.java`
Android batareya tejash maqsadida fon jarayonlarini "uxlatib" qo'yadi —
aynan shu sabab SMS forwarder 10-30 daqiqadan keyin ishlamay qolgan edi.
Bu fayl **Foreground Service** yaratadi — status panelida doimiy,
o'chmaydigan bildirishnoma ("SMS Forwarder faol") ko'rsatib, Android'ga
"bu ilova foydalanuvchiga ko'rinib turibdi, meni o'chirma" deb signal
beradi. Xuddi musiqa pleyerlari background'da shunday ishlaydi.

### `native-android-plugin/com/yourname/smsforwarder/SmsForwarderPlugin.java`
Java kodini web sahifa (`index.html`) bilan bog'lovchi "ko'prik"
(Capacitor plugin). Web sahifa so'ragan ma'lumotlarni (holat, ruxsat
bor-yo'qligi) qaytaradi, va "Batareya cheklovini o'chirish" tugmasi
bosilganda tizim sozlamalarini ochadi.

### `.github/workflows/build-apk.yml`
**Bulutdagi "robot qo'llanma"** — GitHub Actions shu faylni o'qib,
quyidagi qadamlarni avtomatik bajaradi:
1. Kodni yuklab oladi
2. Node.js, Java, Android SDK'ni o'rnatadi (SDK **to'g'ridan-to'g'ri
   Google serveridan** yuklanadi — bu qadam avval muammoli
   `android-actions/setup-android` action'i bilan ishlamagani uchun
   qo'lda, ishonchliroq usulga almashtirilgan)
3. `npm install` va `npx cap add android` — Capacitor yordamida
   to'liq Android loyiha (`android/` papkasi) yaratadi
4. Yozilgan Java fayllarni o'sha `android/` papkasi ichiga nusxalaydi
5. `AndroidManifest.xml`ga kerakli ruxsatlar (SMS, internet, fon
   xizmati) va komponentlarni (`SmsReceiver`, `BootReceiver`,
   `KeepAliveService`) avtomatik yozib qo'shadi
6. `MainActivity.java`ni **Bot Token va Chat ID bilan** (koddagi
   `DEFAULT_BOT_TOKEN` / `DEFAULT_CHAT_ID`) avtomatik yaratadi — shuning
   uchun ilova ochilganda hech narsa so'ramaydi, bitta sozlamasiz tayyor
   ishlaydi
7. Gradle bilan APK'ni yig'adi
8. Tayyor `.apk`ni "Artifacts" bo'limiga yuklab qo'yadi — siz uni
   telefoningizga yuklab olasiz

### `.gitignore`
Git'ga qaysi fayllarni **hisobga olmaslik** kerakligini aytadi
(masalan `node_modules/`, `android/` — bular build paytida avtomatik
qayta yaratiladi, shuning uchun GitHub'ga yuklashning hojati yo'q).

---

## Umumiy oqim (yuqoridan pastga)

```
Siz GitHub'ga kod yuklaysiz
        ↓
GitHub Actions avtomatik ishga tushadi (build-apk.yml)
        ↓
Android SDK o'rnatiladi → Capacitor loyiha yaratadi → Java fayllar qo'shiladi
        ↓
Gradle APK'ni yig'adi
        ↓
Siz tayyor APK'ni yuklab olib, telefoningizga o'rnatasiz
        ↓
Ilovani ochasiz → SMS ruxsati so'raladi → "Batareya cheklovini o'chirish"ni bosasiz
        ↓
SMS kelganda → SmsReceiver.java ushlaydi → Telegram'ga yuboradi
   (agar internet yo'q bo'lsa → navbatga saqlanadi → qaytganda avtomatik yuboriladi)
```
