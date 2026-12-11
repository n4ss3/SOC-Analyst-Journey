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













# Level 11 → 12 — ROT13

## Level Goal

The password for the next level is stored in the file `data.txt`. All lowercase and uppercase letters have been rotated by 13 positions.

The goal is to reverse this transformation using ROT13 and retrieve the password.

### 1. Understanding ROT13

ROT13 is a simple letter substitution technique. Each letter is replaced with the letter 13 positions ahead in the English alphabet.

Examples:

- A → N
- B → O
- C → P
- M → Z
- N → A
- O → B
- Z → M

ROT13 works in both directions. Applying it twice returns the original text.

### 2. Reading the File

The file containing the encoded text was `data.txt`.

I used `cat` to display its contents and `tr` to translate the characters.

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

Command explanation:

- `cat data.txt`: Displays the contents of the file.
- `|`: Pipe operator. Sends the output of the first command to the next command.
- `tr`: Short for translate. It replaces characters with other characters.
- `A-Za-z`: Represents all uppercase and lowercase English letters.
- `N-ZA-Mn-za-m`: Defines the replacement character sequence for ROT13.

The hyphen (`-`) represents a character range.

For example:

- `A-Z`: All uppercase letters from A to Z.
- `N-Z`: Letters from N to Z.
- `A-M`: Letters from A to M.
- `a-z`: All lowercase letters from a to z.

The first character set is mapped position by position to the second character set.

### 3. Retrieving the Password

The command translated the encoded text and displayed the original content.


### What I Learned

- ROT13: A letter substitution technique that shifts each letter by 13 positions.
- `tr`: A Linux command used to translate or replace characters.
- Pipe (`|`): Passes the output of one command as input to another.
- Character Ranges: Using ranges such as `A-Z` and `a-z` to represent character sets.
- ROT13 is reversible by applying the same transformation again.

---

# المستوى 11 → 12 — ROT13

## هدف المستوى

كلمة مرور المستوى التالي موجودة داخل الملف `data.txt`. تم تدوير جميع الأحرف الإنجليزية الكبيرة والصغيرة بمقدار 13 مرتبة.

الهدف هو عكس هذا التحويل باستخدام تقنية ROT13 واستخراج كلمة المرور.

### 1. فهم ROT13

ROT13 هي تقنية بسيطة لاستبدال الأحرف. يتم استبدال كل حرف بالحرف الذي يبعد عنه 13 مرتبة في الأبجدية الإنجليزية.

أمثلة:

- A تتحول إلى N.
- B تتحول إلى O.
- C تتحول إلى P.
- M تتحول إلى Z.
- N تتحول إلى A.
- O تتحول إلى B.
- Z تتحول إلى M.

تعمل ROT13 في الاتجاهين؛ فتطبيقها مرتين يعيد النص الأصلي.

### 2. قراءة الملف

كان الملف الذي يحتوي على النص المشفر هو `data.txt`.

استخدمت الأمر `cat` لعرض محتوياته، والأمر `tr` لتحويل الأحرف.

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

شرح الأمر:

- `cat data.txt`: يعرض محتويات الملف.
- `|`: يسمى Pipe، وينقل مخرجات الأمر الأول إلى الأمر التالي.
- `tr`: اختصار Translate، ويستخدم لاستبدال الأحرف بأحرف أخرى.
- `A-Za-z`: يمثل جميع الأحرف الإنجليزية الكبيرة والصغيرة.
- `N-ZA-Mn-za-m`: يحدد ترتيب الأحرف البديلة المستخدمة في ROT13.

الشرطة (`-`) تعني نطاقًا متتابعًا من الأحرف.

أمثلة:

- `A-Z`: جميع الأحرف الكبيرة من A إلى Z.
- `N-Z`: الأحرف من N إلى Z.
- `A-M`: الأحرف من A إلى M.
- `a-z`: جميع الأحرف الصغيرة من a إلى z.

