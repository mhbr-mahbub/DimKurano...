# গ্রামের ডিম কুড়ানো — GitHub Actions APK build

## ফোন দিয়ে APK বানানো
1. GitHub-এ সাইন ইন করুন এবং নতুন repository তৈরি করুন (Public বা Private)।
2. এই ZIP-এর সব ফাইল repository-তে upload করুন (ZIP ফাইলটি সরাসরি repository-তে নয়; Extract করে ফাইলগুলো upload করুন)।
3. নিচের workflow ফাইলটি `.github/workflows/android.yml` নামে যোগ করুন।
4. Repository-এর Actions tab খুলে workflow run করুন।
5. Run সম্পন্ন হলে Artifacts থেকে `DimKuro-debug-apk` ডাউনলোড করুন। ZIP artifact-এর ভেতরে APK থাকবে।
