CREATIVE ZONE — PROFESSIONAL PROJECT HANDOVER
==============================================

এই প্যাকেজে আছে:
- index.html: বর্তমান Creative Zone ওয়েবসাইট
- Product Image Manager, Home Banner ও Logo Manager (default CZ PNG logo included; admin can replace it)
- Product image এবং sample image ব্যবস্থাপনা
- Search, category filter, cart, wishlist
- WhatsApp checkout
- Product card-এ average star rating ও review count
- Review form এবং order tracking-এর browser-local demo
- supabase/schema.sql: ভবিষ্যৎ cloud database-এর জন্য SQL starter schema

গুরুত্বপূর্ণ সীমাবদ্ধতা — আগে পড়ুন
---------------------------------
বর্তমান index.html একটি static single-file website। অর্ডার, review, account,
product এবং image data browser-এর localStorage-এ রাখা হয়। অর্থাৎ:
1. একজন ক্রেতার review অন্য ক্রেতার ফোনে নিজে থেকে দেখা যাবে না।
2. ক্রেতার order অন্য device-এর Admin Dashboard-এ sync হবে না।
3. Browser data clear করলে সেই device-এর local data হারাতে পারে।
4. বর্তমান demo PIN-ভিত্তিক Admin login production নিরাপত্তা নয়।

এ কারণে এই ZIP-কে সম্পূর্ণ cloud-connected production store বলা হচ্ছে না।
Cloud order/review/admin system চালু করতে Supabase project, Auth, Row Level
Security (RLS), এবং website-এর JavaScript integration সম্পন্ন করতে হবে।
শুধু SQL ফাইল যোগ করলেই website database-এ যুক্ত হয় না।

Vercel-এ deploy
---------------
1. ZIP extract করুন।
2. index.html-কে project root-এ রাখুন।
3. Vercel-এ project import/upload করে Deploy করুন।
4. Deploy শেষে live URL খুলে Home, search, category, cart, details,
   sample images, rating form ও WhatsApp checkout পরীক্ষা করুন।
5. Browser localStorage-এর ডেটা আলাদা device-এ sync হবে না—এটি expected
   যতক্ষণ না cloud integration করা হচ্ছে।

নিজের WhatsApp নম্বর
--------------------
index.html-এ STORE_WHATSAPP সেটিংটি যাচাই করুন। নম্বরটি country code-সহ
লিখতে হয়, + বা space ছাড়া। নিজের নম্বর কারও সঙ্গে public-এ শেয়ার করবেন না।

Cloud database চালুর পরবর্তী ধাপ
-------------------------------
1. Supabase-এ নতুন project তৈরি করুন।
2. SQL Editor-এ supabase/schema.sql চালান।
3. Supabase Project URL এবং publishable/anon key নিন।
4. Admin-এর জন্য Supabase Auth account তৈরি করুন এবং schema-র নির্দেশনা
   অনুযায়ী admin role দিন।
5. Website code-এ Supabase client integration, sign-in, product/order/review
   CRUD এবং storage upload যুক্ত করতে হবে।
6. RLS policies test না করে public launch করবেন না।

কখনোই service_role key বা database password browser-side HTML/JavaScript-এ
রাখবেন না। এগুলো গোপন server-side secret।


এই কাস্টমাইজেশনে যোগ হয়েছে
--------------------------
- Admin password field-এ password mask করা হয়েছে; পেজে PIN-এর লেখা/ইঙ্গিত দেখানো হয় না।
- Frontend-এ PIN plain text হিসেবে রাখা হয়নি; salted SHA-256 hash check ব্যবহার করা হয়েছে।
- গুরুত্বপূর্ণ নিরাপত্তা সীমাবদ্ধতা: এটি এখনও static frontend demo। Hash browser code-এ থাকে এবং 4-digit PIN brute-force করা সম্ভব; JavaScript/DevTools দিয়েও client-side admin access bypass করা যায়। তাই production-এ গোপন Admin login নিশ্চিত করতে Supabase Auth + server-side role/RLS integration আবশ্যক।
- প্রতিটি built-in practical পণ্যে বিষয়বস্তুর বিস্তারিত যোগ হয়েছে; Admin Panel-এর product form থেকে Practical Details সম্পাদনা করা যায়।
- Home page-এ bKash, Nagad, Binance payment information এবং Privacy Policy যুক্ত হয়েছে।
- CZ logo-এর transparent PNG ফাইল `cz-logo.png` হিসেবে যুক্ত হয়েছে। Admin Panel থেকে নতুন PNG upload করে logo বদলানো যাবে।
- bKash/Nagad নম্বর ও Binance Pay ID ZIP-এ দেওয়া হয়নি, কারণ প্রকৃত payment credentials সরবরাহ করা হয়নি। টাকা পাঠানোর আগে WhatsApp Support থেকে সঠিক তথ্য নিশ্চিত করতে বলা হয়েছে।
