<div dir=rtl>

این ماژول امکان مدیریت پروکسی‌های سیستم (HTTP، HTTPS و SOCKS5) را از طریق **API ساده با دستورات خطی** فراهم می‌کند و خروجی را **به صورت استریم خط به خط** به کاربر برمی‌گرداند.

## مسیر این ماژول در پروژه

 Freedom-Guard/Freedom-Core/internal/proxy

**فایل‌های اصلی:**  
- `proxy_handler.go` → شامل `ProxyStreamHandler`  
- `sysproxy.go`, `sysproxy_windows.go`, `sysproxy_unix.go` → شامل پیاده‌سازی‌های سیستم‌عامل‌های مختلف برای مدیریت پروکسی  

---

## قابلیت‌ها

- تنظیم پروکسی HTTP، HTTPS و SOCKS5  
- مشاهده وضعیت فعلی پروکسی  
- غیرفعال کردن پروکسی‌ها  
- امکان تغییر تنها یک پروکسی بدون دستکاری بقیه  
- خروجی به صورت **خط به خط و استریم**  

---

## متد HTTP

- **GET**  
- **Query Parameter:** `args`  

### مثال‌ها:

1. **تنظیم HTTP پروکسی با پورت مشخص**
```
GET /proxy/start?args=set:HTTP=127.0.0.1:8080,Enable=true
```

2. **تنظیم SOCKS5 پروکسی**
```
GET /proxy/start?args=set:SOCKS=127.0.0.1:1080,Enable=true
```

3. **خواندن وضعیت پروکسی**
```
GET /proxy/start?args=get
```

4. **غیرفعال کردن پروکسی**
```
GET /proxy/start?args=clear
```

---

## پارامترهای دستور `set`

- `HTTP`, `HTTPS`, `SOCKS` → host و port با فرمت `host:port`  
- `Enable` → فعال/غیرفعال کردن پروکسی (`true` یا `false`)  

> می‌توان فقط یکی از پروکسی‌ها را تنظیم کرد.

---

## خروجی

- **خط به خط استریم می‌شود**  
- پیام `"done"` پایان استریم را مشخص می‌کند  
- در صورت قطع شدن عملیات، پیام `"aborted"` ارسال می‌شود  

**نمونه خروجی:**
```

proxy set: {HTTPHost:127.0.0.1 HTTPPort:8080 HTTPSHost: HTTPSPort:0 SOCKSHost: SOCKSPort:0 Enable\:true}
done

```

---

## نکات مهم

1. دستورات بدون نیاز به JSON یا body و فقط از query string گرفته می‌شوند.  
2. فقط یک پروکسی (HTTP، HTTPS یا SOCKS) می‌تواند در یک دستور تنظیم شود.  
3. برای اعمال تغییرات در سطح سیستم ممکن است نیاز به دسترسی ادمین/روت باشد.  
4. خروجی استریم به کلاینت امکان مشاهده لحظه‌ای تغییرات را می‌دهد.

</div>
