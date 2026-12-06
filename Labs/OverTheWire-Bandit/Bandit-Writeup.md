# OverTheWire Bandit — Levels 0–10

## Introduction

As part of my journey toward becoming a SOC Analyst, I started practicing Linux through the OverTheWire Bandit wargame.

Bandit is designed to teach Linux command-line skills through a series of small challenges. Each level introduces a different problem, requiring you to explore the system, understand how commands work, and find the information needed to move forward.

I worked through Levels 0–10, focusing on understanding the commands rather than simply copying solutions. Some challenges were straightforward, while others required me to look more closely at filenames, file properties, and the contents of files.

This write-up documents the commands I used, the problems I encountered, and what I learned along the way.

---

## Level 0 — Connecting to the Server

The first step was connecting to the Bandit server using SSH.

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

- `ssh`: Connects to a remote system securely.
- `bandit0`: The username used for the connection.
- `-p 2220`: Specifies the SSH port.

After connecting, I needed to locate and read the file containing the password for the next level.

```bash
pwd
ls
cat readme
```

- `pwd`: Displays the current working directory.
- `ls`: Lists files and directories in the current location.
- `cat`: Displays the contents of a file.

The password was stored in a file named `readme` in the home directory.

## Level 1 — Working with a File Named `-`

This level introduced an unusual filename: a single hyphen (`-`).

Simply running `cat -` would not work as expected because many Linux commands interpret a standalone hyphen as a special argument.

I used:

```bash
ls -l
cat ./-
```

Adding `./` tells the command to look for a file named `-` in the current directory instead of treating it as a special argument.

This was a small but useful lesson about how Linux handles filenames.

## Level 2 — Filenames Containing Spaces

The next challenge involved a filename containing spaces:

`--spaces in this filename--`

When filenames contain spaces, the shell may interpret each word as a separate argument unless the filename is handled correctly.

I used quotation marks to keep the filename together:

```bash
cat ./"--spaces in this filename--"
```

This allowed me to read the file without renaming it.

## Level 3 — Finding a Hidden File

In this level, the password was stored in a hidden file inside the `inhere` directory.

I first entered the directory and listed its contents:

```bash
cd inhere
ls
ls -la
```

The regular `ls` command did not show the hidden file. Using `-a` displayed hidden entries as well, while `-l` provided a detailed listing.

The hidden filename was:

`...Hiding-From-You`

I initially tried:

```bash
cat .Hiding-From-You
```

That did not work because the actual filename started with three dots, not one.

The correct command was:

```bash
cat ...Hiding-From-You
```

This level helped me understand that hidden files are not necessarily difficult to find; sometimes the important part is knowing how to display them.

## Level 4 — Identifying the Text File

This challenge contained several files, but only one was readable as ordinary text.

I entered the `inhere` directory and checked the file types:

```bash
cd inhere
ls
file ./*
```

- `file`: Identifies the type of a file based on its contents.
- `./*`: Applies the command to all entries in the current directory.

Most files were identified as `data`, while one file was identified as ASCII text:

`-file07`

I then read it using:

```bash
cat ./-file07
```

Again, `./` was useful because the filename started with a hyphen.

## Level 5 — Searching by File Properties

This level required finding a file with specific properties:

- It had to be a regular file.
- Its size had to be exactly 1033 bytes.
- It had to be readable.
- It could not be executable.

I used `find` to search through the directory structure:

```bash
find . -type f
find . -type f -size 1033c
find . -type f -size 1033c -readable ! -executable
```

The command became more specific with each condition:

- `find`: Searches for files and directories.
- `.`: Starts the search from the current directory.
- `-type f`: Restricts the results to regular files.
- `-size 1033c`: Matches files that are exactly 1033 bytes.
- `-readable`: Matches files readable by the current user.
- `! -executable`: Excludes files executable by the current user. The `!` means NOT.

The search returned:

```text
./maybehere07/.file2
```

I used `cat` to read the file and obtain the password.

## Level 6 — Searching Across the System

Unlike the previous level, this time the file could be located anywhere on the system.

The challenge provided three conditions:

- Owner: `bandit7`
- Group: `bandit6`
- Size: 33 bytes

I used:

```bash
find / -type f -size 33c -user bandit7 -group bandit6
```

A few new options were needed:

- `/`: Starts the search from the root directory, covering the filesystem.
- `-user bandit7`: Matches files owned by `bandit7`.
- `-group bandit6`: Matches files belonging to the `bandit6` group.

The command returned the following path:

```text
/var/lib/dpkg/info/bandit7.password
```

I read the file:

```bash
cat /var/lib/dpkg/info/bandit7.password
```

This level was useful because it combined several search conditions and showed how `find` can locate a file based on ownership, group, and size rather than its name.

## Level 7 — Searching for a Specific Word

This level provided a large text file named `data.txt`. The password was located on the same line as the word `millionth`.

I used:

```bash
grep "millionth" data.txt
```

- `grep`: Searches text for a specified pattern.
- `"millionth"`: The word I wanted to find.
- `data.txt`: The file being searched.

Instead of reading the entire file manually, `grep` returned the matching line directly.

## Level 8 — Finding the Only Unique Line

The next challenge involved a file containing many lines, but only one line appeared once.

I used:

```bash
sort data.txt | uniq -u
```

- `sort`: Sorts the lines in the file.
- `|`: Passes the output of one command to another.
- `uniq -u`: Displays lines that occur only once.

Sorting the file first was important because `uniq` checks consecutive lines. The combined command returned the unique line containing the password.

## Level 9 — Extracting Readable Text

This level involved a file containing data that was not entirely readable as normal text.

I used:

```bash
strings data.txt
```

- `strings`: Extracts sequences of printable characters from a file.

The output contained several readable strings. I looked through them and found the one associated with the password.

This was my first practical use of `strings`, a command that can also be useful when examining suspicious files during security investigations.

## Level 10 — Decoding Base64

The final level in this write-up provided a file containing Base64-encoded text.

I first checked the file:

```bash
cat data.txt
```

The contents looked like encoded text rather than an ordinary readable message.

I then decoded it:

```bash
base64 -d data.txt
```

- `base64`: Encodes or decodes data using Base64.
- `-d`: Enables decoding.

The decoded output revealed the password for the next level.

One important thing I learned here is that Base64 is an encoding method, not encryption. It changes how data is represented, but it does not protect the information with a secret key.

---

## What I Learned

Working through these ten levels gave me a better understanding of how to use the Linux command line in practice.

Some of the most useful things I learned were:

- Navigating directories and reading files.
- Handling filenames containing spaces, hyphens, and hidden characters.
- Identifying file types with `file`.
- Searching for files using multiple conditions with `find`.
- Searching through text using `grep`.
- Sorting data and identifying unique lines with `sort` and `uniq`.
- Extracting readable content using `strings`.
- Decoding Base64 data.

## Connection to SOC Analyst Work

These commands are useful beyond Linux exercises. They can also support everyday tasks in a SOC environment.

For example:

- `cat` helps inspect configuration files and log contents.
- `grep` helps search logs for specific events, usernames, IP addresses, or error messages.
- `find` helps locate files based on their names, locations, permissions, ownership, and other properties.
- `strings` can help identify readable information inside suspicious files.
- `sort` and `uniq` can help organize repeated log entries and identify unique values.
- `base64 -d` can help decode Base64-encoded content found in logs or other artifacts.

Completing Levels 0–10 was a good starting point. More importantly, I became more comfortable working in the terminal and understanding what each command does instead of relying on commands without knowing how they work.

---

# تحدي OverTheWire Bandit — المستويات 0–10

## المقدمة

كجزء من رحلتي نحو العمل كمحلل SOC، بدأت بالتدرب على Linux من خلال تحديات OverTheWire Bandit.

تعتمد Bandit على مجموعة من التحديات الصغيرة التي تساعد على تعلم استخدام سطر الأوامر في Linux. كل مستوى يقدم مشكلة مختلفة، ويحتاج منك استكشاف النظام وفهم طريقة عمل الأوامر للوصول إلى المعلومة المطلوبة.

