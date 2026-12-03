# PARVEX TOP UP — Android Studio Project

এই Android project আপনার বিদ্যমান Render website-কে Android WebView-তে চালায়:
https://parvex-topup.onrender.com/

## একই Admin / Website / App
- Android app কোনো আলাদা user database বা admin panel তৈরি করে না।
- App একই HTTPS website origin ব্যবহার করে। ফলে website-এর `/rpc` API এবং বর্তমান PostgreSQL-backed server-ই ব্যবহার হয়।
- Admin Panel আগের মতোই website-এর `/admin` route-এ থাকবে। Admin-এ পরিবর্তন করলে website ও app একই backend data পাবে।

## Build
1. Android Studio (JDK 17 সহ) ইনস্টল করুন।
2. এই ZIP extract করে Android Studio-তে `PARVEX_ANDROID` folder খুলুন।
3. Gradle Sync করুন। Android SDK Platform 35 ইনস্টল থাকতে হবে।
4. Build > Build Bundle(s) / APK(s) > Build APK(s)।
5. Debug APK: `app/build/outputs/apk/debug/app-debug.apk`

## Firebase Push Notification — গুরুত্বপূর্ণ
Project-এ Firebase Messaging client dependency এবং notification receiver service রাখা হয়েছে; কিন্তু push notification production-ready করতে এখনও Firebase project configuration ও backend token delivery লাগবে:
1. Firebase Console-এ Android app `com.parvex.topup` যোগ করুন।
2. `google-services.json` ফাইল `app/` folder-এ রাখুন।
3. `app/build.gradle`-এ Google Services plugin line uncomment করুন এবং root plugin ইতিমধ্যে `build.gradle`-এ আছে।
4. Firebase Console থেকে FCM পরীক্ষা করতে পারবেন।
5. Production-এ প্রতিটি signed-in user's FCM token নিরাপদে PARVEX backend-এ register করতে হবে এবং admin action থেকে Firebase Admin SDK/HTTP v1 দিয়ে notification পাঠাতে হবে।

বর্তমান সরবরাহকৃত `server.js`-এ FCM device token registration বা admin push-send endpoint নেই। তাই Firebase config ও backend endpoints যোগ না করা পর্যন্ত app notification permission চাইবে এবং FCM service থাকবে, কিন্তু Admin থেকে বাস্তব push পাঠানো চালু হবে না। Firebase service account key কখনো Android app-এ রাখবেন না; শুধু server environment-এ রাখবেন।

## Website availability
App online website load করে। Render free service sleep/cold-start হলে প্রথম load-এ অপেক্ষা বা retry লাগতে পারে। Offline হলে retry screen দেখাবে; local HTML offline mode চালু নয়, কারণ website-এর `/rpc` API ও authenticated actions একই live server-এ থাকে।

## App identity
- App name: PARVEX TOP UP
- Package: com.parvex.topup
- URL: https://parvex-topup.onrender.com/
- Branding: supplied PARVEX logo/favicon
