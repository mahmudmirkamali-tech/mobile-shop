# 📱 Mobile Shop - Telegram Price OCR Bot

یک ربات خودکار برای استخراج قیمت موبایل از عکس‌ها و مدیریت آن‌ها در Google Sheets و کانال تلگرام.

## ✨ ویژگی‌ها

- 📸 **استخراج تصویر**: دریافت عکس لیست قیمت از طریق تلگرام
- 🔍 **OCR هوشمند**: استخراج متن از تصویر با پشتیبانی فارسی
- 🤖 **پردازش AI**: تجزیه و تنظیم داده‌ها با OpenAI GPT-4
- 📊 **ذخیره‌سازی**: نوشتن داده‌ها در Google Sheets
- 📢 **انتشار خودکار**: ارسال خلاصه قیمت‌ها به کانال تلگرام
- ✅ **اطلاع‌رسانی**: ارسال پیام تایید به مدیر

## 🏗️ معماری پروژه

```
Mobile Shop Bot Workflow:
┌─────────────────┐
│ Telegram Trigger│
└────────┬────────┘
         │
    ┌────▼─────┐
    │ Has Photo?│
    └────┬─────┘
    ┌───┴──────┐
    │           │
  [YES]       [NO]
    │           │
    ▼           ▼
[Download]  [Error Reply]
    │
    ▼
[OCR Space]
    │
    ▼
[Extract Text]
    │
    ▼
[OpenAI Parse]
    │
    ▼
[Normalize JSON]
    │
    ▼
[Clear Sheet]
    │
    ▼
[Append Rows]
    │
    ▼
[Build Summary]
    │
    ▼
[Post To Channel]
    │
    ▼
[Notify Admin]
```

## 🚀 نحوه راه‌اندازی

### پیش‌نیازها

- حساب **n8n** (خود‌میزبانی یا ابری)
- **Telegram Bot Token**
- **API Key برای OCR.space**
- **OpenAI API Key**
- **Google Sheets API** و **OAuth2 Credentials**

### گام‌های نصب

#### 1. تنظیم n8n
```bash
# اگر n8n را خود‌میزبانی می‌کنید
npm install -g n8n
n8n start
```

#### 2. وارد کردن Workflow
- به n8n رفته و یک workflow جدید ایجاد کنید
- محتوای `telegram-price-ocr.json` را کپی کنید
- از طریق **Import** در n8n آپلود کنید

#### 3. تنظیم Credentials

#### الف) Telegram
1. تلگرام را باز کنید و **@BotFather** را جستجو کنید
2. دستور `/newbot` را بفرستید
3. نام و نام‌کاربری ربات را انتخاب کنید
4. توکن را کپی کنید
5. در n8n، credentials جدید برای Telegram اضافه کنید

