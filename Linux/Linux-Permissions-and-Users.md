# Linux Permissions and Users



### 1. File Permissions

Linux uses file permissions to control who can read, modify, or execute files and access directories.

#### Understanding Permission Structure

- `ls -l`: Displays detailed file information, including permissions.
- `ls -la`: Also displays hidden files and directories.

A permission string such as:

`-rwxr-xr--`

- First character: File type (`-` for a regular file, `d` for a directory).
- Owner: First three permission characters.
- Group: Next three permission characters.
- Others: Last three permission characters.

Permission types:

- `r` (Read): Allows reading a file.
- `w` (Write): Allows modifying a file.
- `x` (Execute): Allows executing a file.
- `-`: Permission is not granted.

#### Numeric Permissions

Each permission has a numeric value:

- Read = 4
- Write = 2
- Execute = 1

Common combinations:

- `7` = Read, Write, Execute (`rwx`).
- `6` = Read, Write (`rw-`).
- `5` = Read, Execute (`r-x`).
- `4` = Read only (`r--`).
- `0` = No permissions (`---`).

Examples:

- `chmod 755 file`: Owner gets full permissions; Group and Others get read and execute.
- `chmod 644 file`: Owner gets read and write; Group and Others get read only.
- `chmod 600 file`: Only the Owner gets read and write.
- `chmod 777 file`: Everyone gets full permissions. This is generally unsafe for sensitive files.

#### Symbolic Permissions

- `u`: Owner.
- `g`: Group.
- `o`: Others.
- `a`: All users.
- `+`: Add permissions.
- `-`: Remove permissions.
- `=`: Set permissions exactly.

Examples:

- `chmod +x file`: Adds execute permission.
- `chmod u-w file`: Removes write permission from the Owner.
- `chmod g-x file`: Removes execute permission from the Group.
- `chmod o-r-x file`: Removes read and execute permissions from Others.

#### Changing Ownership

- `chown`: Changes file ownership.
- `sudo chown batman file`: Changes the Owner to `batman`.
- `sudo chown batman:batman file`: Changes both Owner and Group.
- `sudo chown :developers file`: Changes only the Group.
- `sudo chown nasser:batman file`: Sets Owner to `nasser` and Group to `batman`.

Changing permissions and changing ownership are two different operations.

#### Directory Permissions

Directory permissions behave differently from file permissions:

- Read (`r`): Allows listing directory contents.
- Write (`w`): Allows creating, deleting, or renaming directory entries, when combined with execute permission.
- Execute (`x`): Allows accessing or traversing the directory.

Accessing a file also requires sufficient permissions on the parent directories in its path.

#### Least Privilege

The Principle of Least Privilege means giving users only the permissions they need.

Avoid using `chmod 777` unnecessarily, especially on sensitive files.

---

### 2. Users and Groups

Linux uses users and groups to manage access and permissions.

#### Useful Commands

- `whoami`: Displays the current username.
- `id`: Displays the current user's UID, GID, and group memberships.
- `id batman`: Displays information about the `batman` account.
- `sudo passwd batman`: Changes the password for the `batman` account.
- `sudo userdel batman`: Deletes the account without removing its home directory.
- `sudo userdel -r batman`: Deletes the account and its home directory.
- `sudo usermod -aG developers batman`: Adds `batman` to the `developers` supplementary group.

#### Important Account Files

**`/etc/passwd`**

Contains basic user account information.

Example:

`nasser:x:1000:1000:Nasser:/home/nasser:/bin/bash`

Fields:

- Username.
- Password placeholder (`x`).
- User ID (UID).
- Primary Group ID (GID).
- User information (GECOS).
- Home directory.
- Login shell.

**`/etc/shadow`**

Stores password hashes and password-related account information. Access is restricted because this file contains sensitive authentication data.

**`/etc/group`**

Contains group information, including group names, GIDs, and supplementary group members.

#### Password Hashing

Linux stores password hashes rather than plain-text passwords.

- Hashing is a one-way process.
- AES is encryption, which is reversible with the correct key.
- Password hashes may use formats such as yescrypt (`$y$`) or SHA-512 crypt (`$6$`).

