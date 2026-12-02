TRX PAY ANDROID PROJECT — SOURCE PACKAGE

This is an Android Studio project that wraps the TRX PAY demo website in a native Android WebView.
It includes a dark splash screen with TRX PAY branding.

BUILD REQUIREMENTS
- Android Studio on a computer (recommended) or a compatible cloud Android build environment.
- Android SDK 35 and JDK 17.
- Gradle Android plugin 8.7.3.

BUILD
1. Extract this ZIP.
2. Open the extracted TRX_PAY_Android folder in Android Studio.
3. Allow Gradle sync to finish.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the generated APK on your Android phone.

IMPORTANT
- This ZIP is Android source code, not a precompiled APK.
- The included login, users and coin balances are browser-local demo data. They do not sync between phones.
- This prototype stores demo passwords in local browser storage and is not secure for real accounts.
- Demo coins have no cash value. No real deposits, withdrawals, or payments are implemented.
- A secure multi-device app requires a backend, server-side authentication/authorization and database rules.
