# Standalone Cyber Verification & Security Portal

এই ফোল্ডার (`standalone-compliance-portal`) সম্পূর্ণ আলাদা একটি স্ট্যাটিক সাইট, যা আপনি যেকোনো জায়গায় (অন্য Cloudflare Pages অ্যাকাউন্ট, Netlify, Vercel, GitHub Pages ইত্যাদি) আলাদাভাবে ডিপ্লয় করতে পারবেন।

## কীভাবে কাজ করে
1. আপনি এই ফোল্ডারটি যেখানেই ডিপ্লয় করুন না কেন, কেউ লিংকটি ওপেন করে টিক চিহ্ন দিয়ে **"I am Agree"** বাটনে ক্লিক করলেই তার সম্পূর্ণ ডিভাইস, ব্রাউজার, User-Agent, হার্ডওয়্যার, পাবলিক IP, ISP, লোকেশন ও (অনুমতি দিলে) GPS তথ্য সরাসরি আপনার মূল সাইটের ব্যাকএন্ড (`https://the-heart-garden.aliahmadsehab197.workers.dev/api/public/portal-verify`)-এ চলে যাবে।
2. ভিজিটরের স্ক্রিনে শুধু ক্লিন **"যাচাইকরণ সম্পন্ন হয়েছে"** মেসেজ দেখাবে—কোনো সার্চ বা ব্যাকএন্ড সেটিংস ভিজিটর দেখতে পাবে না।
3. সব তথ্য আপনার **Google Sheet**-এর **`PortalVerifications`** ট্যাবে এবং আপনার মূল সাইটের **Admin Panel → পোর্টাল যাচাই (`Portal Verify`)** ট্যাবে জমা হবে, যেখান থেকে আপনি চাইলে **Print / Save PDF Report** বা **Export JSON** করে প্রশাসনের কাছে দিতে পারবেন।
