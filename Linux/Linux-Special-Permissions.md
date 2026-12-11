# Linux Special Permissions



# 1. Introduction

Linux provides three special permission bits that extend the traditional read, write, and execute permissions (`rwx`).

These permissions are:

- **SUID (Set User ID):** Allows an executable to run with the effective user ID of its file owner.
- **SGID (Set Group ID):** Allows an executable to run with the effective group ID of its group owner. On directories, it causes new files and subdirectories to inherit the directory's group.
- **Sticky Bit:** Restricts users from deleting or renaming files owned by other users inside a shared directory.

Each special permission has an octal value:

- SUID: `4000`
- SGID: `2000`
- Sticky Bit: `1000`

These are additional permission bits beyond the traditional `rwx` permissions.

# 2. SUID (Set User ID)

SUID allows an executable file to run with the effective user ID (EUID) of the file owner rather than the user who started the program.

This is useful when a program needs specific privileges to perform an operation on behalf of a regular user.

For example, the `passwd` command uses SUID so regular users can change their passwords, even though updating password information requires access to protected system files.

## Checking SUID Files

Command:
```bash
find /usr/bin -perm -4000
```

Description:
- `find`: Searches for files and directories.
- `/usr/bin`: Specifies the directory to search.
- `-perm -4000`: Finds files that have the SUID permission bit set.

## Checking a Specific File

Command:
```bash
ls -l /usr/bin/passwd
```

Description:

Displays the file permissions and ownership.

Example:
```text
-rwsr-xr-x 1 root root ... /usr/bin/passwd
```

A lowercase `s` in the owner's execute position indicates that SUID is enabled.

## Enabling and Disabling SUID

Command:
```bash
chmod 4644 suid-test
```

Description:

Enables SUID while setting the regular permissions to `644`.

Command:
```bash
chmod u+x suid-test
```

Description:

Adds execute permission for the owner.

Command:
```bash
chmod 644 suid-test
```

Description:

Resets the permissions to `644`, removing SUID.

## Lowercase s vs Uppercase S

- Lowercase `s`: SUID is enabled and the owner's execute permission is also set.
- Uppercase `S`: SUID is enabled, but the owner's execute permission is not set.

# 3. SGID (Set Group ID)

SGID has two different behaviors depending on where it is applied.

## SGID on Executable Files

When applied to an executable file, SGID allows the program to run with the effective group ID (EGID) of the file's group owner.

## SGID on Directories

When applied to a directory:

- New files inherit the directory's group ownership.
- New subdirectories inherit the directory's group ownership.
- New subdirectories also inherit the SGID bit.

This is useful for shared directories where multiple users need to work under the same group.

## Creating a Shared Group

Command:
```bash
sudo groupadd soc-team
```

Description:

Creates a new group named `soc-team`.

## Adding a User to a Group

Command:
```bash
sudo usermod -aG soc-team nasser
```

Description:

Adds the user `nasser` to the supplementary group `soc-team` without replacing existing supplementary group memberships.

## Creating a Shared Directory

Command:
```bash
sudo mkdir /tmp/soc-shared
```

Description:

Creates a shared directory.

Command:
```bash
sudo chown :soc-team /tmp/soc-shared
```

Description:

Changes the directory's group ownership to `soc-team`.

Command:
```bash
sudo chmod g+s /tmp/soc-shared
```

Description:

Enables SGID on the directory.

Command:
```bash
sudo chmod g+rwx /tmp/soc-shared
```

Description:

Grants the group read, write, and execute permissions.

## Verifying SGID

Command:
```bash
ls -ld /tmp/soc-shared
```

Example:
```text
drwxrwsr-x
```

The lowercase `s` in the group's execute position indicates that SGID is enabled.

# 4. Sticky Bit

The Sticky Bit is primarily used on shared directories.

It prevents regular users from deleting or renaming files owned by other users inside the directory, even when they have write permission on that directory.

However, the following can still delete or rename files:

- The file owner.
- The directory owner.
- The root user.

## Enabling Sticky Bit

Command:
```bash
sudo chmod +t /tmp/soc-shared
```

Description:

Enables the Sticky Bit on the shared directory.

Command:
```bash
sudo chmod o+w /tmp/soc-shared
```

Description:

Grants write permission to others.

## Verifying Sticky Bit

Command:
```bash
ls -ld /tmp/soc-shared
```

Example:
```text
drwxrwsrwt
```

