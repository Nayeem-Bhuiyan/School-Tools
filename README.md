# ৯০ নং আউখাব সরকারি প্রাথমিক বিদ্যালয়

বাংলাদেশের একটি সরকারি প্রাথমিক বিদ্যালয়ের জন্য তৈরি বহু-পৃষ্ঠার স্থির ওয়েবসাইট। HTML, CSS এবং JavaScript ব্যবহার করা হয়েছে। Bootstrap 5, Bootstrap Icons এবং jQuery CDN থেকে লোড হয়। নিজস্ব নেভিগেশন, ট্যাব, অনুসন্ধান ও গ্যালারি আচরণের জন্য vanilla JavaScript রাখা হয়েছে।

## পৃষ্ঠা কাঠামো

- `index.html` — হোমপেজ
- `pages/about.html` — বিদ্যালয় পরিচিতি
- `pages/history.html` — ইতিহাস
- `pages/teachers.html` — শিক্ষক তথ্য
- `pages/committee.html` — স্কুল পরিচালনা কমিটি
- `pages/students.html` — শিক্ষার্থী তথ্য
- `pages/academic.html` — একাডেমিক তথ্য
- `pages/calendar.html` — শিক্ষা ক্যালেন্ডার
- `pages/notices.html` — অনুসন্ধান ও বিভাগ ফিল্টারসহ নোটিশ
- `pages/events.html` — অনুষ্ঠান, খোঁজ ও বিভাগ ফিল্টার
- `pages/gallery.html` — বিভাগ ফিল্টার ও লাইটবক্সসহ গ্যালারি
- `pages/publications.html` — প্রকাশনা
- `pages/contact.html` — যোগাযোগ
- `pages/print-center.html` — ট্যাবসহ প্রিন্টযোগ্য নথি কেন্দ্র
- `pages/notice-print.html` — নোটিশের প্রিন্টযোগ্য কপি
- `Prottoyon_potro.html` এবং `Sommanona-certificate.html` — সরবরাহকৃত সনদের আলাদা পৃষ্ঠা

## সম্পদ

- `assets/css/style.css` — রঙ, টাইপোগ্রাফি, বিন্যাস ও মোবাইল শৈলী
- `assets/js/data.js` — নমুনা নোটিশ, অনুষ্ঠান ও গ্যালারি তথ্য
- `assets/js/site.js` — নেভিগেশন, অনুসন্ধান, ফিল্টার, ট্যাব, লাইটবক্স, প্রিভিউ ও প্রিন্ট আচরণ
- `assets/images/gallery/` — প্রতিস্থাপনযোগ্য নমুনা SVG চিত্র
- `Logo.png`, `govt.webp`, `Lipishree Unicode.ttf` — বিদ্যালয়ের লোগো, সরকারি প্রতীক ও বাংলা ফন্ট

## তথ্য হালনাগাদ

নোটিশ, অনুষ্ঠান এবং গ্যালারির তালিকা `assets/js/data.js`-এ সম্পাদনা করুন। গ্যালারির আসল ছবি `assets/images/gallery/`-তে যোগ করে একই ফাইলে সংশ্লিষ্ট ছবি-পথ বদলান। শিক্ষক, কমিটি, ফোন, ইমেইল, শিক্ষার্থী সংখ্যা, প্রতিষ্ঠাবর্ষ এবং ক্যালেন্ডারের তারিখগুলো যাচাইযোগ্য placeholder হিসেবে রাখা হয়েছে। প্রকাশের আগে কর্তৃপক্ষের অনুমোদিত তথ্য দিয়ে এগুলো প্রতিস্থাপন করুন।

প্রিন্ট সেন্টারের নথির জন্য `pages/print-center.html`-এ নতুন কার্ড যোগ করুন। প্রতিটি কার্ডে Preview, Open এবং Print লিংক দিন। Print লিংকে নথির URL-এর শেষে `?print=1` যোগ করলে সরবরাহকৃত দুই সনদের মতো ব্রাউজার প্রিন্ট ডায়ালগ খুলবে। নথির নিজস্ব প্রিন্ট CSS রাখুন, যাতে সাইটের শৈলী সেখানে প্রভাব না ফেলে।

## চালানো ও প্রকাশ

`index.html` খুলে সাইট দেখা যায়। Bootstrap, Bootstrap Icons এবং jQuery-এর জন্য ইন্টারনেট সংযোগ দরকার। সাধারণ static hosting-এ পুরো ফোল্ডারের কাঠামো অপরিবর্তিত রেখে আপলোড করুন। কোনো server-side প্রযুক্তি নেই।

## তথ্য যাচাই

নমুনা নোটিশ ও অনুষ্ঠানের তারিখ, placeholders, personal names and contact details must be updated using school-approved information before publication. The supplied certificate text and design were retained. Print pages use A4 landscape or portrait settings as configured in each document.
