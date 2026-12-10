# Linux Deep Lab – Log Analysis

## Introduction

As part of my first week of Linux and SOC learning, I completed a practical lab focused on Linux log analysis.

The goal was to understand how Linux logs record authentication events and system activities, and how these logs can help identify what is happening on a machine.

## 1. Authentication Log Analysis – auth.log

I explored the authentication log located at:

`/var/log/auth.log`

This log contains authentication-related events, such as SSH login attempts and sudo authentication activities.

Commands used:

- `tail -f /var/log/auth.log`: Monitors new log entries in real time.
- `grep`: Searches for specific text in log files.

### Practical SSH Monitoring

I installed and started OpenSSH Server on my Ubuntu machine, then connected to it from a Windows computer using SSH.

I performed a successful login and an intentional failed password attempt to observe how these events appeared in `auth.log`.

Example of a failed SSH login:

```text
Failed password for nasser from 172.20.10.5 port 49535 ssh2
```

From this entry, I learned how to identify:

- Authentication result: Failed password.
- Target account: nasser.
- Source IP address: 172.20.10.5.
- Source port: 49535.
- Protocol: SSH2.

This exercise helped me understand how authentication logs can reveal failed login attempts and their source addresses.

## 2. System Log Analysis – syslog

I explored the system log located at:

`/var/log/syslog`

Unlike `auth.log`, which focuses on authentication events, `syslog` contains a wider range of system and service activities.

Commands used:

- `head /var/log/syslog`: Displays the first entries in the log file.
- `tail /var/log/syslog`: Displays the latest entries.
- `tail -f /var/log/syslog`: Monitors new entries in real time.

### Events I Identified

**CRON**

I learned that CRON is used to schedule tasks that run automatically at specific times.

I also learned how to identify the process ID (PID), the user running the task, and the command being executed in a CRON log entry.

**systemd**

I learned that systemd manages system services and processes.

I examined service messages such as:

- `Starting`: Indicates that a service is starting.
- `Deactivated successfully`: Indicates that a service completed its operation successfully.

**fwupd-refresh.service**

I examined entries related to this service and learned that refreshing firmware metadata updates information about available firmware updates. It does not necessarily mean that new firmware has been installed.

**MOTD**

I learned that MOTD stands for Message of the Day. It is a message displayed when a user logs in to a Linux system through a terminal.

## 3. Understanding the Difference Between auth.log and syslog

During this lab, I learned the main difference between these two log files:

- `/var/log/auth.log`: Focuses on authentication activities, such as successful and failed logins, SSH, and sudo.
- `/var/log/syslog`: Contains broader system events, including service activities, scheduled tasks, and other system messages.

Some events may appear in both files depending on the system's logging configuration.

## Conclusion

This lab helped me gain practical experience in reading and understanding Linux system logs.

I practiced monitoring authentication events, identifying successful and failed SSH login attempts, recognizing source IP addresses, and understanding system service activities.

These skills are an important foundation for SOC work because security analysts need to read logs, understand system events, and identify unusual authentication activities.

---

# المختبر العملي في Linux – تحليل السجلات

## المقدمة

كجزء من الأسبوع الأول في رحلتي لتعلم Linux ومجال SOC، أكملت مختبرًا عمليًا ركز على تحليل سجلات Linux.

كان الهدف هو فهم كيفية تسجيل أحداث المصادقة وأنشطة النظام، وكيف يمكن الاستفادة من هذه السجلات لمعرفة ما يحدث داخل الجهاز.

## 1. تحليل سجلات المصادقة – auth.log

استكشفت سجل المصادقة الموجود في المسار:

`/var/log/auth.log`

يحتوي هذا السجل على الأحداث المتعلقة بالمصادقة، مثل محاولات تسجيل الدخول عبر SSH وأنشطة التحقق من كلمة المرور عند استخدام sudo.

الأوامر المستخدمة:

- `tail -f /var/log/auth.log`: يراقب السجل ويعرض الإدخالات الجديدة مباشرة.
- `grep`: يبحث عن نص معين داخل ملفات السجلات.

### تجربة عملية لمراقبة SSH

قمت بتثبيت وتشغيل OpenSSH Server على جهاز Ubuntu، ثم اتصلت به من جهاز Windows باستخدام SSH.

