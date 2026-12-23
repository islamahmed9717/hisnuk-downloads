# Hisnuk downloads · تحميل حصنك

Installers for [Hisnuk](https://steadfast-chi-nine.vercel.app), a blocker for adult content with a lock held by someone you trust. These are free test versions. Until December 2026 it was called Steadfast. If you installed that version, remove it first.

**[Download the latest version](https://github.com/islamahmed9717/hisnuk-downloads/releases/tag/preview)**

| File | For |
|---|---|
| `Hisnuk-Setup-windows.exe` | Windows laptops and PCs |
| `Hisnuk-android.apk` | Android phones and tablets (Android 10 or newer) |
| `Hisnuk-mac.dmg` | Macs with Apple silicon (M1 or newer) |
| `Hisnuk-linux.AppImage`, `Hisnuk-linux.deb` | Linux |
| `Hisnuk-extension-chrome.zip` | Chrome, Edge, Brave, Opera |
| `Hisnuk-extension-firefox.zip` | Firefox |

- **Windows** shows a warning once, because these test versions aren't signed with a paid certificate yet. Choose "More info", then "Run anyway".
- **Mac** blocks it the first time, for the same reason. Try to open it once, then open System Settings → Privacy & Security and choose "Open Anyway".
- **The Chrome extension** isn't in the store yet. Unzip the file, open `chrome://extensions`, turn on Developer mode, choose "Load unpacked", and pick the unzipped folder.
- **The Firefox extension** can only be loaded for a test until it is in the store: open `about:debugging`, choose "This Firefox", then "Load Temporary Add-on", and pick the zip. Firefox removes it when it closes.
- **Android** needs a computer once, for about 10 minutes. See the steps below.
- `SHA256SUMS.txt` lets you check that a file arrived complete.

## Android, step by step

Do this with the person you trust next to you.

1. Install or update Google Chrome. Open `Hisnuk-android.apk` on the phone, allow the browser to install unknown apps, and tap **Install**.
2. Remove every account from the phone for a few minutes (Settings → Accounts). Save anything that isn't backed up first. You add them back at the end.
3. Tap **Build number** seven times (Settings → About phone), then turn on **USB debugging** in Developer options.
4. On a computer, download [Android platform tools](https://developer.android.com/tools/releases/platform-tools), connect the phone with a cable, and run this in the platform-tools folder:

   ```
   adb shell dpm set-device-owner com.hisnuk.android/.AdminReceiver
   ```

5. Open Hisnuk. Your partner types a code you don't know, and you turn protection on.
6. Add your accounts back.

While protection is on, Hisnuk can't be uninstalled, and only your partner can turn it off. So far it has only been tested on an Android emulator, not on real phones, so start with a phone you can erase if something goes wrong.

[Privacy](https://steadfast-chi-nine.vercel.app/privacy.html?lang=en)

<div dir="rtl">

## بالعربي

ملفات تثبيت [حصنك](https://steadfast-chi-nine.vercel.app/?lang=ar)، برنامج بيحجب المحتوى الإباحي والقفل مع حد بتثق فيه. دي نسخ تجريبية ببلاش. لحد ديسمبر 2026 كان اسمه «ثبات» (Steadfast)، فلو عندك النسخة القديمة شيلها الأول.

**[حمّل آخر نسخة](https://github.com/islamahmed9717/hisnuk-downloads/releases/tag/preview)**

- **ويندوز:** `Hisnuk-Setup-windows.exe`. هيطلّع تحذير مرة واحدة لأن النسخة لسه مش متوقّعة بشهادة مدفوعة. اختار «مزيد من المعلومات» وبعدين «تشغيل على أي حال».
- **ماك (M1 أو أحدث):** `Hisnuk-mac.dmg`. ماك هيمنعه أول مرة. جرّب تفتحه، وبعدين افتح إعدادات النظام ← الخصوصية والأمن، واختار «فتح على أي حال».
- **لينكس:** ملف `.AppImage` أو `.deb`.
- **إضافة كروم وإيدج:** فك ضغط الملف، افتح `chrome://extensions`، شغّل وضع المطوّر، واختار «تحميل إضافة غير مضغوطة» وبعدها الفولدر.
- **إضافة فايرفوكس:** للتجربة بس دلوقتي، وبتتشال لما فايرفوكس يتقفل.

### أندرويد، خطوة بخطوة

محتاج كمبيوتر مرة واحدة، حوالي 10 دقايق، والشخص اللي بتثق فيه جنبك.

1. نزّل أو حدّث Google Chrome. افتح `Hisnuk-android.apk` على الموبايل، واسمح للمتصفح يثبّت تطبيقات غير معروفة، ودوس «تثبيت».
2. شيل كل الحسابات من الموبايل كام دقيقة (الإعدادات ← الحسابات). احفظ الأول أي حاجة مش متاخد منها نسخة. هترجّع الحسابات في الآخر.
3. دوس على «رقم الإصدار» سبع مرات (الإعدادات ← حول الهاتف)، وبعدين شغّل «تصحيح أخطاء USB» من خيارات المطوّر.
4. على الكمبيوتر نزّل [Android platform tools](https://developer.android.com/tools/releases/platform-tools)، ووصّل الموبايل بالكابل، وشغّل الأمر ده جوه فولدر platform-tools:

<div dir="ltr">

```
adb shell dpm set-device-owner com.hisnuk.android/.AdminReceiver
```

</div>

5. افتح حصنك. شريكك يكتب كود إنت ما تعرفوش، وإنت تشغّل الحماية.
6. رجّع حساباتك.

طول ما الحماية شغالة، حصنك مش هيتمسح، وشريكك بس اللي يقدر يقفله. لحد دلوقتي اتجرب على محاكي أندرويد بس، مش على موبايل حقيقي، فابدأ بموبايل ينفع تمسحه لو حصلت مشكلة.

</div>