يتم استبدال كل حرف في المجموعة الأولى بالحرف المقابل له في المجموعة الثانية حسب ترتيبه.

### 3. استخراج كلمة المرور

قام الأمر بتحويل النص المشفر وعرض محتواه الأصلي.



### ماذا تعلمت؟

- ROT13: تقنية لاستبدال الأحرف عن طريق تدويرها 13 مرتبة.
- `tr`: أمر في Linux يستخدم لتحويل الأحرف أو استبدالها.
- Pipe (`|`): ينقل مخرجات أمر لتكون مدخلات لأمر آخر.
- Character Ranges: استخدام نطاقات مثل `A-Z` و`a-z` لتمثيل مجموعات الأحرف.
- يمكن عكس ROT13 بتطبيق التحويل نفسه مرة أخرى.

---

# Level 12 → 13 — Working with Hexdumps and Compressed Files

## Level Goal

The password for the next level is stored in `data.txt`, which is a Hexdump of a file that has been repeatedly compressed using different formats.

The goal is to reverse the Hexdump, identify each compression format, and extract the data until reaching the password.

### 1. Preparing a Temporary Working Directory

I first checked the files in the home directory:

```bash
ls -la
```

The file `data.txt` was owned by `bandit13` and belonged to the `bandit12` group.

I tried creating an output file in the home directory, but received a `Permission denied` error.

I checked the directory permissions:

```bash
ls -ld
```

The directory was owned by `root`, and the current user did not have write permission.

I moved to `/tmp`:

```bash
cd /tmp
```

Then created a temporary directory:

```bash
mktemp -d
```

The command generated this directory:

```text
/tmp/tmp.OzMysOnGSb
```

I copied the original file into it:

```bash
cp ~/data.txt /tmp/tmp.OzMysOnGSb/
```

Then entered the temporary directory:

```bash
cd /tmp/tmp.OzMysOnGSb
```

This allowed me to work on a copy without modifying the original file.

### 2. Reversing the Hexdump

I checked the file type:

```bash
file data.txt
```

The result was:

```text
data.txt: ASCII text
```

The file contained a Hexdump rather than the original binary data.

I used `xxd` to reverse the Hexdump:

```bash
xxd -r data.txt data.bin
```

- `xxd`: A tool for viewing and converting hexadecimal data.
- `-r`: Reverses a Hexdump back into its original binary data.
- `data.txt`: The input file.
- `data.bin`: The output file.

I checked the resulting file:

```bash
file data.bin
```

The output identified it as Gzip-compressed data.

### 3. First Gzip Layer

I initially tried:

```bash
gzip -d data.bin
```

However, the command returned:

```text
gzip: data.bin: unknown suffix -- ignored
```

I used the `-S` option to specify the existing suffix:

```bash
gzip -d -S .bin data.bin
```

- `-d`: Decompresses the file.
- `-S .bin`: Specifies the suffix used by the input file.

The resulting file was named `data`.

I checked its type:

```bash
file data
```

The result showed Bzip2-compressed data.

### 4. First Bzip2 Layer

I initially tried using the `-S` option with Bzip2:

```bash
bzip2 -d -S . data
```

However, Bzip2 does not support this option.

Instead, I used:

```bash
bzip2 -dc data > data2
```

- `-d`: Decompresses the data.
- `-c`: Sends the decompressed output to Standard Output.
- `>`: Redirects the output into a file.
- `data2`: The output filename.

I checked the resulting file:

```bash
file data2
```

It was identified as Gzip-compressed data.

### 5. Second Gzip Layer

I decompressed the file and saved the output under a new name:

```bash
gzip -dc data2 > data3
```

Then checked its type:

```bash
file data3
```

The result was:

```text
data3: POSIX tar archive (GNU)
```

This introduced another format: TAR.

### 6. First TAR Archive

I extracted the archive:

```bash
tar -xf data3
```

- `tar`: The archive management utility.
- `-x`: Extracts files from an archive.
- `-f`: Specifies the archive filename.