أجريت محاولة تسجيل دخول ناجحة ومحاولة أخرى بكلمة مرور خاطئة عمدًا، لمراقبة كيفية ظهور هذه الأحداث داخل `auth.log`.

مثال على سجل محاولة SSH فاشلة:

```text
Failed password for nasser from 172.20.10.5 port 49535 ssh2
```

من خلال هذا السطر تعلمت كيفية تحديد:

- نتيجة المصادقة: فشل كلمة المرور.
- الحساب المستهدف: nasser.
- عنوان IP المصدر: 172.20.10.5.
- منفذ المصدر: 49535.
- البروتوكول: SSH2.

ساعدتني هذه التجربة على فهم كيفية استخدام سجلات المصادقة لمعرفة محاولات تسجيل الدخول الفاشلة وعناوين IP التي صدرت منها.

## 2. تحليل سجلات النظام – syslog

استكشفت سجل النظام الموجود في المسار:

`/var/log/syslog`

على عكس `auth.log` الذي يركز على أحداث المصادقة، يحتوي `syslog` على نطاق أوسع من الأحداث المتعلقة بالنظام والخدمات.

الأوامر المستخدمة:

- `head /var/log/syslog`: يعرض بداية السجل.
- `tail /var/log/syslog`: يعرض أحدث الإدخالات.
- `tail -f /var/log/syslog`: يراقب الإدخالات الجديدة مباشرة.

### الأحداث التي تعرفت عليها

**CRON**

تعلمت أن CRON يُستخدم لجدولة المهام وتشغيلها تلقائيًا في أوقات محددة.

كما تعلمت كيفية التعرف على رقم العملية (PID)، والمستخدم الذي ينفذ المهمة، والأمر الذي يتم تشغيله داخل سجل CRON.

**systemd**

تعلمت أن systemd مسؤول عن إدارة خدمات النظام والعمليات.

تعرفت على رسائل الخدمات، مثل:

- `Starting`: تشير إلى بدء تشغيل الخدمة.
- `Deactivated successfully`: تشير إلى انتهاء عملية الخدمة بنجاح.

**fwupd-refresh.service**

حللت سجلات مرتبطة بهذه الخدمة، وتعلمت أن تحديث Firmware Metadata يعني تحديث المعلومات المتعلقة بتحديثات Firmware المتاحة، ولا يعني بالضرورة تثبيت Firmware جديد.

**MOTD**

تعلمت أن MOTD اختصار لـ Message of the Day، وهي رسالة تظهر للمستخدم عند تسجيل الدخول إلى نظام Linux من خلال Terminal.

## 3. الفرق بين auth.log و syslog

خلال هذا المختبر، تعلمت الفرق الأساسي بين ملفي السجلات:

- `/var/log/auth.log`: يركز على أنشطة المصادقة، مثل تسجيل الدخول الناجح والفاشل، وSSH، وsudo.
- `/var/log/syslog`: يحتوي على نطاق أوسع من أحداث النظام، بما فيها أنشطة الخدمات والمهام المجدولة ورسائل النظام الأخرى.

قد تظهر بعض الأحداث في كلا الملفين حسب إعدادات تسجيل الأحداث في النظام.

## الخاتمة

ساعدني هذا المختبر على اكتساب خبرة عملية في قراءة وفهم سجلات Linux.

تدربت على مراقبة أحداث المصادقة، والتعرف على محاولات تسجيل الدخول الناجحة والفاشلة عبر SSH، وتحديد عناوين IP المصدر، وفهم أنشطة خدمات النظام.

تُعد هذه المهارات أساسًا مهمًا للعمل في مجال SOC، لأن محلل الأمن يحتاج إلى قراءة السجلات وفهم أحداث النظام والتعرف على أنشطة تسجيل الدخول غير المعتادة.








----


# SOC Log Analysis – User & Group Changes



### 1. Lab Objective

The objective of this lab is to understand how Linux records user and group management activities in `/var/log/auth.log`, and how a SOC Analyst can investigate these events.

The lab covers:
- User account creation.
- Password changes.
- Adding users to groups.
- User account deletion.
- Group membership removal.
- Analyzing `sudo` and `userdel` log entries.

