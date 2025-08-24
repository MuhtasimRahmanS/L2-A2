1. What is PostgreSQL?

PostgreSQL একটি শক্তিশালী, ওপেন-সোর্স রিলেশনাল ডেটাবেজ ম্যানেজমেন্ট সিস্টেম (RDBMS)। এটি Structured Query Language (SQL) সমর্থন করে এবং বড় পরিমাণ ডেটা সংরক্ষণ ও পরিচালনার জন্য ব্যবহৃত হয়। PostgreSQL খুবই নির্ভরযোগ্য, নিরাপদ এবং জটিল কোয়েরি, ট্রানজ্যাকশন ও ডেটা ইন্টিগ্রিটি বজায় রাখতে সক্ষম।

2. What is the purpose of a database schema in PostgreSQL?

Schema হচ্ছে ডেটাবেজের ভেতরে একটি লজিক্যাল কন্টেইনার বা namespace, যেখানে টেবিল, ভিউ, ফাংশন ইত্যাদি রাখা হয়। এর মূল উদ্দেশ্য হলো—

ডেটা ও অবজেক্টকে আলাদা করে সংগঠিত করা।

একাধিক ইউজার ও অ্যাপ্লিকেশন সহজে ম্যানেজ করা।

নামের সংঘর্ষ (naming conflict) এড়ানো।

3. Explain the Primary Key and Foreign Key concepts in PostgreSQL.

Primary Key: একটি টেবিলের এমন একটি কলাম বা কলামের সমষ্টি যা প্রতিটি রো-কে অনন্যভাবে (unique) শনাক্ত করে। এটি কখনোই null হতে পারে না।

Foreign Key: একটি টেবিলের এমন একটি কলাম বা কলামের সেট যা অন্য একটি টেবিলের Primary Key কে রেফার করে। এটি দুটি টেবিলের মধ্যে সম্পর্ক (relationship) তৈরি করে।

4. What is the difference between the VARCHAR and CHAR data types?

VARCHAR(n): পরিবর্তনশীল দৈর্ঘ্যের স্ট্রিং, সর্বোচ্চ n ক্যারেক্টার রাখা যায়। যদি কম ক্যারেক্টার দেওয়া হয় তবে অতিরিক্ত স্পেস নেওয়া হয় না।

CHAR(n): নির্দিষ্ট দৈর্ঘ্যের স্ট্রিং। যদি কম ক্যারেক্টার দেওয়া হয় তবে বাকিটা স্পেস দিয়ে পূরণ করা হয়।

5. Explain the purpose of the WHERE clause in a SELECT statement.

WHERE clause ব্যবহার করা হয় ডেটাবেজ থেকে নির্দিষ্ট শর্ত অনুযায়ী ডেটা বাছাই করার জন্য।
উদাহরণ:

SELECT \* FROM students WHERE age > 18;

এখানে কেবলমাত্র যেসব ছাত্রের বয়স ১৮ এর বেশি, তাদের তথ্য দেখানো হবে।