I listed the files:

```bash
ls -l
```

A new file appeared:

```text
data5.bin
```

I checked it:

```bash
file data5.bin
```

It was another TAR archive.

### 7. Second TAR Archive

I extracted the second archive:

```bash
tar -xf data5.bin
```

Then used:

```bash
ls -lt
```

The `-t` option sorts files by modification time, showing the most recently modified files first.

A new file appeared:

```text
data6.bin
```

### 8. Second Bzip2 Layer

I identified the file:

```bash
file data6.bin
```

The result showed Bzip2-compressed data.

I decompressed it:

```bash
bzip2 -dc data6.bin > data7
```

Then checked the output:

```bash
file data7
```

The result identified another TAR archive.

### 9. Third TAR Archive

I extracted it:

```bash
tar -xf data7
```

Then listed the files:

```bash
ls -lt
```

A new file appeared:

```text
data8.bin
```

### 10. Third Gzip Layer

I checked the new file:

```bash
file data8.bin
```

It was identified as Gzip-compressed data.

I decompressed it:

```bash
gzip -dc data8.bin > data9
```

Then checked the resulting file:

```bash
file data9
```

The output was:

```text
data9: ASCII text
```

This indicated that the repeated compression layers had been removed.

### 11. Retrieving the Password

Finally, I displayed the contents:

```bash
cat data9
```

The output contained the password for the next level:

```text
qQYQiHOBPR8zR61qxYqX45quvihF2uzk
```

This password was used to connect to `bandit13`.

### Compression and Extraction Sequence

The following sequence summarizes the transformations performed:

- `data.txt`: Hexdump — reversed using `xxd -r`.
- `data.bin`: Gzip — decompressed using `gzip`.
- `data`: Bzip2 — decompressed using `bzip2`.
- `data2`: Gzip — decompressed using `gzip`.
- `data3`: TAR — extracted using `tar`.
- `data5.bin`: TAR — extracted using `tar`.
- `data6.bin`: Bzip2 — decompressed using `bzip2`.
- `data7`: TAR — extracted using `tar`.
- `data8.bin`: Gzip — decompressed using `gzip`.
- `data9`: ASCII text — displayed using `cat`.

### What I Learned

- Hexdump: A text representation of binary data.
- Binary Files: Data that is not necessarily readable as ordinary text.
- `xxd -r`: Reverses a Hexdump into its original data.
- `file`: Identifies file types based on their contents rather than their extensions.
- Gzip: A compression format and utility.
- Bzip2: Another compression format and utility.
- TAR: An archive format used to package files together.
- Standard Output: Understanding how commands can send their output to another destination.
- Redirection (`>`): Saves command output into a file.
- Temporary Directories: Using `mktemp -d` to create a unique working directory.

One important lesson was that file extensions do not always identify the actual file format. Using `file` after each operation helped determine which tool to use next.

---

# المستوى 12 → 13 — التعامل مع Hexdump والملفات المضغوطة

## هدف المستوى

كلمة مرور المستوى التالي موجودة داخل الملف `data.txt`، وهو ملف يحتوي على تمثيل Hexdump لملف تم ضغطه عدة مرات باستخدام صيغ مختلفة.

الهدف هو عكس تحويل Hexdump، والتعرف على كل صيغة ضغط، وفكها بالتتابع حتى نصل إلى كلمة المرور.

### 1. تجهيز مجلد عمل مؤقت

بدأت بفحص الملفات الموجودة في المجلد الرئيسي:

```bash
ls -la
```

كان الملف `data.txt` مملوكًا للمستخدم `bandit13` ويتبع المجموعة `bandit12`.

حاولت إنشاء ملف جديد داخل المجلد الرئيسي، لكن ظهرت رسالة `Permission denied`.

تحققت من صلاحيات المجلد:

```bash
ls -ld
```

كان المجلد مملوكًا للمستخدم `root`، ولم يكن لدى المستخدم الحالي صلاحية الكتابة فيه.