### 2. Lab Activities

During this lab, the following account management operations were performed:

- Created a test user named `batman`.
- Changed the password for `batman`.
- Added `batman` to the `developers` group.
- Deleted the `batman` account and its home directory using:

```bash
sudo userdel -r batman
```

The `-r` option requests removal of the user's home directory and mail spool along with the account.

The `developers` group was also removed after deleting the test account.

### 3. Password Change Log

Log entry:

```text
2026-12-09T23:16:45.921884+03:00 nasser-HUAWEI-MateBook-E passwd[19345]: pam_unix(passwd:chauthtok): password changed for batman
```

Analysis:

- Process: `passwd`
- PID: `19345`
- PAM module: `pam_unix`
- Event: The password for `batman` was changed.

SOC observation:

This log confirms that the password was changed, but it does not identify the person who performed the operation. Additional logs are required to establish who initiated the action.

### 4. Adding a User to a Group

Log entries:

```text
2026-12-09T12:03:55.742540+03:00 nasser-HUAWEI-MateBook-E sudo: nasser : TTY=/dev/pts/0 ; PWD=/home/nasser ; USER=root ; COMMAND=/usr/sbin/usermod -aG developers batman
2026-12-09T12:03:55.751092+03:00 nasser-HUAWEI-MateBook-E usermod[5773]: add 'batman' to group 'developers'
2026-12-09T12:03:55.754680+03:00 nasser-HUAWEI-MateBook-E usermod[5773]: add 'batman' to shadow group 'developers'
```

Analysis:

The first entry records the `sudo` command execution:

- Executing user: `nasser`
- Terminal: `/dev/pts/0`
- Working directory: `/home/nasser`
- Target user: `root`
- Command: `usermod -aG developers batman`

The following entries confirm that `batman` was added to the `developers` group.

SOC observation:

Adding a user to a group may increase their access privileges, depending on the permissions associated with that group.

A SOC Analyst should investigate whether the change was authorized and whether the group provides access to sensitive resources.

### 5. User Account Deletion

Command executed:

```bash
sudo userdel -r batman
```

Relevant log entries:

```text
2026-12-10T10:12:52.753813+03:00 nasser-HUAWEI-MateBook-E sudo: nasser : TTY=/dev/pts/0 ; PWD=/home/nasser ; USER=root ; COMMAND=/usr/sbin/userdel -r batman
2026-12-10T10:12:52.781397+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: delete user 'batman'
2026-12-10T10:12:52.784465+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: delete 'batman' from group 'users'
2026-12-10T10:12:52.784536+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: delete 'batman' from group 'developers'
2026-12-10T10:12:52.784600+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: removed group 'batman' owned by 'batman'
2026-12-10T10:12:52.784688+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: removed shadow group 'batman' owned by 'batman'
2026-12-10T10:12:52.784776+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: delete 'batman' from shadow group 'users'
2026-12-10T10:12:52.784900+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: delete 'batman' from shadow group 'developers'
```

Analysis:

**First entry – sudo**

Records that `nasser` executed the account deletion command with root privileges.

**Second entry – User deletion**

Confirms that the `batman` account was deleted.

**Third and fourth entries – Group membership removal**

Confirm that `batman` was removed from the `users` and `developers` groups.

**Fifth entry – Primary group removal**

Confirms that the group named `batman`, owned by the deleted user, was removed.

**Sixth entry – Shadow group removal**

Confirms that the corresponding shadow group entry was removed.

**Seventh and eighth entries – Shadow group membership removal**

Confirm that `batman` was removed from the shadow group memberships for `users` and `developers`.

SOC observation:

The entries from the second through the eighth share the same PID (`26636`). They represent multiple log messages generated by the same `userdel` process, not separate deletion commands.

### 6. Searching Authentication Logs

Command used:

```bash
sudo grep 'batman' /var/log/auth.log
```

This command searches the authentication log for entries containing the username `batman`.

The command itself was recorded in the log:

```text
2026-12-10T10:17:31.154943+03:00 nasser-HUAWEI-MateBook-E sudo: nasser : TTY=/dev/pts/0 ; PWD=/home/nasser ; USER=root ; COMMAND=/usr/bin/grep batman /var/log/auth.log
```

