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