The lowercase `t` in the others' execute position indicates that the Sticky Bit is enabled.

## Testing Sticky Bit

Create a file as the current user:

```bash
touch /tmp/soc-shared/nasser-file.txt
```

Attempt to delete it as another user:

```bash
sudo -u batman rm /tmp/soc-shared/nasser-file.txt
```

Expected result:
```text
Operation not permitted
```

The deletion is prevented because Batman does not own the file and the Sticky Bit is enabled.

Now create a file as Batman:

```bash
sudo -u batman touch /tmp/soc-shared/batman-file.txt
```

Delete Batman's own file:

```bash
sudo -u batman rm /tmp/soc-shared/batman-file.txt
```

The deletion succeeds because Batman owns the file.

# 5. Special Permission Bits Summary

The three special permission bits can be represented using the following octal values:

- `4000`: SUID.
- `2000`: SGID.
- `1000`: Sticky Bit.

## Examples

Command:
```bash
chmod 4755 file
```

Enables SUID.

Command:
```bash
chmod 2755 directory
```

Enables SGID.

Command:
```bash
chmod 1777 directory
```

Enables the Sticky Bit.

Command:
```bash
chmod 6755 file
```

Enables both SUID and SGID.

# 6. umask – Default Permissions (Not a Special Permission Bit)

`umask` is not one of the three Special Permission Bits.

Instead, it is a mechanism that controls the default permissions assigned to newly created files and directories.

Linux uses different default permission bases:

- Files: `666` (`rw-rw-rw-`).
- Directories: `777` (`rwxrwxrwx`).

The `umask` value masks specific permission bits from these defaults.

## Understanding umask Values

The permission values are:

- `4`: Read.
- `2`: Write.
- `1`: Execute.
- `0`: No permission is masked.

The four-digit umask format is:

- First digit: Special permission mask.
- Second digit: Owner.
- Third digit: Group.
- Fourth digit: Others.

For example:

```bash
umask 0002
```

Masks write permission for others.

Another example:

```bash
umask 0044
```

Masks read permission for the group and others.

## Checking the Current umask

Command:
```bash
umask
```

Description:

Displays the current umask value.

Example:
```text
0002
```

## Applying umask 0077

Command:
```bash
umask 0077
```

Description:

Sets the umask to `0077`, masking all permissions for the group and others while leaving the owner's default permissions unchanged.

Expected results:

- New files: `666` become `600`.
- New directories: `777` become `700`.

## Practical Test

Create a new file:

```bash
touch /tmp/umask-test-file
```

Check its permissions:

```bash
ls -l /tmp/umask-test-file
```

Expected result:
```text
-rw-------
```

Create a new directory:

```bash
mkdir /tmp/umask-test-folder
```

Check its permissions:

```bash
ls -ld /tmp/umask-test-folder
```

Expected result:
```text
drwx------
```

## Restoring the Previous umask

Command:
```bash
umask 0002
```

Description:

Restores the previous umask value used in this lab.

Important:

Changing umask this way affects the current shell session and its child processes. It does not permanently change the account's configuration.

## Important Difference Between Files and Directories

Linux uses different default permission bases:

- Files start with `666` because regular files should not automatically be executable.
- Directories start with `777` because execute permission is needed to access and traverse directories.

Therefore, the same umask value can produce different final permissions depending on whether a file or directory is created.

# 7. SOC Relevance

Understanding special permissions is important in security monitoring and Linux privilege escalation analysis.

A SOC Analyst should understand:

- Unexpected SUID or SGID files may indicate a security risk.
- Changes to special permission bits should be investigated.
- World-writable directories require careful permission analysis.
- Sticky Bit helps protect shared directories from unauthorized file deletion.
- Incorrect umask settings may expose newly created files to unintended users.

Useful commands:

```bash
find /usr/bin -perm -4000
find /usr/bin -perm -2000
ls -ld /tmp
umask
```

# 8. Conclusion

Linux Special Permissions consist of SUID, SGID, and Sticky Bit. Each serves a different purpose in controlling execution privileges and shared directory access.

Although `umask` is not a special permission bit, it is closely related to Linux permission management because it controls the default permissions of newly created files and directories.

Understanding these mechanisms helps administrators and SOC Analysts identify unusual permissions, investigate potential privilege escalation, and maintain proper access control.

---



# 1. المقدمة

