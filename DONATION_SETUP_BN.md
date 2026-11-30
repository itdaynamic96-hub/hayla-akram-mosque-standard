# দান ও অনুদান ব্যবস্থা — সেটআপ নির্দেশিকা

## প্রকাশিত কোডের কাজ
- `donation.html`: দানের খাত, পরিমাণ, বিকাশ/নগদ/রকেট/ব্যাংক/বাংলা QR, নির্দেশনা ও Transaction ID জমা।
- `donation-admin.html`: শুধু Mosque 20 Admins টিমের সদস্যদের জন্য পেমেন্ট অ্যাকাউন্ট কনফিগার ও জমা হওয়া অনুদান যাচাই।
- পেমেন্ট নম্বর ও QR `site_content` টেবিলের `donation-settings` row-এ থাকে; Admin Panel থেকেই সেট করা যায়।
- টাকা সরাসরি নির্বাচিত অ্যাকাউন্টে পাঠানো হয়। ওয়েবসাইট নিজে কোনো টাকা গ্রহণ করে না এবং Transaction ID যাচাই না করে অনুদানকে সফল বলে না।

## Appwrite Console-এ একবারের প্রয়োজনীয় কাজ
বর্তমান `site_content` টেবিলের public read permission অপরিবর্তিত রাখুন। দাতার ব্যক্তিগত তথ্য সেখানে রাখবেন না।

1. Appwrite Console → Project `shayla-akram-mosque-20` → Databases → `mosque20_db` → Create table.
2. Table ID: `donation_submissions`; name: `Donation Submissions`.
3. নিচের columns তৈরি করুন:
   - `donorName` — String, size 100, optional
   - `donorPhone` — String, size 24, required
   - `category` — String, size 80, required
   - `amount` — Integer, required
   - `paymentMethod` — String, size 20, required
   - `transactionId` — String, size 100, required
   - `note` — String, size 500, optional
   - `status` — String, size 20, required
4. Table permissions: **Any = Create only**; **Mosque 20 Admins Team = Read, Update**. Any-কে Read, Update বা Delete দেবেন না। Admin Team-কে প্রয়োজনে Delete দিতে পারেন, তবে ডিফল্টে প্রয়োজন নেই।
5. Row Security OFF রাখুন, যাতে table-level permissions কার্যকর হয়। কোনো public read permission দেবেন না।
6. Table ID `donation_submissions`-ই রাখুন। অন্য কোনো existing table-এর permission শিথিল করবেন না।

## লাইভে পেমেন্ট চালু
1. Admin Panel-এ লগইন করে `দান ব্যবস্থাপনা` পেজ খুলুন: `donation-admin.html`.
2. শুধুমাত্র মসজিদের প্রকৃত/অনুমোদিত বিকাশ, নগদ, রকেট ও ব্যাংক হিসাবের তথ্য দিন।
3. QR চালু করলে প্রকৃত বাংলা QR ছবির HTTPS URL দিন।
4. প্রতিটি চালু করা মাধ্যমের জন্য হিসাব নম্বর আবশ্যক। তারপর সেটিংস সংরক্ষণ ও প্রকাশ করুন।
5. একটি ছোট পরীক্ষামূলক অনুদান দিয়ে Transaction ID জমা দিন। Admin তালিকায় এলে পেমেন্ট অ্যাপ/ব্যাংক স্টেটমেন্টে মিলিয়ে তারপর Verified করুন।

## গুরুত্বপূর্ণ সীমাবদ্ধতা ও নিরাপত্তা
- এটি manual transfer + Transaction ID verification workflow; স্বয়ংক্রিয় bKash/Nagad/Rocket merchant API gateway নয়। স্বয়ংক্রিয় পেমেন্টের জন্য সংশ্লিষ্ট প্রতিষ্ঠানের অনুমোদিত merchant account, API credentials এবং server-side integration প্রয়োজন।
- Appwrite public Create-only table-এ spam প্রতিরোধের জন্য production পর্যায়ে server-side rate limit/CAPTCHA বা Appwrite Function যোগ করা উচিত। API key কখনো browser code-এ রাখবেন না।
- Donation submissions টেবিলে public read নেই; দাতার নাম/ফোন/Transaction ID কেবল অনুমোদিত Admin Team দেখতে পারবে।