An attacker who obtains password hashes may attempt offline password guessing and compare the resulting hashes.

---

### 3. SUID (Set User ID)

SUID is a special permission applied to executable files.

When a user runs a SUID executable, the process can run with the effective UID of the file's owner rather than the UID of the user who started it.

For example, a root-owned SUID program can run with root effective privileges while the user's login session remains unchanged.

#### Identifying SUID Files

- `find /usr/bin -perm -4000`: Searches for files with the SUID permission in `/usr/bin`.
- `ls -l /usr/bin/passwd`: Displays the permissions and ownership of the `passwd` executable.

Example:

`-rwsr-xr-x`

- Lowercase `s`: SUID is enabled and the owner's execute permission is set.
- Uppercase `S`: SUID is enabled, but the owner's execute permission is not set.

#### Why SUID Matters in Security

Some system utilities require SUID to perform specific privileged operations.

However, vulnerable or incorrectly configured SUID programs may create privilege escalation risks.

SUID does not automatically make every file dangerous. The executable's purpose, ownership, permissions, and behavior must be considered.

---

### 4. World-Writable Files

A world-writable file is a file that grants write permission to Others.

Example:

`-rw-rw-rw-`

This means the Owner, Group, and Others have read and write permissions.

#### Changing Permissions

- `chmod 666 file`: Gives read and write permissions to everyone.
- `chmod 644 file`: Gives the Owner read and write permissions, while Group and Others get read-only access.

#### Security Risks

World-writable permissions may allow unauthorized users to modify files.

This becomes especially dangerous when sensitive configuration files or files used by privileged services are writable by everyone.

#### File vs Directory

- On a file, write permission allows modifying its contents.
- On a directory, write permission allows creating, deleting, or renaming entries when combined with execute permission.
- Execute permission on a directory allows users to traverse and access it.

Access to a file also depends on the permissions of its parent directories.

A file may be world-writable but still inaccessible to another user if that user cannot traverse one of its parent directories.

#### SOC Relevance

SOC analysts should investigate:

- Unexpected world-writable files.
- Changes to sensitive file permissions.
- Unauthorized modifications to configuration files.
- SUID executables with suspicious ownership or permissions.

---



### 1. صلاحيات الملفات (File Permissions)

يستخدم Linux صلاحيات الملفات للتحكم في من يستطيع قراءة الملفات أو تعديلها أو تنفيذها، وكذلك الوصول إلى المجلدات.

#### فهم بنية الصلاحيات

- `ls -l`: يعرض تفاصيل الملفات، ومنها الصلاحيات.
- `ls -la`: يعرض أيضًا الملفات والمجلدات المخفية.

مثال على سلسلة الصلاحيات:

`-rwxr-xr--`

- الخانة الأولى: نوع العنصر (`-` ملف عادي، و`d` مجلد).
- Owner: أول ثلاث خانات.
- Group: الخانات الثلاث التالية.
- Others: آخر ثلاث خانات.

أنواع الصلاحيات:

- `r` (Read): القراءة.
- `w` (Write): الكتابة والتعديل.
- `x` (Execute): التنفيذ.
- `-`: الصلاحية غير ممنوحة.

#### الصلاحيات بالأرقام

لكل صلاحية قيمة رقمية:

- Read = 4
- Write = 2
- Execute = 1

أمثلة على التجميع:

- `7` = قراءة وكتابة وتنفيذ (`rwx`).
- `6` = قراءة وكتابة (`rw-`).
- `5` = قراءة وتنفيذ (`r-x`).
- `4` = قراءة فقط (`r--`).
- `0` = بدون صلاحيات (`---`).

أمثلة:

- `chmod 755 file`: المالك يحصل على جميع الصلاحيات، والمجموعة والآخرون يحصلون على القراءة والتنفيذ.
- `chmod 644 file`: المالك يحصل على القراءة والكتابة، والمجموعة والآخرون على القراءة فقط.
- `chmod 600 file`: المالك فقط يحصل على القراءة والكتابة.
- `chmod 777 file`: يمنح الجميع جميع الصلاحيات، وغالبًا ما يكون غير آمن للملفات الحساسة.

