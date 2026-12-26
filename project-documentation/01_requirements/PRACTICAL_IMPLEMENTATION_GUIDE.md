# دليل التطبيق العملي — المتطلبات والأصول والأمن

يربط هذا الملف متطلبات المرحلة الأولى بمكان تنفيذها في المشروع وبمثال عملي يفهمه المطور.

## 1. جرد الأصول

**الملف المرجعي:** `PHASE1_SECURITY_REQUIREMENTS.md`

| الأصل | أين يوجد في الكود | مثال عملي |
| --- | --- | --- |
| حسابات المستخدمين | `backend/authentication/models.py` | يحوي الاسم والدور والفندق المخصص وحالة الحساب و2FA |
| الحجوزات | `backend/bookings/models.py` | يحتوي `Booking.user` و`Booking.hotel` و`Booking.room` |
| المدفوعات والفواتير | `backend/payments/models.py` | يحتوي `Payment`, `Invoice`, `BookingServiceCharge` |
| سجل التدقيق | `backend/core/models.py` | يحتوي `AuditLog`, `LoginAuditLog`, `SecurityAlert` |
| الأقفال الذكية | `backend/room_access/models.py` | يحتوي حالة القفل والاعتمادات والزمن والبطارية |

## 2. CIA: السرية والسلامة والتوافرية

### السرية

المثال العملي في تشفير رقم الهوية:

1. الحقل يعرف في `backend/bookings/models.py` كـ `EncryptedCharField`.
2. عند الحفظ، تنادي `get_prep_value()` من `backend/core/fields.py`.
3. تحوّل القيمة إلى AES-256-GCM في `backend/core/encryption.py`.
4. عند القراءة، تفك القيمة وتسلم إلى التطبيق فقط.

التطبيق يستخدم أيضاً مفاتيح من البيئة:

- `FIELD_ENCRYPTION_KEY`
- `JWT_SECRET_KEY`
- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`

التعريف موجود في `backend/hotel_management/settings.py`.

### السلامة

مثال الدفع:

1. ينشئ المستخدم Payment.
2. الدالة تتحقق أن المبلغ موجب ولا يتجاوز مبلغ الفاتورة.
3. تُفتح transaction ذرية.
4. يُقفل سجل الدفع بـ `select_for_update()`.
5. لا يقبل النظام تأكيد Hosted Checkout يدوياً؛ ينتظر Webhook موثقاً.

المرجع: `backend/payments/views.py` و`backend/payments/models.py`.

### التوافرية

مثال عملي:

- Health endpoint: `backend/hotel_management/urls.py`
- Docker healthcheck: `docker-compose.yml`
- Redis/Celery: إعدادات Redis داخل `backend/hotel_management/settings.py`
- إعادة تشغيل الحاويات: `restart: unless-stopped`

## 3. المصادقة وكلمة المرور

الإعداد موجود في `backend/hotel_management/settings.py`:

- Argon2 أولاً.
- fallback لـ PBKDF2/Scrypt عند التوافق.
- Password validators للحد الأدنى والتعقيد والقوائم الشائعة.

مثال عملي:

```text
كلمة مرور ضعيفة مثل "password123"
→ يرفضها MinimumLength أو Numeric أو CommonPassword validator
```

## 4. القفل بعد المحاولات الفاشلة

الكود: `backend/authentication/utils/login_tracker.py`

```text
محاولة خاطئة 1: remaining_attempts = 4
محاولة خاطئة 5: locked=True لمدة 15 دقيقة
محاولة ناجحة: reset_attempts() يحذف العدادات
```

الدخول يستعمله في `backend/authentication/views.py`.

## 5. 2FA

الكود: `backend/authentication/two_factor.py`

مثال:

1. إنشاء secret بمفتاح عشوائي.
2. عرضه كـ QR.
3. تخزين secret مشفراً في `User.two_factor_secret`.
4. التحقق من TOTP.
5. عند انتهاء الـ TOTP يمكن استعمال Backup Code مرة واحدة فقط.

## 6. التفويض والعزل

الكود المركزي: `backend/core/permissions.py`

مثال عملي:

```text
مدير الفندق (Hotel A) يحاول فتح حجوزات Hotel B
→ accessible_hotels(user) يعيد فنادق Hotel A فقط
→ can_manage_hotel() يرجع False
→ الطلب يُرفض
```

اختبارات المثال:

- `backend/authentication/tests.py`
- `backend/bookings/tests.py`
- `backend/payments/tests.py`
- `backend/restaurants/tests.py`

## 7. حالة المتطلبات

| الحالة | المعنى العملي |
| --- | --- |
| منفذ ومختبر | يوجد كود + إعداد + اختبارات |
| منفذ تقنياً؛ الاعتماد التشغيلي متبقٍ | الكود موجود لكن مزوداً أو السياسات الخارجية لم تُثبت |
| متطلب تشغيلي متبقٍ | يحتاج إجراء شركة/مشغل وليس ملف كود فقط |
