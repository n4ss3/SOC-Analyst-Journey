# Linux Fundamentals

## Overview

This document contains practical notes and commands learned while studying Linux fundamentals, with a focus on skills relevant to Security Operations Center (SOC) analysis.

## 1. Navigation and Directories

**Command: Description**

`pwd`: Displays the current working directory.

`ls`: Lists files and directories.

`ls -la`: Lists all files, including hidden files, with details.

`cd`: Changes the current directory.

`cd ..`: Moves to the parent directory.

`cd ~`: Moves to the user's home directory.

## 2. File Management

**Command: Description**

`touch`: Creates an empty file.

`mkdir`: Creates a directory.

`cp`: Copies files.

`cp -r`: Copies directories recursively.

`mv`: Moves or renames files and directories.

`rm`: Removes files.

`rm -r`: Removes directories and their contents recursively.

## 3. Reading and Searching Files

**Command: Description**

`cat`: Displays file contents.

`less`: Reads files interactively.

`head`: Displays the first lines of a file.

`tail`: Displays the last lines of a file.

`tail -f`: Monitors new log entries in real time.

`grep`: Searches for specific patterns in files.

`find`: Searches for files and directories.

`file`: Identifies file types.

## 4. Users and Permissions

**Command: Description**

`whoami`: Displays the current username.

`id`: Displays user and group information.

`sudo`: Executes commands with elevated privileges.

`useradd`: Creates a user account.

`usermod`: Modifies a user account.

`passwd`: Changes a user's password.

## 5. Linux Log Analysis

Linux logs provide valuable information about system activities, authentication events, and potential security incidents.

### Important Log Files

**`/var/log/auth.log`**

Contains authentication events and sudo activity.

**`/var/log/syslog`**

Contains general system events.

**`/var/log/dpkg.log`**

Contains package installation and management activity.

### Useful Commands for Log Analysis

**Monitor authentication events in real time:**

```bash
sudo tail -f /var/log/auth.log
```

Monitors new authentication events as they are added to the log.

**Search for authentication failures:**

```bash
sudo grep 'authentication failure' /var/log/auth.log
```

Searches for authentication failure messages in the authentication log.

## 6. SOC Relevance

Linux fundamentals are important for SOC analysts because they help with:

- Monitoring authentication activity.
- Investigating failed login attempts.
- Identifying suspicious user activity.
- Reading and analyzing system logs.
- Understanding basic system operations.

## Learning Status

The following topics have been studied and practiced:

- Linux navigation and directory management.
- File creation, copying, moving, and deletion.
- Reading and searching files.
- Basic user and permission management.
- Introduction to Linux log monitoring and analysis.

---

*This document is part of my ongoing SOC Analyst learning journey.*










# أساسيات Linux (Linux Fundamentals)

## نظرة عامة

يحتوي هذا المستند على ملاحظات وأوامر عملية تعلمتها خلال دراسة أساسيات نظام Linux، مع التركيز على المهارات المهمة لمحلل مركز العمليات الأمنية (SOC Analyst).

## 1. التنقل بين المجلدات والمسارات

**الأمر: الوصف**

`pwd`: يعرض المسار الحالي الذي تعمل بداخله.

`ls`: يعرض الملفات والمجلدات الموجودة في المسار الحالي.

`ls -la`: يعرض جميع الملفات، بما فيها المخفية، مع تفاصيل إضافية.

`cd`: يستخدم للتنقل بين المجلدات.

`cd ..`: ينتقل إلى المجلد الأب.

`cd ~`: ينتقل إلى المجلد الرئيسي للمستخدم.

## 2. إدارة الملفات والمجلدات

**الأمر: الوصف**

`touch`: ينشئ ملفًا فارغًا.

`mkdir`: ينشئ مجلدًا جديدًا.

`cp`: ينسخ الملفات.

`cp -r`: ينسخ المجلدات ومحتوياتها بشكل متكرر.

`mv`: ينقل الملفات والمجلدات أو يعيد تسميتها.

`rm`: يحذف الملفات.

`rm -r`: يحذف المجلدات ومحتوياتها بشكل متكرر.

## 3. قراءة الملفات والبحث داخلها

**الأمر: الوصف**

`cat`: يعرض محتويات الملف.

`less`: يتيح قراءة الملفات والتنقل داخلها.

`head`: يعرض الأسطر الأولى من الملف.

`tail`: يعرض الأسطر الأخيرة من الملف.

`tail -f`: يراقب الإضافات الجديدة إلى الملف لحظيًا.

`grep`: يبحث عن نصوص أو أنماط محددة داخل الملفات.

`find`: يبحث عن الملفات والمجلدات.

`file`: يحدد نوع الملف.

## 4. المستخدمون والصلاحيات

**الأمر: الوصف**

`whoami`: يعرض اسم المستخدم الحالي.

`id`: يعرض معلومات المستخدم والمجموعات التي ينتمي إليها.

`sudo`: ينفذ الأوامر بصلاحيات إدارية.

`useradd`: ينشئ حساب مستخدم جديدًا.

`usermod`: يعدّل حساب مستخدم.

`passwd`: يغيّر كلمة مرور المستخدم.

## 5. تحليل سجلات Linux (Linux Log Analysis)

تحتوي سجلات Linux على معلومات مهمة حول أنشطة النظام، وأحداث المصادقة، والأنشطة التي قد تشير إلى حوادث أمنية.

### أهم ملفات السجلات

**`/var/log/auth.log`**

يحتوي على أحداث المصادقة واستخدام sudo.

**`/var/log/syslog`**

يحتوي على الأحداث العامة للنظام.

**`/var/log/dpkg.log`**

يحتوي على أنشطة تثبيت الحزم وإدارتها.

### أوامر مفيدة لتحليل السجلات

**مراقبة أحداث المصادقة لحظيًا:**

```bash
sudo tail -f /var/log/auth.log
```

يراقب الأحداث الجديدة التي تضاف إلى سجل المصادقة.

**البحث عن حالات فشل المصادقة:**

```bash
sudo grep 'authentication failure' /var/log/auth.log
```

يبحث عن رسائل فشل المصادقة داخل سجل المصادقة.

## 6. أهمية Linux لمحلل SOC

تساعد أساسيات Linux محلل SOC في:

- مراقبة أنشطة المصادقة وتسجيل الدخول.
- التحقيق في محاولات تسجيل الدخول الفاشلة.
- اكتشاف الأنشطة المشبوهة للمستخدمين.
- قراءة سجلات النظام وتحليلها.
- فهم العمليات الأساسية لنظام التشغيل.

## حالة التعلم

تمت دراسة وتطبيق الموضوعات التالية:

- التنقل بين المجلدات وإدارة المسارات.
- إنشاء الملفات والمجلدات ونسخها ونقلها وحذفها.
- قراءة الملفات والبحث داخلها.
- أساسيات إدارة المستخدمين والصلاحيات.
- مقدمة في مراقبة سجلات Linux وتحليلها.

---

*يمثل هذا المستند جزءًا من رحلتي المستمرة لتعلم مهارات محلل مركز العمليات الأمنية (SOC Analyst).*
