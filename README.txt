TARABARIA WEATHER PRO V2
========================

প্রকাশ করার নিয়ম (GitHub Pages):
1) ZIP Extract করুন।
2) Extract করা ফোল্ডারের ভেতরের সব ফাইল/ফোল্ডার (index.html, manifest.webmanifest, sw.js, icons) আপনার GitHub repository-র মূল জায়গায় আপলোড করুন।
3) পুরোনো index.html, manifest.webmanifest, sw.js এবং icons ফোল্ডারের icon ফাইলগুলো Replace করুন।
4) Commit changes করুন। GitHub Pages প্রকাশ করতে কয়েক মিনিট সময় নিতে পারে।
5) সাইট Chrome-এ খুলে Refresh করুন। পুরোনো অ্যাপ দেখালে Chrome-এ সাইটের cache clear করে আবার খুলুন বা হোম স্ক্রিনের অ্যাপ বন্ধ করে খুলুন।

সুবিধা:
- বর্তমান আবহাওয়া, অনুভূত তাপমাত্রা, আর্দ্রতা, বাতাস, চাপ, মেঘ, বৃষ্টিপাত
- ২৪ ঘণ্টার পূর্বাভাস ও ৭ দিনের পূর্বাভাস
- বৃষ্টির সম্ভাবনা, সূর্যোদয়/সূর্যাস্ত ও UV সূচক ডেটা API-তে চাওয়া হয় (বর্তমান UI-তে সূর্যোদয়/UV আলাদা করে দেখানো হয়নি)
- এলাকা সার্চ, GPS লোকেশন, Celsius/Fahrenheit, Dark mode
- Air quality (US AQI, PM2.5, PM10)
- Service worker cache ও নতুন সংস্করণ নোটিস
- প্রতি ১৫ মিনিটে refresh

গুরুত্বপূর্ণ:
- এটি GitHub Pages-এর জন্য static PWA; আলাদা ব্যক্তিগত backend/server নয়।
- GitHub-এ নতুন ফাইল Commit করলেই Pages পুনরায় publish করে। ওয়েবসাইট নিজে GitHub-এ কোড লিখতে পারে না।
- Live weather এবং air quality Open-Meteo API থেকে আসে; ইন্টারনেট লাগবে।
- আবহাওয়ার তথ্য আনুমানিক পূর্বাভাস, সরকারি জরুরি সতর্কবার্তার বিকল্প নয়।
- Tarabaria default coordinates আনুমানিক; GPS বোতাম ব্যবহার করলে ফোনের বর্তমান অবস্থান দেখাবে।
- Public repository হলে ফাইলগুলো সবাই দেখতে পারে। কোনো password/API secret এখানে রাখবেন না।
