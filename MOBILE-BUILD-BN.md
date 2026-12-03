# মোবাইল দিয়ে APK Build (GitHub Actions)

এই প্রজেক্টে `.github/workflows/build-apk.yml` যোগ করা হয়েছে। GitHub-এর ক্লাউড কম্পিউটার APK তৈরি করবে; ফোনে Android Studio লাগবে না।

১. ZIP Extract করে `PARVEX_ANDROID` ফোল্ডারের ভেতরের সব ফাইল GitHub repository-তে আপলোড করুন (repository root-এ `app`, `build.gradle`, `settings.gradle`, `.github` থাকবে)।
২. GitHub repository-তে Actions tab খুলুন।
৩. `Build PARVEX TOP UP APK` workflow নির্বাচন করুন।
৪. `Run workflow` চাপুন।
৫. Build শেষ হলে workflow run-এর নিচে `Artifacts` থেকে `PARVEX-TOP-UP-debug-APK` ডাউনলোড করুন।
৬. ZIP extract করে `app-debug.apk` ফোনে ইনস্টল করুন।

প্রথমবার GitHub account-এ sign in করতে হবে। Repository Public অথবা Private হতে পারে। Android-এ ইনস্টল করার সময় Play Protect/unknown-app permission চাইতে পারে।

এটি debug APK; নিজের ডিভাইসে পরীক্ষা করার জন্য। Play Store বা production distribution-এর জন্য release signing/keystore আলাদা করে সেট করতে হবে। Firebase push notification-এর জন্য Firebase project config ও server-side FCM integration এখনও প্রয়োজন।
