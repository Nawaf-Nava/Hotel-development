# دليل التطبيق العملي — التنفيذ الآمن

هذا دليل المطور لفهم ما يمثله كل قانون أو إعداد بصرياً داخل التطبيق.

## 1. مثال المصادقة

المستخدم يرسل:

```json
{
  "username": "ahmed",
  "password": "P@ssword123"
}
```

المسار: `POST /auth/login/`

ما يحدث:

1. تتحقق `LoginAPIView` من القفل.
2. تستخرج المستخدم من قاعدة البيانات.
3. تتحقق كلمة المرور باستخدام Django Password Hashers.
4. تحقق البريد و2FA والحالة النشطة.
5. تُنشأ JWT وتُسجل عملية Login في Audit.

الكود: `backend/authentication/views.py`.

## 2. مثال RBAC وعزل الفندق

مدير تابع لفندق اسمه Hotel A يحاول تعديل غرفة فندق B:

```text
الكائن: Room 25
Hotel = Hotel B
request.user.role = manager
request.user.assigned_hotel = Hotel A
```

في `backend/core/permissions.py`:

- `can_manage_hotel(user, hotel)` يرجع False.
- `HotelScopedObjectPermission` يمنع الكتابة.

المثال الاختباري موجود في وحدات `tests.py` الخاصة بالفنادق والموارد.

## 3. مثال تشفير الحقل

في `backend/bookings/models.py` يمكن تعريف:

```python
id_number = EncryptedCharField(max_length=255, blank=True)
```

عند التنفيذ:

- الإدخال في الواجهة: `123456789`
- التخزين في DB يبدأ بـ `v2:` ويحتوي nonce + ciphertext
- القراءة ترجع `123456789` داخل التطبيق

لا يستخدم Django ORM البحث بالـ plaintext؛ الحقول المشفرة تعني أن البحث المباشر غير مضمون.

## 4. مثال قفل الدفع

في `backend/payments/views.py`:

```text
دفع A بقيمة 100
دفع B بقيمة 80 لنفس الحجز
الرصيد المستحق = 150
```

يفترض النظام أن الدفعين يسددان 180 ويمنع التجاوز بعد فحص الرصيد.

داخل الكود:

- `select_for_update()` يقفل السجل.
- transaction تمنع الدفع المتزامن.
- `GatewayEvent` يمنع نفس Webhook مرتين.

## 5. مثال Stripe

الكود: `backend/payments/providers/stripe_gateway.py`

المعطيات عند إنشاء checkout:

- amount
- currency
- payment_reference
- success_url
- cancel_url

لا يرسل النظام رقم البطاقة أو CVV؛ Stripe يفتح الصفحة المستضافة ويعيد حدثاً موقعاً.

## 6. مثال AuditLog

عملية إلغاء حجز:

```text
actor = manager
action_type = booking_cancelled
hotel = Hotel A
target = Booking 42
ip_address = عنوان المتصل
metadata = سبب الإلغاء
```

الكود يحفظه في `backend/core/audit.py` ويعرضه read-only في `backend/core/views.py`.

## 7. مثال Lockout في Redis

الكود: `backend/authentication/utils/login_tracker.py`

```python
MAX_ATTEMPTS = 5
LOCKOUT_DURATION = 15
ATTEMPT_WINDOW = 15
```

الحقيقة العملية:

- Redis يخزن counters ومفتاح القفل.
- عند انقضاء الوقت تنتهي المفاتيح تلقائياً.
- نجاح الدخول يستدعي `reset_attempts()`.

## 8. مثال Container Hardening

في `docker-compose.yml`:

- المستخدم غير الجذر داخل Dockerfile
- `read_only: true`
- `cap_drop: [ALL]`
- `no-new-privileges:true`
- Internal network للـ DB والـ Redis

مثال: حتى لو اخترق التطبيق، لا يستطيع اكتساب capabilities جديدة أو تغيير root filesystem.
