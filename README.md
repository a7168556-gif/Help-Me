# Help Me – בניית APK

## מה צריך
1. Node.js (https://nodejs.org)
2. Android Studio (https://developer.android.com/studio) כולל Android SDK

## שלבים
בתיקייה הזו, בטרמינל:

    npm install
    npm install @capacitor/core @capacitor/cli @capacitor/android
    npx cap add android

פתחו את הקובץ android/app/src/main/AndroidManifest.xml והוסיפו מעל תגית <application>:

    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.CAMERA"/>
    <uses-permission android:name="android.permission.RECORD_AUDIO"/>

ואז:

    npx cap sync
    npx cap open android

ב-Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
הקובץ יווצר ב:
android/app/build/outputs/apk/debug/app-debug.apk

## להעלאה ל-Google Play
צריך חשבון מפתח, וחתימה: Build > Generate Signed Bundle / APK (מומלץ AAB).

## מה לא יעבוד כמו בדף המקורי
- עוזר ה-AI, נציגי ה-AI והתרגום האוטומטי רצים רק בתוך Claude. באפליקציה הם יציגו הודעה שהם לא זמינים עד שתחברו שרת משלכם.
- זיהוי דיבור (מיקרופון) לא נתמך ב-WebView של אנדרואיד, צריך תוסף כמו @capacitor-community/speech-recognition.
- מיקום אמיתי יעבוד אחרי שתוסיפו את תוסף @capacitor/geolocation ותבקשו הרשאה.
- התשלומים, חיבור לקוחות לנותני שירות, הצ'אט בין אנשים והחשבוניות הם הדמיה, ויש לבנות להם שרת.
