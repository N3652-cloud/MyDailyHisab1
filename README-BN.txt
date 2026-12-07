My Daily হিসাব - Android APK তৈরির প্রজেক্ট

কম্পিউটার ছাড়াই ফোন থেকে APK বানানোর সহজ উপায় (GitHub Actions):

১. GitHub.com-এ ফোনের Chrome দিয়ে একটি অ্যাকাউন্ট খুলুন বা লগইন করুন।
২. New repository তৈরি করুন (যেমন: my-daily-hisab)। Public বা Private যেকোনোটি হতে পারে।
৩. ZIP ফাইলটি Extract করে এর ভেতরের সব ফাইল ও .github ফোল্ডারসহ repository-তে আপলোড করুন।
৪. Repository-র Actions ট্যাবে যান।
৫. বাম পাশে "Build My Daily Hisab APK" নির্বাচন করুন।
৬. "Run workflow" চাপুন এবং আবার সবুজ Run workflow বোতাম চাপুন।
৭. বিল্ড শেষ হলে সেই workflow run খুলে নিচের Artifacts থেকে
   "MyDailyHisab-debug-apk" ডাউনলোড করুন।
৮. ZIP extract করে app-debug.apk খুলুন। Android চাইলে ওই উৎস থেকে
   অ্যাপ ইনস্টল করার অনুমতি দিন।

দ্রষ্টব্য:
- এই ZIP-এ সোর্স প্রজেক্ট ও GitHub Actions workflow আছে; APK আগে থেকে তৈরি নেই।
- GitHub-এ অ্যাকাউন্ট ও ইন্টারনেট লাগবে।
- Android নিরাপত্তা সতর্কতা এলে শুধু নিজের তৈরি APK এবং নিজের repository যাচাই করে ইনস্টল করুন।
- অ্যাপের হিসাব ফোনের অ্যাপের নিজস্ব স্টোরেজে থাকে। অ্যাপ uninstall করলে ডেটা মুছে যেতে পারে; CSV/JSON ব্যাকআপ রাখুন।