This entry records a log search, not an account modification.

### 7. SOC Investigation and Key Takeaways

Account deletion should not automatically be classified as malicious activity.

A SOC Analyst should investigate:

- Why was the account deleted?
- What was the account's purpose and responsibility?
- Was it a normal employee account or a service account?
- Did the account have access to sensitive systems or privileged groups?
- Was the person performing the deletion authorized?
- Did the deletion occur during an approved maintenance window?

Important distinction:

The logs confirm the account deletion and related group membership changes. However, they do not independently prove that every file owned by `batman` outside the home directory was deleted.

**Key takeaway:**

A SOC Analyst must correlate log entries with organizational context, authorization records, account responsibilities, and surrounding activities before deciding whether an event is suspicious.

---



### 1. هدف المختبر

الهدف من هذا المختبر هو فهم كيفية تسجيل Linux لعمليات إدارة المستخدمين والمجموعات داخل:

`/var/log/auth.log`

وكيف يستطيع محلل SOC التحقيق في هذه الأحداث.

يشمل المختبر:

- إنشاء حساب مستخدم.
- تغيير كلمة المرور.
- إضافة مستخدم إلى مجموعة.
- حذف حساب مستخدم.
- إزالة عضوية المستخدم من المجموعات.
- تحليل سجلات `sudo` و`userdel`.

### 2. العمليات التي نُفذت

خلال المختبر، نفذنا العمليات التالية:

- إنشاء مستخدم تجريبي باسم `batman`.
- تغيير كلمة المرور الخاصة به.
- إضافته إلى مجموعة `developers`.
- حذف الحساب ومجلده المنزلي باستخدام:

```bash
sudo userdel -r batman
```

الخيار `-r` يطلب حذف مجلد المستخدم المنزلي ومحتوياته، بالإضافة إلى Mail Spool إن وُجد.

بعد ذلك، حذفنا مجموعة `developers` أيضًا.

### 3. سجل تغيير كلمة المرور

السجل:

```text
2026-12-09T23:16:45.921884+03:00 nasser-HUAWEI-MateBook-E passwd[19345]: pam_unix(passwd:chauthtok): password changed for batman
```

التحليل:

- العملية: `passwd`
- رقم العملية: `19345`
- وحدة PAM: `pam_unix`
- الحدث: تم تغيير كلمة مرور المستخدم `batman`.

منظور SOC:

هذا السجل يؤكد تغيير كلمة المرور، لكنه لا يحدد الشخص الذي نفذ العملية. نحتاج إلى سجلات إضافية لمعرفة من بدأ الإجراء.

### 4. إضافة مستخدم إلى مجموعة

السجلات:

```text
2026-12-09T12:03:55.742540+03:00 nasser-HUAWEI-MateBook-E sudo: nasser : TTY=/dev/pts/0 ; PWD=/home/nasser ; USER=root ; COMMAND=/usr/sbin/usermod -aG developers batman
2026-12-09T12:03:55.751092+03:00 nasser-HUAWEI-MateBook-E usermod[5773]: add 'batman' to group 'developers'
2026-12-09T12:03:55.754680+03:00 nasser-HUAWEI-MateBook-E usermod[5773]: add 'batman' to shadow group 'developers'
```

التحليل:

السجل الأول يوثق تنفيذ أمر `sudo`:

- المستخدم المنفذ: `nasser`.
- الطرفية: `/dev/pts/0`.
- مجلد العمل: `/home/nasser`.
- المستخدم المستهدف بالصلاحيات: `root`.
- الأمر: إضافة `batman` إلى مجموعة `developers`.

السجلان التاليان يؤكدان إضافة المستخدم إلى المجموعة وتحديث معلومات العضوية في Shadow Group.

منظور SOC:

إضافة مستخدم إلى مجموعة قد تزيد صلاحيات وصوله، بحسب الصلاحيات المرتبطة بهذه المجموعة.

يجب على محلل SOC التحقق مما إذا كانت الإضافة مصرحًا بها، وما إذا كانت المجموعة تمنح الوصول إلى موارد حساسة.

### 5. حذف حساب المستخدم