عملت على المستويات من 0 إلى 10، وكان تركيزي على فهم الأوامر وطريقة استخدامها، وليس مجرد نسخ الحلول. بعض المستويات كانت مباشرة، بينما احتاجت مستويات أخرى إلى الانتباه لأسماء الملفات وخصائصها ومحتوياتها.

في هذا التوثيق أسجل الأوامر التي استخدمتها، والمشكلات التي واجهتها، وما تعلمته خلال هذه المستويات.

---

## Level 0 — الاتصال بالخادم

كانت البداية بالاتصال بخادم Bandit باستخدام SSH.

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

- `ssh`: يُستخدم للاتصال بنظام بعيد بشكل آمن.
- `bandit0`: اسم المستخدم المستخدم للاتصال.
- `-p 2220`: يحدد منفذ الاتصال.

بعد الاتصال، احتجت إلى معرفة موقعي داخل النظام وقراءة الملف الذي يحتوي على كلمة مرور المستوى التالي.

```bash
pwd
ls
cat readme
```

- `pwd`: يعرض مسار المجلد الحالي.
- `ls`: يعرض الملفات والمجلدات الموجودة في الموقع الحالي.
- `cat`: يعرض محتويات الملف.

كانت كلمة المرور موجودة داخل ملف باسم `readme` في المجلد الرئيسي للمستخدم.

## Level 1 — التعامل مع ملف اسمه `-`

في هذا المستوى واجهت اسم ملف غير معتاد، وهو شرطة واحدة (`-`).

استخدام `cat -` مباشرة لا يعمل بالطريقة المتوقعة؛ لأن كثيرًا من أوامر Linux تتعامل مع الشرطة المنفردة باعتبارها قيمة خاصة.

استخدمت:

```bash
ls -l
cat ./-
```

إضافة `./` توضح للأمر أن `-` هو اسم ملف موجود في المجلد الحالي، وليس قيمة خاصة.

كانت هذه ملاحظة بسيطة، لكنها مهمة لفهم طريقة تعامل Linux مع أسماء الملفات.

## Level 2 — أسماء الملفات التي تحتوي على مسافات

في هذا المستوى كان اسم الملف يحتوي على مسافات:

`--spaces in this filename--`

عندما يحتوي اسم الملف على مسافات، قد يتعامل Shell مع كل كلمة باعتبارها قيمة منفصلة، ما لم نحدد الاسم بطريقة صحيحة.

استخدمت علامات الاقتباس للحفاظ على اسم الملف كاملًا:

```bash
cat ./"--spaces in this filename--"
```

وبذلك تمكنت من قراءة الملف دون الحاجة إلى تغيير اسمه.

## Level 3 — العثور على ملف مخفي

في هذا المستوى كانت كلمة المرور موجودة داخل ملف مخفي في مجلد `inhere`.

بدأت بالدخول إلى المجلد وعرض محتوياته:

```bash
cd inhere
ls
ls -la
```

لم يعرض الأمر `ls` العادي الملف المخفي. استخدام `-a` أظهر الملفات المخفية أيضًا، بينما أضاف `-l` تفاصيل أكثر عن الملفات.

كان اسم الملف المخفي:

`...Hiding-From-You`

في البداية جربت:

```bash
cat .Hiding-From-You
```

لكن الأمر لم يعمل؛ لأن الاسم الحقيقي يبدأ بثلاث نقاط وليس نقطة واحدة.

الأمر الصحيح كان:

```bash
cat ...Hiding-From-You
```

تعلمت من هذا المستوى أن العثور على الملفات المخفية لا يتطلب بالضرورة خطوات معقدة، وإنما معرفة الطريقة الصحيحة لعرضها والانتباه إلى اسم الملف.

## Level 4 — تحديد الملف النصي

احتوى هذا المستوى على عدة ملفات، لكن ملفًا واحدًا فقط كان قابلًا للقراءة كنص عادي.

دخلت إلى مجلد `inhere` وفحصت أنواع الملفات:

```bash
cd inhere
ls
file ./*
```

