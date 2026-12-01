# SecurePay Android Demo (Hindi)

यह एक शुरुआती Android **UPI Intent demo** है। यह स्वतंत्र UPI TPAP, बैंक, वॉलेट या payment processor नहीं है।

## इस प्रोजेक्ट में क्या है?
- Kotlin Android app
- Blue + white UI
- फोन की भाषा Hindi होने पर हिंदी UI; अन्यथा English
- Receiver UPI ID, नाम और राशि भरकर installed UPI app खोलना
- कोई UPI PIN, OTP, बैंक पासवर्ड या कार्ड डेटा एकत्र/स्टोर नहीं होता
- GitHub Actions से मोबाइल ब्राउज़र पर APK build करने की workflow

## मोबाइल से APK कैसे बनाएँ (Free build route)

1. ZIP को फोन में extract करें।
2. GitHub पर sign in करें और नया **public या private repository** बनाएँ, उदाहरण: `securepay-android`।
3. Extract किए गए project के सभी files/folders repository में upload करें। ध्यान दें कि `.github/workflows/build-apk.yml` भी upload हो।
4. GitHub repository खोलें → **Actions** tab → `Build SecurePay APK` चुनें।
5. **Run workflow** दबाएँ। पहली बार workflow स्वतः enable करने की पुष्टि माँग सकता है।
6. Build पूरा होने पर workflow run खोलें → **Artifacts** → `SecurePay-debug-apk` डाउनलोड करें।
7. ZIP artifact extract करें। उसमें `app-debug.apk` मिलेगा।
8. APK install करने के लिए Android की अनुमति माँगी जाए तो केवल अपने भरोसेमंद build से आई APK के लिए “Install unknown apps” अनुमति दें।

## Local build (वैकल्पिक)
Android Studio और JDK 17 वाले कंप्यूटर पर Gradle 8.9 के साथ:
`gradle :app:assembleDebug`

## जरूरी सुरक्षा और कानूनी सीमाएँ
- UPI app chooser खोलना payment success नहीं बताता।
- ऐप से लौटे result या screenshot को payment proof न मानें।
- असली status के लिए अधिकृत PSP/bank के server-side verified transaction status की जरूरत है।
- UPI PIN/OTP कभी अपने ऐप में न लें और न स्टोर करें।
- इस demo में payment status, balance, settlement, refunds, QR receiving या bank account linking नहीं है।
- Production TPAP के लिए PSP bank partnership, NPCI onboarding/approval, security and compliance review, testing और agreements जरूरी हैं।
- किसी भी personal UPI ID को production credentials या bank partnership का विकल्प न समझें।

## Project structure
```
SecurePayAndroid/
  .github/workflows/build-apk.yml
  app/
    build.gradle.kts
    src/main/AndroidManifest.xml
    src/main/java/com/securepay/app/MainActivity.kt
  build.gradle.kts
  gradle.properties
  settings.gradle.kts
  README-HI.md
```