الأمر المستخدم:

```bash
sudo userdel -r batman
```

السجلات الناتجة:

```text
2026-12-10T10:12:52.753813+03:00 nasser-HUAWEI-MateBook-E sudo: nasser : TTY=/dev/pts/0 ; PWD=/home/nasser ; USER=root ; COMMAND=/usr/sbin/userdel -r batman
2026-12-10T10:12:52.781397+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: delete user 'batman'
2026-12-10T10:12:52.784465+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: delete 'batman' from group 'users'
2026-12-10T10:12:52.784536+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: delete 'batman' from group 'developers'
2026-12-10T10:12:52.784600+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: removed group 'batman' owned by 'batman'
2026-12-10T10:12:52.784688+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: removed shadow group 'batman' owned by 'batman'
2026-12-10T10:12:52.784776+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: delete 'batman' from shadow group 'users'
2026-12-10T10:12:52.784900+03:00 nasser-HUAWEI-MateBook-E userdel[26636]: delete 'batman' from shadow group 'developers'
```

التحليل:

**السجل الأول – sudo**

يوثق أن المستخدم `nasser` نفذ أمر حذف الحساب باستخدام صلاحيات root.

**السجل الثاني – حذف المستخدم**

يؤكد حذف حساب `batman`.

**السجل الثالث والرابع – إزالة عضوية المجموعات**

يؤكدان إزالة `batman` من مجموعتي `users` و`developers`.

**السجل الخامس – حذف المجموعة الأساسية**

يؤكد حذف المجموعة التي تحمل اسم `batman` والتي كانت مرتبطة بالحساب المحذوف.

**السجل السادس – حذف Shadow Group**

يؤكد إزالة سجل المجموعة المقابل من قاعدة بيانات Shadow Group.

**السجل السابع والثامن – إزالة عضوية Shadow Group**

يؤكدان إزالة `batman` من عضوية مجموعتي `users` و`developers` في قاعدة بيانات Shadow Group.

منظور SOC:

جميع السجلات من الثاني إلى الثامن تحمل رقم العملية نفسه `26636`.

هذا يعني أنها رسائل متعددة ناتجة عن عملية `userdel` واحدة، وليست عمليات حذف مستقلة.

### 6. البحث داخل سجلات المصادقة

الأمر المستخدم:

```bash
sudo grep 'batman' /var/log/auth.log
```

يبحث هذا الأمر عن جميع السجلات التي تحتوي على اسم المستخدم `batman` داخل سجل المصادقة.

وقد سُجل تنفيذ أمر البحث نفسه:

```text
2026-12-10T10:17:31.154943+03:00 nasser-HUAWEI-MateBook-E sudo: nasser : TTY=/dev/pts/0 ; PWD=/home/nasser ; USER=root ; COMMAND=/usr/bin/grep batman /var/log/auth.log
```

هذا السجل يوثق عملية بحث داخل ملف السجلات، وليس تعديلًا أو حذفًا للحساب.

### 7. التحقيق من منظور SOC وأهم الاستنتاجات

لا ينبغي تصنيف عملية حذف الحساب على أنها نشاط ضار تلقائيًا.

يجب على محلل SOC التحقيق في الأسئلة التالية:

- لماذا تم حذف الحساب؟
- ما طبيعة الحساب وما مسؤولياته؟
- هل هو حساب موظف عادي أم حساب خدمة (Service Account)؟
- هل كان الحساب يمتلك صلاحيات للوصول إلى أنظمة أو موارد حساسة؟
- هل الشخص الذي نفذ الحذف مخوّل بذلك؟
- هل حدث الحذف خلال فترة صيانة أو تغيير معتمدة؟

ملاحظة مهمة:

تؤكد السجلات حذف الحساب والتغييرات المرتبطة بعضوية المجموعات، لكنها لا تثبت بمفردها حذف جميع الملفات التي كان يملكها المستخدم خارج مجلده المنزلي.

**الخلاصة:**

يجب على محلل SOC ربط السجلات بسياق المؤسسة، وسجلات التصاريح، ومسؤوليات الحساب، والأنشطة المحيطة بالحدث قبل تحديد ما إذا كان النشاط مشبوهًا أم لا.
