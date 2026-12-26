# دليل التطبيق العملي — التصميم ونموذج التهديدات

يوضح هذا الملف كيف أظهر تصميم التطبيق وSTRIDE كحدود وبرمجيات حقيقية داخل المشروع.

## 1. حدود الثقة

الحدود الموثقة في `THREAT_MODEL_STRIDE.md` مطبقة تقريباً كالتالي:

| الحد | الكود/البنية |
| --- | --- |
| المتصفح إلى Nginx | `nginx/nginx.conf` |
| React إلى Django | `frontend/` و`backend/hotel_management/urls.py` |
| Django إلى PostgreSQL/Redis | `docker-compose.yml` وsettings |
| Django إلى Stripe/SMTP | `backend/payments/providers/stripe_gateway.py` وsettings |
| Django إلى مزود الأقفال | `backend/room_access/providers.py` |

## 2. Spoofing — انتحال الهوية

**الضابط:** JWT قصير العمر، refresh rotation، 2FA، قفل الحساب.

**مثال عملي:**

- يدخل المخترق كلمة مرور المستخدم بشكل خاطئ خمس مرات.
- يضبط `LoginAttemptTracker` قفل 15 دقيقة.
- إذا نجح الدخول، يتوفر Access Token لمدة 15 دقيقة وتحقق صلاحية refresh token.

المكان: `backend/authentication/views.py` و`backend/authentication/utils/login_tracker.py`.

## 3. Tampering — التلاعب

**الضابط:** معاملات ذرية، Webhook signature، serializers والتحقق.

مثال على tampering للدفع:

- يرسل الزبون مبلغاً أكبر مما هو مستحق.
- يرفض `backend/payments/views.py` العملية قبل حفظها.
- يرسلها مزيفاً كـ webhook، يرفضها `verify_webhook()` إذا كانت التوقيع لا تطابق الـ raw body.

مثال على التلاعب بالحجوزات:

- مستخدم يغير `hotel_id` في الطلب.
- serializer والـ permission يحاولان التحقق من الفندق والمستخدم.

## 4. Repudiation — الإنكار

**الضابط:** AuditLog وLoginAuditLog وSecurityAlert.

مثال عملي:

1. مدير يعيد حوالة مالية.
2. تستدعي العملية `log_event(...)` في `backend/core/audit.py`.
3. يُحفظ الـ actor والـ target والـ hotel والوقت وIP.
4. يمكن للـ Admin قراءة السجل فقط عبر `/api/audit-logs/`.

الكود: `backend/core/models.py` و`backend/core/views.py`.

## 5. Information Disclosure — كشف المعلومات

**الضابط:** تشفير الحقول، عزل الفنادق، JWT، headers، عدم رد السر في الخطأ.

مثال عملي:

- رقم الهوية يخزن مشفراً.
- الاستجابة لا تحوي Stripe secret.
- خطأ مزود Stripe يعاد كـ `Stripe request failed with HTTP ...` دون محتوى مزود حساس.

المكان: `backend/core/encryption.py` و`backend/payments/providers/stripe_gateway.py`.

## 6. Denial of Service — تعطيل الخدمة

**الضابط:**

- DRF throttling في settings
- Redis login tracking
- Nginx `limit_req`
- request size limit
- healthchecks وrestart policies

مثال عملي:

```text
المهاجم يرسل أكثر من 60 طلباً/دقيقة
→ Nginx يطبق api_limit
→ الطلبات الزائدة تتأخر أو تُرفض
```

## 7. Elevation of Privilege — تصعيد الصلاحيات

**الضابط:** role matrix وobject permissions وعدم اعتماد الواجهة وحدها.

مثال عملي:

- ضيف يرسل role='admin' عند تحديث حسابه.
- serializers تحمي حقول الدور؛ لا يُسمح بتغيير role أو assigned_hotel إلا بإذن الإدارة.

المكان: `backend/authentication/serializers.py` و`backend/core/permissions.py`.

## 8. نموذج الشبكة داخل Docker

في `docker-compose.yml`:

- `internal`: PostgreSQL وRedis وBackend.
- `edge`: Frontend وNginx والـ Backend.
- PostgreSQL وRedis ليسا exposed للشبكة الخارجية.

مثال عملي: إذا كان المتصفح يحاول الاتصال بقاعدة البيانات مباشرة على المنفذ، لا توجد مسار نشر عام لقاعدة البيانات؛ لذلك لا يصل إليها.

## شرح الكود: الوظيفة أو الدالة المسؤولة وكيف تعمل

- **Spoofing:** `LoginAPIView.post()` يتحقق من بيانات الدخول والقفل، ويطلب 2FA عند تفعيله قبل إصدار جلسة الدخول.
- **Tampering:** `StripeGateway.verify_webhook()` يتحقق من توقيع الإشعار على جسم الطلب الخام، بينما serializers تتحقق من مدخلات API.
- **Repudiation:** `log_event()` و`log_security_event()` في `core/audit.py` تحفظ معلومات الحدث والفاعل والهدف وبيانات الطلب.
- **Information Disclosure:** `encrypt_value()` و`decrypt_value()` تحمي الحقول الحساسة، و`HotelScopedObjectPermission` تمنع الوصول خارج نطاق الفندق.
- **Denial of Service:** إعداد `limit_req` في Nginx وDRF throttling و`LoginAttemptTracker` تحد من معدلات الطلبات ومحاولات الدخول.
- **Elevation of Privilege:** `can_manage_hotel()` و`has_object_permission()` تتحققان من الدور ونطاق الفندق على الخادم.
- **حدود الشبكة:** شبكتا `internal` و`edge` في Compose تفصلان خدمات قاعدة البيانات وRedis عن مسار الواجهة الخارجي.

**التتبع:** نقطة دخول الطلب ← الدالة/الإعداد الذي يطبق الضابط ← الاختبار الذي يتحقق من النتيجة.
