# SnwLLAMA-Luncher
PowerShell + WPF desktop chat UI for Ollama &amp; llama.cpp — dual theme, RTL, live code preview.

<div align="center">

# 🦙 SnwOllamaChat 1st Clone!

**واجهة دردشة سطح مكتب أنيقة لنماذج الذكاء الاصطناعي المحلية**

[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-blue?logo=powershell)](https://microsoft.com/powershell)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D4?logo=windows)](https://microsoft.com/windows)
[![Ollama](https://img.shields.io/badge/Ollama-Compatible-black)](https://ollama.com)
[![llama.cpp](https://img.shields.io/badge/llama.cpp-Compatible-orange)](https://github.com/ggerganov/llama.cpp)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-0.220-purple.svg)](CHANGELOG.md)

</div>

---

## ✨ المميزات

- 🎨 **نظام تصميم مزدوج** - وضع فاتح / داكن عالي التباين
- 🌍 **دعم RTL / LTR** - واجهة عربية وإنجليزية كاملة
- 💻 **معاينة الأكواد** - تبويبات جانبية للـ HTML/CSS/JS/Tables مع عرض ويب حيّ
- 📊 **عرض Markdown كامل** - جداول، أكواد، اقتباسات، قوائم
- 🔌 **متعدد الخوادم** - Ollama و llama.cpp (llama-server)
- 📎 **إرفاق الملفات** - سحب وإفلات، صور، نصوص، أكواد
- 💾 **حفظ المحادثات** - ملفات JSON + جلسات حديثة
- ⚡ **بث مباشر (Streaming)** - ردود لحظية بدون انتظار
- 🔄 **إعادة التوليد والتعديل** - Regenerate / Edit أي رسالة
- ⚙️ **إعدادات متقدمة** - Temperature, TopP, NumCtx, Seed... إلخ

## 🖼️ لقطات الشاشة

| الوضع الداكن | الوضع الفاتح |
|:---:|:---:|
| ![Dark](Screenshot%202026-12-11%20203452%20dark.png) | ![Light](Screenshot%202026-12-11%20204031%20light.png) |

## 🚀 التثبيت السريع

### المتطلبات
- **Windows 10/11**
- **PowerShell 5.1+** (مثبت مسبقاً)
- **.NET Framework 4.7.2+**
- **[Ollama](https://ollama.com/download)** أو **[llama.cpp](https://github.com/ggerganov/llama.cpp)**

### التشغيل

```powershell
# 1. استنساخ المستودع
git clone https://github.com/YOUR_USERNAME/SnwOllamaChat.git
cd SnwOllamaChat

# 2. تحميل نموذج (مثال)
ollama pull llama3.2:1b

# 3. تشغيل التطبيق
.\src\SnwOllamaChat.ps1
```

أو انقر نقراً مزدوجاً على `run.bat`.

> ⚠️ إذا واجهت خطأ في سياسة التنفيذ:
> ```powershell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
> ```

## 🎯 الاستخدام

| الاختصار | الوظيفة |
|---|---|
| `Enter` | إرسال الرسالة |
| `Shift + Enter` | سطر جديد |
| `Ctrl + Enter` | إرسال (اختياري من الإعدادات) |
| `Drag & Drop` | إرفاق ملف |

## ⚙️ الإعدادات

تُحفظ الإعدادات في:
```
%APPDATA%\SnwOllamaChat\settings.json
```

المحادثات المحفوظة:
```
%APPDATA%\SnwOllamaChat\conversations\
```

## 🛠️ المساهمة

اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) قبل إرسال PR.

## 📄 الترخيص

هذا المشروع مرخّص تحت [MIT License](LICENSE).

## 🙏 شكر وتقدير

- [Ollama](https://ollama.com) - خادم النماذج المحلية
- [llama.cpp](https://github.com/ggerganov/llama.cpp) - محرك الاستدلال
- مجتمع PowerShell مفتوح المصدر
