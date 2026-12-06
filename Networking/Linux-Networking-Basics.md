# Linux Networking Basics



### Overview

As part of my SOC Analyst learning journey, I practiced basic network troubleshooting and inspection using Linux commands on Ubuntu.

### Commands Practiced

**1. `ip addr`**

Used to inspect network interfaces and their IP addresses.

**2. `ip -br addr`**

Displayed network interfaces and their IP addresses in a shorter format.

**3. `ip route`**

Used to inspect the routing table and identify the default gateway.

**4. `ip neigh`**

Displayed neighboring devices discovered through the local network.

**5. `ping`**

Tested network connectivity to the local gateway, a public IP address, and a domain name.

**6. `nslookup`**

Used to query DNS and retrieve the IP addresses associated with a domain.

### Practical Lab

During the exercises, I inspected my Ubuntu network configuration and identified:

- Network Interface: `wlp1s0`
- Local IPv4 Address: `172.20.10.3/28`
- Network Address: `172.20.10.0/28`
- Broadcast Address: `172.20.10.15`
- Default Gateway: `172.20.10.1`

I also inspected the local neighbor table and identified the gateway's MAC address.

### Connectivity Testing

I performed connectivity tests against:

- Local Gateway: `172.20.10.1`
- Public IP: `8.8.8.8`
- Domain: `google.com`

The tests completed successfully.

### DNS Resolution

Using `nslookup`, I inspected DNS resolution for `google.com` and observed both IPv4 and IPv6 addresses.

I also learned that `127.0.0.53` is the local DNS stub resolver used by Ubuntu.

### SOC Relevance

These commands provide a practical starting point for network investigation in a SOC environment.

They help identify:

- Network interfaces and assigned IP addresses.
- Default gateways and routing information.
- Neighboring devices on the local network.
- Basic connectivity problems.
- DNS resolution results.

---



### نظرة عامة

ضمن رحلتي لتعلم SOC Analyst، طبقت أساسيات فحص الشبكات واستكشاف مشاكل الاتصال باستخدام أوامر Linux على Ubuntu.

### الأوامر التي تدربت عليها

**1. `ip addr`**

يُستخدم لفحص واجهات الشبكة وعناوين IP المرتبطة بها.

**2. `ip -br addr`**

يعرض واجهات الشبكة وعناوين IP بتنسيق مختصر.

**3. `ip route`**

يُستخدم لفحص جدول التوجيه وتحديد البوابة الافتراضية (Default Gateway).

**4. `ip neigh`**

يعرض الأجهزة المجاورة التي تم اكتشافها عبر الشبكة المحلية.

**5. `ping`**

يختبر الاتصال بالبوابة المحلية وعنوان IP خارجي واسم نطاق.

**6. `nslookup`**

يُستخدم للاستعلام عن DNS واستخراج عناوين IP المرتبطة باسم النطاق.

### التطبيق العملي

خلال التمارين، فحصت إعدادات الشبكة في Ubuntu وتعرفت على المعلومات التالية:

- واجهة الشبكة: `wlp1s0`
- عنوان IPv4 المحلي: `172.20.10.3/28`
- عنوان الشبكة: `172.20.10.0/28`
- عنوان البث: `172.20.10.15`
- البوابة الافتراضية: `172.20.10.1`

كما فحصت جدول الأجهزة المجاورة وتعرفت على عنوان MAC الخاص بالبوابة الافتراضية.

### اختبار الاتصال

نفذت اختبارات اتصال مع:

- البوابة المحلية: `172.20.10.1`
- عنوان IP عام: `8.8.8.8`
- اسم النطاق: `google.com`

نجحت اختبارات الاتصال.

### فحص DNS

باستخدام `nslookup`، فحصت عملية ترجمة اسم النطاق `google.com` ولاحظت ظهور عناوين IPv4 وIPv6.

وتعلمت أيضًا أن `127.0.0.53` هو عنوان محلل DNS المحلي (Local DNS Stub Resolver) المستخدم في Ubuntu.

### أهمية هذه المهارات في SOC

تُشكل هذه الأوامر نقطة بداية عملية لفحص الشبكات والتحقيق في مشاكل الاتصال داخل بيئة SOC.

وتساعد على تحديد:

- واجهات الشبكة وعناوين IP المخصصة لها.
- البوابة الافتراضية ومعلومات التوجيه.
- الأجهزة المجاورة في الشبكة المحلية.
- مشاكل الاتصال الأساسية.
- نتائج استعلامات DNS.