#### الصلاحيات بالرموز

- `u`: المالك (Owner).
- `g`: المجموعة (Group).
- `o`: الآخرون (Others).
- `a`: الجميع (All).
- `+`: إضافة صلاحية.
- `-`: إزالة صلاحية.
- `=`: تعيين الصلاحيات بشكل محدد.

أمثلة:

- `chmod +x file`: إضافة صلاحية التنفيذ.
- `chmod u-w file`: إزالة الكتابة من المالك.
- `chmod g-x file`: إزالة التنفيذ من المجموعة.
- `chmod o-r-x file`: إزالة القراءة والتنفيذ من الآخرين.

#### تغيير الملكية (Ownership)

- `chown`: تغيير ملكية الملف.
- `sudo chown batman file`: تغيير المالك إلى `batman`.
- `sudo chown batman:batman file`: تغيير المالك والمجموعة.
- `sudo chown :developers file`: تغيير المجموعة فقط.
- `sudo chown nasser:batman file`: تعيين المالك `nasser` والمجموعة `batman`.

تغيير الصلاحيات وتغيير الملكية عمليتان مختلفتان.

#### صلاحيات المجلدات

تختلف طريقة عمل الصلاحيات في المجلدات عن الملفات:

- Read (`r`): يسمح بعرض محتويات المجلد.
- Write (`w`): يسمح بإنشاء العناصر وحذفها وإعادة تسميتها، عند توفر صلاحية التنفيذ أيضًا.
- Execute (`x`): يسمح بالدخول إلى المجلد واجتياز مساره.

الوصول إلى ملف يتطلب أيضًا توفر الصلاحيات المناسبة على المجلدات الموجودة في مساره.

#### مبدأ أقل صلاحية (Least Privilege)

يعني منح المستخدم الصلاحيات التي يحتاجها فقط دون زيادة.

تجنب استخدام `chmod 777` دون حاجة، خصوصًا مع الملفات الحساسة.

---

### 2. المستخدمون والمجموعات (Users & Groups)

يستخدم Linux حسابات المستخدمين والمجموعات لإدارة الوصول والصلاحيات.

#### أوامر مهمة

- `whoami`: يعرض اسم المستخدم الحالي.
- `id`: يعرض UID وGID والمجموعات التي ينتمي إليها المستخدم الحالي.
- `id batman`: يعرض معلومات حساب `batman`.
- `sudo passwd batman`: تغيير كلمة مرور حساب `batman`.
- `sudo userdel batman`: حذف الحساب دون حذف مجلد المنزل.
- `sudo userdel -r batman`: حذف الحساب ومجلد المنزل.
- `sudo usermod -aG developers batman`: إضافة `batman` إلى المجموعة الإضافية `developers`.

#### ملفات الحسابات المهمة

**`/etc/passwd`**

يحتوي على المعلومات الأساسية لحسابات المستخدمين.

مثال:

`nasser:x:1000:1000:Nasser:/home/nasser:/bin/bash`

الحقول:

- اسم المستخدم.
- رمز `x` الذي يشير إلى وجود معلومات كلمة المرور في ملف shadow.
- User ID (UID).
- Primary Group ID (GID).
- معلومات المستخدم (GECOS).
- مجلد المنزل.
- Shell المستخدم.

**`/etc/shadow`**

يحتوي على Password Hashes ومعلومات مرتبطة بكلمات المرور والحسابات. الوصول إليه مقيّد لأنه يحتوي على بيانات مصادقة حساسة.

**`/etc/group`**

يحتوي على معلومات المجموعات، ومنها أسماء المجموعات وGID وأعضاء المجموعات الإضافية.

#### تشفير كلمات المرور (Password Hashing)

يحفظ Linux نواتج التجزئة (Hashes) بدلًا من كلمات المرور كنص واضح.