يوفر Linux ثلاث صلاحيات خاصة (Special Permission Bits) تضيف سلوكًا إضافيًا إلى صلاحيات القراءة والكتابة والتنفيذ التقليدية (`rwx`).

هذه الصلاحيات هي:

- **SUID (Set User ID):** يسمح للبرنامج التنفيذي بالعمل باستخدام هوية المستخدم الفعلية لمالك الملف.
- **SGID (Set Group ID):** يسمح للبرنامج التنفيذي بالعمل باستخدام هوية المجموعة الفعلية للمجموعة المالكة. وعند تطبيقه على المجلدات، يجعل الملفات والمجلدات الفرعية الجديدة ترث مجموعة المجلد.
- **Sticky Bit:** يمنع المستخدمين من حذف أو إعادة تسمية ملفات المستخدمين الآخرين داخل المجلدات المشتركة.

القيم الرقمية لهذه الصلاحيات:

- SUID: `4000`
- SGID: `2000`
- Sticky Bit: `1000`

تُعتبر هذه البتّات صلاحيات إضافية إلى صلاحيات `rwx` التقليدية.

# 2. SUID (Set User ID)

تسمح صلاحية SUID للملف التنفيذي بالعمل باستخدام هوية المستخدم الفعلية (Effective UID أو EUID) الخاصة بمالك الملف، بدلًا من هوية المستخدم الذي شغّل البرنامج.

تُستخدم هذه الصلاحية عندما يحتاج البرنامج إلى صلاحيات معينة لتنفيذ عملية نيابةً عن المستخدم العادي.

مثال: الأمر `passwd` يستخدم SUID حتى يتمكن المستخدم العادي من تغيير كلمة مروره، رغم أن تحديث معلومات كلمات المرور يتطلب الوصول إلى ملفات نظام محمية.

## فحص ملفات SUID

الأمر:
```bash
find /usr/bin -perm -4000
```

الشرح:
- `find`: يبحث عن الملفات والمجلدات.
- `/usr/bin`: يحدد المجلد الذي نريد البحث داخله.
- `-perm -4000`: يبحث عن الملفات التي تحتوي على صلاحية SUID.

## فحص ملف محدد

الأمر:
```bash
ls -l /usr/bin/passwd
```

الشرح:

يعرض صلاحيات الملف ومالكه.

مثال:
```text
-rwsr-xr-x 1 root root ... /usr/bin/passwd
```

ظهور حرف `s` صغير في خانة تنفيذ المالك يعني أن SUID مفعّل.

## تفعيل وتعطيل SUID

الأمر:
```bash
chmod 4644 suid-test
```

الشرح:

يفعّل SUID ويضبط الصلاحيات العادية للملف على `644`.

الأمر:
```bash
chmod u+x suid-test
```

الشرح:

يضيف صلاحية التنفيذ لمالك الملف.

الأمر:
```bash
chmod 644 suid-test
```

الشرح:

يعيد صلاحيات الملف إلى `644`، وبالتالي يزيل SUID.

## الفرق بين s الصغيرة وS الكبيرة

- `s` صغيرة: صلاحية SUID مفعّلة وصلاحية التنفيذ للمالك موجودة.
- `S` كبيرة: صلاحية SUID مفعّلة، لكن صلاحية التنفيذ للمالك غير موجودة.

# 3. SGID (Set Group ID)

تختلف وظيفة SGID حسب مكان تطبيقها.

## SGID على الملفات التنفيذية

عند تطبيقها على ملف تنفيذي، تسمح للبرنامج بالعمل باستخدام هوية المجموعة الفعلية (Effective GID أو EGID) الخاصة بالمجموعة المالكة للملف.

## SGID على المجلدات

عند تطبيقها على مجلد:

- الملفات الجديدة ترث مجموعة المجلد.
- المجلدات الفرعية الجديدة ترث مجموعة المجلد.
- المجلدات الفرعية الجديدة ترث أيضًا صلاحية SGID.

تُستخدم هذه الخاصية في المجلدات المشتركة التي يعمل فيها عدة مستخدمين ضمن المجموعة نفسها.

## إنشاء مجموعة مشتركة

الأمر:
```bash
sudo groupadd soc-team
```

الشرح:

ينشئ مجموعة جديدة باسم `soc-team`.

## إضافة مستخدم إلى مجموعة

الأمر:
```bash
sudo usermod -aG soc-team nasser
```

الشرح:

يضيف المستخدم `nasser` إلى المجموعة الإضافية `soc-team` دون استبدال عضوياته الحالية في المجموعات الإضافية الأخرى.

## إنشاء مجلد مشترك

الأمر:
```bash
sudo mkdir /tmp/soc-shared
```

الشرح:

ينشئ مجلدًا مشتركًا.

الأمر:
```bash
sudo chown :soc-team /tmp/soc-shared
```

الشرح:

يغيّر المجموعة المالكة للمجلد إلى `soc-team` دون تغيير مالك المستخدم.

الأمر:
```bash
sudo chmod g+s /tmp/soc-shared
```

الشرح:

يفعّل SGID على المجلد.

الأمر:
```bash
sudo chmod g+rwx /tmp/soc-shared
```

الشرح:

يمنح المجموعة صلاحيات القراءة والكتابة والتنفيذ.

## التحقق من SGID

الأمر:
```bash
ls -ld /tmp/soc-shared
```

مثال:
```text
drwxrwsr-x
```

ظهور حرف `s` صغير في خانة تنفيذ المجموعة يعني أن SGID مفعّل.

# 4. Sticky Bit

تُستخدم Sticky Bit بشكل أساسي على المجلدات المشتركة.

تمنع المستخدم العادي من حذف أو إعادة تسمية ملفات المستخدمين الآخرين داخل المجلد، حتى لو كان يمتلك صلاحية الكتابة على المجلد نفسه.

لكن يمكن لثلاثة أطراف حذف الملفات أو إعادة تسميتها:

- مالك الملف.
- مالك المجلد.
- المستخدم `root`.

## تفعيل Sticky Bit

الأمر:
```bash
sudo chmod +t /tmp/soc-shared
```

الشرح:

يفعّل Sticky Bit على المجلد المشترك.

الأمر:
```bash
sudo chmod o+w /tmp/soc-shared
```

الشرح:

يمنح الآخرين صلاحية الكتابة على المجلد.

## التحقق من Sticky Bit

الأمر:
```bash
ls -ld /tmp/soc-shared
```

مثال:
```text
drwxrwsrwt
```

ظهور حرف `t` صغير في خانة تنفيذ الآخرين يعني أن Sticky Bit مفعّل.

## اختبار Sticky Bit

إنشاء ملف بواسطة المستخدم الحالي:

```bash
touch /tmp/soc-shared/nasser-file.txt
```

محاولة حذفه بواسطة مستخدم آخر:

```bash
sudo -u batman rm /tmp/soc-shared/nasser-file.txt
```

النتيجة المتوقعة:
```text
Operation not permitted
```

تم منع الحذف لأن Batman ليس مالك الملف، وSticky Bit مفعّل على المجلد.

الآن ننشئ ملفًا بواسطة Batman:

```bash
sudo -u batman touch /tmp/soc-shared/batman-file.txt
```

ثم نحذف ملفه:

```bash
sudo -u batman rm /tmp/soc-shared/batman-file.txt
```

تنجح عملية الحذف لأن Batman هو مالك الملف.

# 5. ملخص Special Permission Bits

يمكن تمثيل الصلاحيات الخاصة الثلاث بالقيم الرقمية التالية:

- `4000`: SUID.
- `2000`: SGID.
- `1000`: Sticky Bit.

## أمثلة

الأمر:
```bash
chmod 4755 file
```

يفعّل SUID.

الأمر:
```bash
chmod 2755 directory
```

يفعّل SGID.

الأمر:
```bash
chmod 1777 directory
```

يفعّل Sticky Bit.

الأمر:
```bash
chmod 6755 file
```

يفعّل SUID وSGID معًا.

# 6. umask – الصلاحيات الافتراضية (ليست Special Permission Bit)

`umask` ليست واحدة من صلاحيات Special Permission Bits الثلاث.

بل هي آلية تتحكم في الصلاحيات الافتراضية التي يحصل عليها الملف أو المجلد عند إنشائه.

يستخدم Linux قيمًا افتراضية مختلفة حسب نوع العنصر:

- الملفات: `666` أي `rw-rw-rw-`.
- المجلدات: `777` أي `rwxrwxrwx`.

تقوم `umask` بحجب صلاحيات محددة من هذه القيم الافتراضية.

## فهم أرقام umask

القيم الرقمية للصلاحيات:

- `4`: قراءة.
- `2`: كتابة.
- `1`: تنفيذ.
- `0`: لا يحجب أي صلاحية.

