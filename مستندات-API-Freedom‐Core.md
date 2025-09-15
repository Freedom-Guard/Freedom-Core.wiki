<div dir=rtl>

این مستندات تمامی مسیرهای موجود در سرور را توضیح می‌دهد و نحوه استفاده از پارامترهای ورودی (`args`) را برای کاربران شرح می‌دهد.  
API برای مدیریت سرویس‌های **Hiddify**، **SingBox** و **Xray** طراحی شده است.

پورت پیشفرض 8087 است.

---

## نحوه ارسال آرگومان‌ها

برای ارسال آرگومان به سرویس‌ها، از query parameter `args` استفاده می‌کنیم.  
می‌توانید چندین آرگومان را با تکرار پارامتر `args` ارسال کنید:

```
http://localhost:8087/hiddify/start?args=--help&args=run
```

> در این مثال آرگومان‌ها به ترتیب `--help` و `run` به هسته Hiddify ارسال می‌شوند.

---

## جدول مسیرها (Endpoints)

| مسیر | روش HTTP | توضیحات | مثال استفاده |
|------|----------|---------|---------------|
| `/hiddify/start` | GET | شروع سرویس Hiddify با آرگومان‌های اختیاری | `http://localhost:8087/hiddify/start?args=--config&args=config.json` |
| `/hiddify/stop` | GET | متوقف کردن سرویس Hiddify | `http://localhost:8087/hiddify/stop` |
| `/singbox/start` | GET | شروع سرویس SingBox با آرگومان‌های اختیاری | `http://localhost:8087/singbox/start?args=--verbose` |
| `/singbox/stop` | GET | متوقف کردن سرویس SingBox | `http://localhost:8087/singbox/stop` |
| `/xray/start` | GET | شروع سرویس Xray با آرگومان‌های اختیاری | `http://localhost:8087/xray/start?args=--loglevel&args=debug` |
| `/xray/stop` | GET | متوقف کردن سرویس Xray | `http://localhost:8087/xray/stop` |
| `/version` | GET | دریافت نسخه جاری برنامه | `http://localhost:8087/version` |
| `/kill` | GET | خاموش کردن هسته آزادی (هسته پس از نیم ثانیه متوقف می‌شود) | `http://localhost:8087/kill` |

---

## نکات مهم

1. **ارسال چند آرگومان:**  
   برای ارسال چند آرگومان، هر آرگومان را با پارامتر `args` جداگانه ارسال کنید:
```
?args=arg1&args=arg2&args=arg3
```

2. **توقف سرویس‌ها:**  
مسیرهای `/stop` فقط سرویس مربوطه را متوقف می‌کنند و تاثیری روی دیگر سرویس‌ها ندارند.

3. **خاموش کردن سرور:**  
فراخوانی مسیر `/kill` باعث توقف کل سرور خواهد شد. استفاده از آن فقط در شرایط ضروری توصیه می‌شود.

4. **نسخه برنامه:**  
مسیر `/version` برای بررسی نسخه جاری برنامه استفاده می‌شود و هیچ آرگومانی دریافت نمی‌کند.

## نمونه کامل استفاده از API

- شروع سرویس Hiddify با آرگومان‌های خاص:
```
http://localhost:8087/hiddify/start?args=--config&args=http://config.com/raw
```

- شروع سرویس Xray با حالت Debug:
```
http://localhost:8087/xray/start?args=--loglevel&args=debug
```

- بررسی نسخه برنامه:
```
http://localhost:8087/version
```

- متوقف کردن سرویس SingBox:
```
http://localhost:8087/singbox/stop
```

- خاموش کردن سرور و هسته:
```
http://localhost:8087/kill
```

## استفاده از FCORE-WEB

می‌توانید از ابزار [FCORE-WEB](https://freedom-guard.github.io/FCORE-WEB-CLI/) برای تست و مدیریت مسیرهای API استفاده کنید.  

**نکات مهم:**
- نیازی به نوشتن `http://localhost:8087` نیست.
- در بخش **Path** فقط مسیر موردنظر را وارد کنید، مثل `/kill` یا `/version`.
- در بخش **Query args** آرگومان‌ها را به شکل زیر وارد کنید:
```
args=arg1&args=arg2&args=arg3
```

</div>