انتقلت إلى `/tmp`:

```bash
cd /tmp
```

ثم أنشأت مجلدًا مؤقتًا:

```bash
mktemp -d
```

أنشأ الأمر المجلد التالي:

```text
/tmp/tmp.OzMysOnGSb
```

نسخت الملف الأصلي إليه:

```bash
cp ~/data.txt /tmp/tmp.OzMysOnGSb/
```

ثم دخلت إلى مجلد العمل:

```bash
cd /tmp/tmp.OzMysOnGSb
```

وبذلك أصبح بإمكاني العمل على نسخة من الملف دون تعديل الملف الأصلي.

### 2. إعادة تحويل Hexdump

تحققت من نوع الملف:

```bash
file data.txt
```

كانت النتيجة:

```text
data.txt: ASCII text
```

كان الملف يحتوي على تمثيل Hexdump وليس البيانات الثنائية الأصلية.

استخدمت أداة `xxd` لعكس عملية التحويل:

```bash
xxd -r data.txt data.bin
```

- `xxd`: أداة لعرض وتحويل البيانات بصيغة Hexadecimal.
- `-r`: تعكس عملية التحويل وتعيد البيانات من Hexdump إلى شكلها الثنائي الأصلي.
- `data.txt`: الملف المصدر.
- `data.bin`: الملف الناتج.

تحققت من الملف الناتج:

```bash
file data.bin
```

أظهرت النتيجة أن الملف مضغوط باستخدام Gzip.

### 3. طبقة Gzip الأولى

حاولت في البداية تنفيذ:

```bash
gzip -d data.bin
```

لكن ظهر الخطأ:

```text
gzip: data.bin: unknown suffix -- ignored
```

استخدمت الخيار `-S` لتحديد الامتداد الموجود:

```bash
gzip -d -S .bin data.bin
```

- `-d`: فك الضغط.
- `-S .bin`: تحديد اللاحقة المستخدمة في اسم الملف.

ظهر الملف الناتج باسم `data`.

تحققت من نوعه:

```bash
file data
```

وأظهرت النتيجة أنه مضغوط باستخدام Bzip2.

### 4. طبقة Bzip2 الأولى

حاولت أولًا استخدام الخيار `-S` مع Bzip2:

```bash
bzip2 -d -S . data
```

لكن Bzip2 لا يدعم هذا الخيار.

استخدمت بدلًا منه:

```bash
bzip2 -dc data > data2
```

- `-d`: فك الضغط.
- `-c`: إرسال البيانات الناتجة إلى Standard Output.
- `>`: توجيه الناتج إلى ملف.
- `data2`: اسم الملف الناتج.

تحققت من نوع الملف الجديد:

```bash
file data2
```

وأظهرت النتيجة أنه مضغوط باستخدام Gzip.

### 5. طبقة Gzip الثانية

فككت الضغط وحفظت الناتج باسم جديد:

```bash
gzip -dc data2 > data3
```

ثم تحققت من نوعه:

```bash
file data3
```

كانت النتيجة:

```text
data3: POSIX tar archive (GNU)
```

وهنا ظهر نوع جديد من الملفات وهو TAR.

### 6. أرشيف TAR الأول

استخدمت الأمر التالي لاستخراج محتويات الأرشيف:

```bash
tar -xf data3
```

- `tar`: أداة التعامل مع الأرشيفات.
- `-x`: استخراج محتويات الأرشيف.
- `-f`: تحديد ملف الأرشيف.

عرضت الملفات الموجودة:

```bash
ls -l
```

ظهر ملف جديد باسم:

```text
data5.bin
```

تحققت من نوعه:

```bash
file data5.bin
```

وكان أيضًا أرشيف TAR.

### 7. أرشيف TAR الثاني

استخرجت محتوياته:

```bash
tar -xf data5.bin
```

ثم استخدمت:

```bash
ls -lt
```