- Hashing عملية باتجاه واحد.
- AES خوارزمية تشفير يمكن عكسها باستخدام المفتاح الصحيح.
- من صيغ تخزين كلمات المرور: yescrypt (`$y$`) وSHA-512 crypt (`$6$`).

إذا حصل المهاجم على Password Hashes، فقد يحاول تخمين كلمات المرور دون اتصال ومقارنة النتائج بالقيم الأصلية.

---

### 3. صلاحية SUID

SUID اختصار لـ Set User ID، وهي صلاحية خاصة تُطبّق على الملفات التنفيذية.

عندما يشغّل المستخدم برنامجًا يحمل SUID، يمكن للعملية أن تعمل باستخدام Effective UID الخاص بمالك الملف بدلًا من UID المستخدم الذي بدأ تشغيل البرنامج.

مثال: برنامج مملوك لـ root ويحمل SUID يمكن أن يعمل بصلاحيات root الفعلية، بينما تبقى جلسة المستخدم كما هي دون التحول إلى root.

#### البحث عن ملفات SUID

- `find /usr/bin -perm -4000`: البحث عن الملفات التي تحمل صلاحية SUID داخل `/usr/bin`.
- `ls -l /usr/bin/passwd`: عرض صلاحيات وملكية برنامج `passwd`.

مثال:

`-rwsr-xr-x`

- الحرف `s` الصغير: صلاحية SUID مفعّلة وصلاحية التنفيذ للمالك موجودة.
- الحرف `S` الكبير: صلاحية SUID مفعّلة، لكن صلاحية التنفيذ للمالك غير موجودة.

#### أهمية SUID أمنيًا

تحتاج بعض أدوات النظام إلى SUID لتنفيذ عمليات محددة تتطلب صلاحيات مرتفعة.

لكن وجود ثغرات أو إعدادات غير صحيحة في برامج SUID قد يؤدي إلى مخاطر تصعيد الصلاحيات (Privilege Escalation).

ليس كل ملف يحمل SUID خطرًا؛ يجب النظر إلى وظيفة البرنامج وملكيته وصلاحياته وطريقة عمله.

---

### 4. الملفات القابلة للكتابة من الجميع (World-Writable Files)

هو الملف الذي يمنح الآخرين (Others) صلاحية الكتابة.

مثال:

`-rw-rw-rw-`

يعني أن المالك والمجموعة والآخرين لديهم صلاحيتا القراءة والكتابة.

#### تغيير الصلاحيات

- `chmod 666 file`: منح الجميع القراءة والكتابة.
- `chmod 644 file`: منح المالك القراءة والكتابة، والمجموعة والآخرين القراءة فقط.

#### المخاطر الأمنية

قد تسمح صلاحية World-Writable للمستخدمين غير المصرح لهم بتعديل الملفات.

وتصبح أكثر خطورة عندما تكون الملفات الحساسة، مثل ملفات الإعدادات أو الملفات التي تستخدمها خدمات بصلاحيات مرتفعة، قابلة للكتابة من الجميع.

#### الفرق بين الملف والمجلد

- في الملف، صلاحية الكتابة تسمح بتعديل محتوياته.
- في المجلد، صلاحية الكتابة تسمح بإنشاء العناصر وحذفها وإعادة تسميتها عند توفر صلاحية التنفيذ أيضًا.
- صلاحية التنفيذ في المجلد تسمح باجتياز مساره والوصول إلى محتوياته.

يعتمد الوصول إلى الملف أيضًا على صلاحيات المجلدات الموجودة في مساره.

قد يكون الملف قابلًا للكتابة من الجميع، ومع ذلك لا يستطيع مستخدم آخر الوصول إليه إذا لم تكن لديه صلاحية اجتياز أحد المجلدات الأب.

#### أهمية الموضوع في SOC

ينبغي على محلل SOC الانتباه إلى:

- ظهور ملفات جديدة قابلة للكتابة من الجميع دون سبب واضح.
- تغييرات غير متوقعة في صلاحيات الملفات الحساسة.
- تعديلات غير مصرح بها على ملفات الإعدادات.
- ملفات SUID ذات ملكية أو صلاحيات مثيرة للشك.