- `file`: يحدد نوع الملف اعتمادًا على محتوياته.
- `./*`: يطبق الأمر على جميع العناصر الموجودة في المجلد الحالي.

ظهرت معظم الملفات بنوع `data`، بينما ظهر ملف واحد بنوع ASCII text:

`-file07`

بعد ذلك قرأت محتواه:

```bash
cat ./-file07
```

استخدام `./` هنا كان مهمًا مرة أخرى؛ لأن اسم الملف يبدأ بشرطة.

## Level 5 — البحث باستخدام خصائص الملفات

في هذا المستوى كان المطلوب العثور على ملف يطابق مجموعة من الشروط:

- أن يكون ملفًا عاديًا.
- أن يكون حجمه 1033 بايت بالضبط.
- أن يكون قابلًا للقراءة.
- ألا يكون قابلًا للتنفيذ.

استخدمت الأمر `find` للبحث داخل المجلدات:

```bash
find . -type f
find . -type f -size 1033c
find . -type f -size 1033c -readable ! -executable
```

أصبحت عملية البحث أكثر تحديدًا مع كل شرط:

- `find`: يبحث عن الملفات والمجلدات.
- `.`: يبدأ البحث من المجلد الحالي.
- `-type f`: يحصر النتائج في الملفات العادية.
- `-size 1033c`: يبحث عن الملفات التي يبلغ حجمها 1033 بايت بالضبط.
- `-readable`: يشترط أن يكون الملف قابلًا للقراءة بواسطة المستخدم الحالي.
- `! -executable`: يستبعد الملفات القابلة للتنفيذ بواسطة المستخدم الحالي. الرمز `!` يعني NOT.

كانت نتيجة البحث:

```text
./maybehere07/.file2
```

بعد ذلك استخدمت `cat` لقراءة الملف والحصول على كلمة المرور.

## Level 6 — البحث في كامل النظام

على عكس المستوى السابق، كان الملف المطلوب في هذا المستوى موجودًا في مكان غير محدد داخل النظام.

أعطى التحدي ثلاثة شروط للبحث:

- المالك: `bandit7`
- المجموعة: `bandit6`
- الحجم: 33 بايت

استخدمت الأمر التالي:

```bash
find / -type f -size 33c -user bandit7 -group bandit6
```

هنا ظهرت خيارات جديدة:

- `/`: يبدأ البحث من جذر النظام، وبالتالي يشمل نظام الملفات.
- `-user bandit7`: يبحث عن الملفات المملوكة للمستخدم `bandit7`.
- `-group bandit6`: يبحث عن الملفات التابعة للمجموعة `bandit6`.

أظهر البحث المسار التالي:

```text
/var/lib/dpkg/info/bandit7.password
```

ثم قرأت الملف:

```bash
cat /var/lib/dpkg/info/bandit7.password
```

كان هذا المستوى مفيدًا لأنه جمع عدة شروط في أمر واحد، وأوضح كيف يمكن استخدام `find` للوصول إلى ملف بناءً على المالك والمجموعة والحجم بدلًا من البحث عن اسمه فقط.

## Level 7 — البحث عن كلمة محددة

في هذا المستوى كان لدينا ملف نصي كبير باسم `data.txt`، وكانت كلمة المرور موجودة في السطر الذي يحتوي على كلمة `millionth`.

استخدمت:

```bash
grep "millionth" data.txt
```

- `grep`: يبحث داخل النصوص عن نمط محدد.
- `"millionth"`: الكلمة التي أريد البحث عنها.
- `data.txt`: الملف الذي يتم البحث بداخله.

بدلًا من قراءة الملف كاملًا يدويًا، أعاد `grep` السطر المطابق مباشرة.

## Level 8 — العثور على السطر الذي يظهر مرة واحدة

احتوى الملف في هذا المستوى على عدد كبير من الأسطر، لكن سطرًا واحدًا فقط ظهر مرة واحدة.

استخدمت:

```bash
sort data.txt | uniq -u
```