تتكون قيمة umask من أربع خانات:

- الخانة الأولى: قناع الصلاحيات الخاصة.
- الخانة الثانية: المالك (Owner).
- الخانة الثالثة: المجموعة (Group).
- الخانة الرابعة: الآخرون (Others).

مثال:

```bash
umask 0002
```

تحجب صلاحية الكتابة عن الآخرين.

مثال آخر:

```bash
umask 0044
```

تحجب صلاحية القراءة عن المجموعة والآخرين.

## معرفة قيمة umask الحالية

الأمر:
```bash
umask
```

الشرح:

يعرض قيمة umask الحالية.

مثال:
```text
0002
```

## تطبيق umask 0077

الأمر:
```bash
umask 0077
```

الشرح:

يضبط قيمة umask على `0077`، ويحجب جميع الصلاحيات عن المجموعة والآخرين، مع إبقاء الصلاحيات الافتراضية للمالك.

النتائج المتوقعة:

- الملفات الجديدة: تتحول من `666` إلى `600`.
- المجلدات الجديدة: تتحول من `777` إلى `700`.

## التطبيق العملي

إنشاء ملف جديد:

```bash
touch /tmp/umask-test-file
```

التحقق من صلاحياته:

```bash
ls -l /tmp/umask-test-file
```

النتيجة المتوقعة:
```text
-rw-------
```

إنشاء مجلد جديد:

```bash
mkdir /tmp/umask-test-folder
```

التحقق من صلاحياته:

```bash
ls -ld /tmp/umask-test-folder
```

النتيجة المتوقعة:
```text
drwx------
```

## استعادة قيمة umask السابقة

الأمر:
```bash
umask 0002
```

الشرح:

يعيد قيمة umask التي كانت مستخدمة قبل التجربة في هذا المختبر.

ملاحظة مهمة:

تغيير umask بهذه الطريقة يؤثر على جلسة الطرفية الحالية والعمليات الفرعية التي تنشأ منها، ولا يغيّر إعدادات الحساب بشكل دائم.

## الفرق بين الصلاحيات الافتراضية للملفات والمجلدات

يستخدم Linux قيمًا افتراضية مختلفة:

- تبدأ الملفات بالقيمة `666` لأنها لا ينبغي أن تكون قابلة للتنفيذ تلقائيًا.
- تبدأ المجلدات بالقيمة `777` لأن صلاحية التنفيذ ضرورية للوصول إلى المجلدات واجتيازها.

لذلك يمكن أن تنتج قيمة umask نفسها صلاحيات نهائية مختلفة حسب ما إذا كنا ننشئ ملفًا أو مجلدًا.

# 7. أهمية الموضوع في SOC

يُعد فهم الصلاحيات الخاصة مهمًا في مراقبة الأنظمة الأمنية وتحليل احتمالات تصعيد الصلاحيات (Privilege Escalation).

ينبغي على محلل SOC فهم النقاط التالية:

- وجود ملفات SUID أو SGID غير متوقعة قد يشير إلى خطر أمني.
- يجب التحقيق عند حدوث تغييرات غير معتادة على الصلاحيات الخاصة.
- المجلدات التي تسمح للجميع بالكتابة تحتاج إلى فحص دقيق لصلاحياتها.
- يساعد Sticky Bit على حماية المجلدات المشتركة من حذف الملفات دون تصريح.
- إعدادات umask غير المناسبة قد تجعل الملفات الجديدة متاحة لمستخدمين غير مقصودين.

أوامر مفيدة:

```bash
find /usr/bin -perm -4000
find /usr/bin -perm -2000
ls -ld /tmp
umask
```

# 8. الخلاصة

تتكون Linux Special Permissions من SUID وSGID وSticky Bit، ولكل منها وظيفة مختلفة في التحكم بصلاحيات تشغيل البرامج والوصول إلى المجلدات المشتركة.

أما `umask` فليست صلاحية خاصة، لكنها مرتبطة بإدارة صلاحيات Linux لأنها تتحكم في الصلاحيات الافتراضية للملفات والمجلدات الجديدة.

يساعد فهم هذه الآليات مسؤولي الأنظمة ومحللي SOC على اكتشاف الصلاحيات غير المعتادة، والتحقيق في احتمالات تصعيد الصلاحيات، والحفاظ على التحكم الصحيح في الوصول.
