# دليل التطبيق العملي — التسليم النهائي والإثبات

هذا الملف يوضح كيف يقدم المشروع مقطعاً عملياً يثبت أن متطلبات الوثائق مطبقة فعلياً، بدلاً من الاعتماد على المحتوى المكتوب فقط.

## 1. خطة العرض العملي

يوصى بعرض المثال التالي لكل جزء حساس:

| المهمة | ما تُعرضه | الملف/الموقع |
| --- | --- | --- |
| تسجيل مستخدم ودخول | 2FA وJWT وAuditLog | authentication views/models/tests |
| عزل الفنادق | محاولة manager فندق آخر | core permissions وحالة 403 |
| الدفع | Hosted Checkout وWebhook signature | payments |
| التدقيق | قراءة AuditLog كـ admin فقط | core views/models |
| الأقفال | إصدار credential مؤقت وإلغاؤه | room_access services/tests |
| CI | Bandit/pip-audit/npm audit run | GitHub Actions |
| Docker | containers healthy وحماية الحاوية | docker-compose.yml |

## 2. دليل المصادقة

أظهر عملياً:

1. تسجيل Guest.
2. التحقق من البريد.
3. الدخول بكلمة مرور خاطئة 5 مرات.
4. قفل الحساب لمدة 15 دقيقة.
5. دخول Staff ثم إعداد TOTP.
6. التأكيد برمز 2FA.

الملفات التي يفتحها المراجع:

- `backend/authentication/models.py`
- `backend/authentication/views.py`
- `backend/authentication/utils/login_tracker.py`
- `backend/authentication/two_factor.py`

## 3. دليل التفويض

أظهر حسابين أو فندقين:

- Manager خاص بـ Hotel A.
- محاولة الوصول إلى Hotel B.
- النتيجة يجب أن تكون denied أو أن البيانات لا تظهر أصلاً.

الأدلة:

- `backend/core/permissions.py`
- اختبارات cross-hotel في ملفات tests.

## 4. دليل التشفير والسرية

أظهر الحقل المشفر في قاعدة البيانات دون الكشف لقيمة الرقم أمام الجمهور:

- الحقل يجب أن يخزن `v2:` أو قيمة Fernet القديمة.
- التطبيق يفكها للمستخدم المصرح فقط.

الأدلة:

- `backend/core/encryption.py`
- `backend/core/fields.py`

## 5. دليل المدفوعات

لا تدخل رقم بطاقة حقيقي.

أظهر:

1. إنشاء Payment.
2. فتح Hosted Checkout.
3. Webhook موقع صالح يغير الحالة.
4. webhook بتوقيع خاطئ يُرفض.
5. الدفع لا يقبل الحساب اليدوي بعد إنشاء checkout.

الأدلة:

- `backend/payments/providers/stripe_gateway.py`
- `backend/payments/test_stripe_gateway.py`
- `backend/payments/tests.py`

## 6. دليل المراقبة والتدقيق

أظهر:

- عملية حساسة تنشئ AuditLog.
- LoginAuditLog يسجل الدخول الفاشل.
- SecurityAlert يظهر على المستخدم الصحيح.
- Audit endpoint لا يقبله guest/staff.

الملفات: `backend/core/audit.py`, `backend/core/views.py`.

## 7. الأدلة المطلوبة للتسليم

### الأدلة الموجودة في الكود

- unit/integration tests
- GitHub workflows
- Docker Compose healthchecks
- security model docs
- README والتقرير النهائي

### الأدلة التي تحتاج تشغيلاً وتوثيقاً

- Sonar/SonarCloud
- OWASP Dependency-Check PDF/SARIF
- ZAP DAST report
- Trivy report
- Burp manual test screenshots/video
- backup restore drill
- SIEM/log shipping screenshots
- load test p95
- TLS certificate check

## 8. جدول الحالة للعرض النهائي

| البند | الحالة | الدليل العملي |
| --- | --- | --- |
| RBAC | منفذ ومختبر | اختبارات cross-hotel |
| قفل الحساب و2FA | منفذ ومختبر | authentication tests |
| التشفير | منفذ تقنياً | core tests وإنشاء migration |
| الدفع | منفذ مع sandbox/adapter | payments tests والـ Gateway contract |
| التدقيق | منفذ | AuditLog Read-only tests |
| CI | منفذ جاهز | GitHub workflow runs |
| SIEM | متبقٍ | لا يوجد evidence production |
| Backup/Restore | متبقٍ تشغيلياً | لا يوجد restore drill موثق |
| SBOM/signing | غير مكتمل | لا workflow توقيع صور أو SBOM شامل |

## 9. الخلاصة المناسبة للتسليم

لا تقل فقط: «النظام آمن».
بل قل:

> النظام يطبق ضوابط كود قابلة للاختبار للـ RBAC والتشفير وJWT و2FA وAudit والـ Webhook والسعة والمخزون، ويربطها بخط CI وDocker hardening. العناصر السحابية الخارجية مثل SIEM والنسخ الاحتياطي المشفر وASV/SBOM تحتاج تشغيلاً وإثباتاً في بيئة الإنتاج قبل اعتبارها مكتملة بالكامل.

## شرح الكود: الوظيفة أو الدالة المسؤولة وكيف تعمل

- **الدخول:** `LoginAPIView.post()` يفحص البيانات والقفل وكلمة المرور وحالة الحساب، ثم يطلب 2FA أو يصدر JWT ويسجل الحدث.
- **القفل:** `LoginAttemptTracker.record_failed_attempt()` يزيد العداد ويحدد وقت القفل، و`is_locked()` يفحص الحالة.
- **عزل الفندق:** `accessible_hotels()` و`HotelScopedObjectPermission.has_object_permission()` يحددان نطاق البيانات المسموح به.
- **التشفير:** `EncryptedCharField.get_prep_value()` و`from_db_value()` يشفّران القيمة قبل التخزين ويفكانها عند القراءة.
- **الدفع:** `PaymentViewSet.checkout()` يستدعي `StripeGateway.create_checkout_session()` لإنشاء جلسة الدفع، ثم `verify_webhook()` يتحقق من الإشعار قبل تحديث الحالة.
- **التدقيق:** `log_event()` و`log_security_event()` تسجلان العملية الحساسة.
- **الأقفال:** `issue_access_for_booking_on_checkin()` يصدر صلاحية الوصول عند تسجيل الوصول، و`revoke_booking_access()` يلغي صلاحيات الحجز.
- **CI وDocker:** ملفات Workflow تنفذ الفحوص الآلية، و`docker-compose.yml` يشغل الخدمات والحاويات.

افتح الدالة المذكورة أمام المراجع، واشرح مدخلاتها وخطواتها ومخرجاتها، ثم افتح الاختبار المقابل. لا تنسب نجاحاً لأي فحص دون Run أو سجل إثبات حقيقي.