- `sort`: يرتب الأسطر الموجودة في الملف.
- `|`: يمرر ناتج أمر إلى أمر آخر.
- `uniq -u`: يعرض الأسطر التي تظهر مرة واحدة فقط.

كان ترتيب الملف أولًا خطوة مهمة؛ لأن `uniq` يفحص الأسطر المتجاورة. أعاد الأمر المدمج السطر الوحيد الذي يحتوي على كلمة المرور.

## Level 9 — استخراج النصوص القابلة للقراءة

في هذا المستوى كان الملف يحتوي على بيانات لا يمكن قراءتها بالكامل كنص عادي.

استخدمت:

```bash
strings data.txt
```

- `strings`: يستخرج سلاسل الأحرف القابلة للطباعة من الملف.

ظهرت عدة أسطر نصية، وبدأت بمراجعتها حتى عثرت على السطر المرتبط بكلمة المرور.

كانت هذه أول تجربة عملية لي مع `strings`، وهو أمر يمكن أن يكون مفيدًا أيضًا عند فحص الملفات المشبوهة أثناء التحقيقات الأمنية.

## Level 10 — فك ترميز Base64

قدم هذا المستوى ملفًا يحتوي على نص مشفر باستخدام ترميز Base64.

بدأت بفحص محتويات الملف:

```bash
cat data.txt
```

بدت المحتويات كنص مرمّز بدلًا من رسالة مقروءة بشكل طبيعي.

بعد ذلك استخدمت أمر فك الترميز:

```bash
base64 -d data.txt
```

- `base64`: يستخدم لترميز البيانات أو فك ترميزها باستخدام Base64.
- `-d`: يفعّل عملية فك الترميز.

أظهرت النتيجة بعد فك الترميز كلمة المرور المطلوبة للمستوى التالي.

ومن أهم ما تعلمته هنا أن Base64 هو أسلوب ترميز (Encoding) وليس تشفيرًا (Encryption). فهو يغير طريقة تمثيل البيانات، لكنه لا يحميها باستخدام مفتاح سري.

---

## ماذا تعلمت؟

ساعدني العمل على هذه المستويات العشرة في تحسين فهمي لطريقة استخدام سطر الأوامر في Linux بشكل عملي.

ومن أبرز المهارات التي تعلمتها:

- التنقل بين المجلدات وقراءة الملفات.
- التعامل مع أسماء الملفات التي تحتوي على مسافات أو شرطات أو أحرف مخفية.
- معرفة نوع الملفات باستخدام `file`.
- البحث عن الملفات باستخدام شروط متعددة مع `find`.
- البحث داخل النصوص باستخدام `grep`.
- ترتيب البيانات والعثور على الأسطر الفريدة باستخدام `sort` و`uniq`.
- استخراج النصوص القابلة للقراءة باستخدام `strings`.
- فك ترميز بيانات Base64.

## ارتباط هذه المهارات بعمل SOC Analyst

هذه الأوامر ليست مفيدة في تحديات Linux فقط، بل يمكن الاستفادة منها في المهام اليومية داخل بيئة SOC.

على سبيل المثال:

- `cat` يساعد في فحص ملفات الإعدادات ومحتويات سجلات النظام.
- `grep` يساعد في البحث داخل السجلات عن أحداث محددة أو أسماء مستخدمين أو عناوين IP أو رسائل أخطاء.
- `find` يساعد في تحديد مواقع الملفات بناءً على أسمائها أو مساراتها أو صلاحياتها أو مالكها.
- `strings` قد يساعد في استخراج معلومات مقروءة من الملفات المشبوهة.
- `sort` و`uniq` يساعدان في ترتيب سجلات متكررة وتحديد القيم الفريدة.
- `base64 -d` يساعد في فك ترميز المحتوى الذي قد يظهر في السجلات أو غيرها من الأدلة الرقمية.

كان إكمال المستويات من 0 إلى 10 بداية جيدة بالنسبة لي. والأهم أنني أصبحت أكثر ارتياحًا في التعامل مع Terminal، وصرت أفهم وظيفة الأوامر التي أستخدمها بدلًا من تنفيذها دون معرفة طريقة عملها.
