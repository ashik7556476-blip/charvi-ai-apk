# CHARVI Android Gemini + Phone/Cloud Memory

## Build APK

GitHub repository-তে এই project upload করুন। তারপর Actions → `Build CHARVI Android APK` → Run workflow চাপুন। Build সফল হলে `CHARVI-debug-apk` artifact download করুন। এই ZIP-এ আগে থেকে compiled APK নেই।

## Connect Master Admin

1. অ্যাপ খুলে deployed Master Admin API URL দিন (শেষে `/` না দিলেও হবে)।
2. Owner/Admin panel থেকে তৈরি করা one-time Activation Password দিন।
3. Android app নিজস্ব Android installation ID পাঠায়; server প্রথম activation-এ code-টি ওই device-এর সঙ্গে bind করে।
4. সফল হলে app access token সংরক্ষণ করে Gemini chat ও Cloud Memory ব্যবহার করবে।

## Notes

- Device identity Android `ANDROID_ID` থেকে তৈরি; factory reset, profile changes বা কিছু OEM আচরণে এটি বদলাতে পারে।
- Cloud Memory server-এ merge করা হয়; Phone memory SharedPreferences-এ থাকে।
- এই build-এ Camera preview, continuous microphone listening, notification reading, accessibility-based control বা full background assistant এখনো বাস্তবায়িত নয়। Android permission/API এবং ব্যবহারকারীর স্পষ্ট অনুমতি ছাড়া এগুলো কাজ করবে না।