#### ب) OCR.space
1. به [ocr.space](https://ocr.space/ocrapi) بروید
2. API Key رایگان تقاضا کنید
3. در environment variables: `OCRSPACE_API_KEY`

#### ج) OpenAI
1. به [platform.openai.com](https://platform.openai.com) بروید
2. API Key ایجاد کنید
3. در n8n credentials اضافه کنید

#### د) Google Sheets
1. [Google Cloud Console](https://console.cloud.google.com) باز کنید
2. پروژه جدید ایجاد کنید
3. Google Sheets API و Google Drive API فعال کنید
4. Service Account ایجاد کنید
5. OAuth2 Credentials به n8n اضافه کنید

### 4. جایگزین کردن متغیرها

فایل `telegram-price-ocr.json` را باز کنید و موارد زیر را جایگزین کنید:

```json
// خط 21, 64, 84, 305: 
"REPLACE_TELEGRAM_CRED_ID" → ID واقعی Telegram credential

// خط 186:
"REPLACE_OPENAI_CRED_ID" → ID واقعی OpenAI credential

// خط 220, 251:
"REPLACE_GOOGLE_CRED_ID" → ID واقعی Google credential

// خط 208, 229:
"REPLACE_GOOGLE_SHEET_ID" → ID واقعی Google Sheet

// خط 272:
"@REPLACE_YOUR_CHANNEL" → نام کانال تلگرام (@channel_name)

// خط 292:
"REPLACE_ADMIN_CHAT_ID" → ID chat مدیر (عدد)
```

### 5. Environment Variables

فایل `.env` ایجاد کنید:
```env
TELEGRAM_BOT_TOKEN=your_bot_token_here
OCRSPACE_API_KEY=your_ocr_api_key
OPENAI_API_KEY=your_openai_key
GOOGLE_SHEET_ID=your_sheet_id
```

## 📊 ساختار Google Sheet

Sheet باید دارای ستون‌های زیر باشد:

| model | cash_price | stock | updated_at |
|-------|-----------|-------|-----------|
| Samsung A15 | 12,500,000 | ✅ | 1403/04/11 |
| iPhone 15 | 45,000,000 | ✅ | 1403/04/11 |

## 🔧 استفاده

### برای کاربران

1. تلگرام را باز کنید
2. ربات را جستجو کنید: `/start`
3. عکس لیست قیمت را ارسال کنید
4. ربات خودکار متن را استخراج می‌کند
5. داده‌ها در Google Sheets به‌روز می‌شود
6. خلاصه به کانال ارسال می‌شود

### مثال Workflow

```
[تصویر ارسال] 
    ↓
[بررسی عکس]
    ↓
[دانلود تصویر]
    ↓
[استخراج متن با OCR]
    ↓
[تجزیه با AI]
    ↓
[تنظیم فرمت]
    ↓
[به‌روزرسانی Google Sheets]
    ↓
[ارسال پیام به کانال]
    ↓
[اطلاع‌رسانی موفقیت]
```

## 📋 فرمت استخراج شده

سیستم JSON زیر را استخراج می‌کند:

```json
{
  "model": "Samsung A15",
  "cash_price": "12,500,000",
  "stock": "دردسترس",
  "updated_at": "1403/04/11 14:30"
}
```

## 🛠️ حل مشکلات

### مشکل: "OCR text is empty"
- تصویر را با کیفیت بالاتر ارسال کنید
- مطمئن شوید متن در عکس واضح است
- `OCRSPACE_API_KEY` را بررسی کنید

### مشکل: "Invalid JSON from AI"
- OpenAI API quota کافی نیست
- مدل تغییر کنید: `gpt-4o-mini` → `gpt-3.5-turbo`
- Temperature را بررسی کنید (قیمت فعلی: 0.1)

### مشکل: "Google Sheets permission denied"
- Sheet ID صحیح است؟
- Service Account دسترسی دارد؟
- OAuth2 token منقضی نشده است؟

### مشکل: "Telegram bot not responding"
- Bot token صحیح است؟
- Bot به کانال اضافه شده است؟
- فایروال یا proxy مسدود نمی‌کند؟

## 🔐 امنیت

- **هرگز** credential‌ها را Commit نکنید
- `.gitignore` از secrets محافظت می‌کند
- Environment variables استفاده کنید
- n8n secrets feature استفاده کنید

## 📚 منابع

- [n8n Documentation](https://docs.n8n.io)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [OCR.space API](https://ocr.space/ocrapi)
- [OpenAI API](https://platform.openai.com/docs)
- [Google Sheets API](https://developers.google.com/sheets/api)

## 🤝 مشارکه

برای بهتر کردن پروژه:
1. Issue ایجاد کنید
2. Fork کنید
3. Branch جدید بسازید
4. تغییرات را Commit کنید
5. Pull Request ارسال کنید

## 📝 مجوز

این پروژه تحت مجوز **MIT** منتشر شده است.

## ✉️ تماس

سوالی دارید؟ یک issue باز کنید یا مستقیماً تماس بگیرید.

---

**آخرین بروزرسانی:** 1403/04/01
**نسخه:** 1.0.0