الخيار `-t` يرتب الملفات حسب وقت التعديل، ويعرض الملفات الأحدث أولًا.

ظهر ملف جديد باسم:

```text
data6.bin
```

### 8. طبقة Bzip2 الثانية

تحققت من نوع الملف:

```bash
file data6.bin
```

أظهرت النتيجة أنه مضغوط باستخدام Bzip2.

فككت الضغط:

```bash
bzip2 -dc data6.bin > data7
```

ثم تحققت من الملف الناتج:

```bash
file data7
```

أظهرت النتيجة أنه أرشيف TAR آخر.

### 9. أرشيف TAR الثالث

استخرجت محتويات الأرشيف:

```bash
tar -xf data7
```

ثم عرضت الملفات:

```bash
ls -lt
```

ظهر ملف جديد باسم:

```text
data8.bin
```

### 10. طبقة Gzip الثالثة

تحققت من الملف الجديد:

```bash
file data8.bin
```

أظهرت النتيجة أنه مضغوط باستخدام Gzip.

فككت الضغط:

```bash
gzip -dc data8.bin > data9
```

ثم تحققت من الملف الناتج:

```bash
file data9
```

كانت النتيجة:

```text
data9: ASCII text
```

وهذا يعني أننا انتهينا من طبقات الضغط المتعددة.

### 11. استخراج كلمة المرور

أخيرًا عرضت محتويات الملف:

```bash
cat data9
```

ظهرت كلمة المرور المطلوبة للانتقال إلى المستوى التالي:

```text
qQYQiHOBPR8zR61qxYqX45quvihF2uzk
```

استخدمت كلمة المرور للاتصال بالمستخدم `bandit13`.

### تسلسل عمليات التحويل وفك الضغط

هذا التسلسل يلخص جميع العمليات التي نفذتها:

- `data.txt`: ملف Hexdump — أعدت تحويله باستخدام `xxd -r`.
- `data.bin`: ضغط Gzip — فككته باستخدام `gzip`.
- `data`: ضغط Bzip2 — فككته باستخدام `bzip2`.
- `data2`: ضغط Gzip — فككته باستخدام `gzip`.
- `data3`: أرشيف TAR — استخرجته باستخدام `tar`.
- `data5.bin`: أرشيف TAR — استخرجته باستخدام `tar`.
- `data6.bin`: ضغط Bzip2 — فككته باستخدام `bzip2`.
- `data7`: أرشيف TAR — استخرجته باستخدام `tar`.
- `data8.bin`: ضغط Gzip — فككته باستخدام `gzip`.
- `data9`: نص ASCII — عرضته باستخدام `cat`.

### ماذا تعلمت؟

ساعدني هذا التحدي على فهم مجموعة من المفاهيم المهمة في Linux:

- Hexdump: تمثيل نصي للبيانات الثنائية.
- Binary Files: ملفات تحتوي على بيانات لا تكون بالضرورة مقروءة كنص عادي.
- `xxd -r`: إعادة تحويل Hexdump إلى البيانات الأصلية.
- `file`: تحديد نوع الملف اعتمادًا على محتوياته وليس امتداده فقط.
- Gzip: صيغة ضغط وأداة لفك الضغط.
- Bzip2: صيغة ضغط أخرى وأداة لفك الضغط.
- TAR: صيغة أرشفة تُستخدم لتجميع الملفات.
- Standard Output: فهم كيفية إرسال مخرجات الأوامر إلى وجهة أخرى.
- Redirection (`>`): حفظ مخرجات الأمر داخل ملف.
- Temporary Directories: استخدام `mktemp -d` لإنشاء مجلد عمل مؤقت باسم فريد.

ومن أهم الدروس التي تعلمتها أن امتداد الملف لا يحدد دائمًا نوعه الحقيقي. لذلك كان استخدام `file` بعد كل عملية خطوة أساسية لمعرفة الأداة المناسبة للمرحلة التالية.
