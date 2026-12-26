# دليل التطبيق العملي — الاختبار والتحقق والأدلة

يوضح هذا الملف كيف تتحول متطلبات الأمن إلى اختبارات وأدلة تشغيلية، وكيف تفهم حالة كل اختبار.

## 1. اختبارات المصادقة

الملف: `backend/authentication/tests.py`

مثال سيناريو:

```text
عند إدخال كلمة مرور خاطئة خمس مرات
يجب أن يكون is_locked() = True
ويجب أن يقفل الحساب لمدة 15 دقيقة
```

أمثلة التحقق الأخرى:

- كلمة مرور ضعيفة ترفض.
- JWT access وrefresh يعملان.
- refresh rotation يُعدم التوكن القديم.
- 2FA لا يعمل قبل التأكيد.

## 2. اختبارات عزل الفنادق

ملفات الاختبارات:

- `backend/payments/tests.py`
- `backend/bookings/tests.py`
- `backend/restaurants/tests.py`
- `backend/guest_services/tests.py`
- `backend/room_access/tests.py`

مثال:

```text
مدير Hotel A يطلب `/api/hotels/HOTEL_B/rooms/`
يجب أن تكون النتيجة 403 أو أنها لا تتضمن Hotel B
```

السبب أن الـ queryset أو permission يجب أن يعتمد على `accessible_hotels()` و`can_manage_hotel()`.

## 3. اختبارات الدفع

الملف: `backend/payments/test_stripe_gateway.py`

أمثلة:

- `STRIPE_SECRET_KEY` فارغاً: يرفض إنشاء Checkout.
- API Base غير HTTPS أو غير `api.stripe.com`: يرفض التهيئة.
- توقيع مزيف: يرفض الـ webhook.
- payload متغير: التوقيع يصبح غير صالح.
- timestamp أقدم من 300 ثانية: يرفض كـ stale event.

الملف: `backend/payments/tests.py`

يختبر أيضاً:

- منع webhook مكرر.
- مطابقة payment reference.
- منع overpayment.
- منع manual settlement للـ Hosted Checkout.

## 4. اختبارات التشفير

الملف: `backend/core/tests.py`

مثال عملي:

```text
نحفظ id_number = "ABC123"
نقرأه مباشرة من الدالة المشفرة خلال Django
نقرأه من DB كقيمة مشفرة أو تبدأ بـ v2:
نقرأه مرة أخرى عبر ORM فيرجع "ABC123" للمستخدم المصرح
```

## 5. اختبارات التدقيق والأقفال

الملفات:

- `backend/core/test_alerts_monitoring.py`
- `backend/room_access/tests.py`

مثال:

1. رفع SecurityAlert لفندق معين.
2. وجود Notification للـ manager والفندق.
3. hotel آخر لا يرى التنبيه.
4. مدير الفندق الأيمن يستطيع acknowledgment.

## 6. اختبارات الـ CI

ملف الـ workflow الأساسي: `.github/workflows/backend-ci.yml`

تمر خطته بالترتيب تقريبياً:

1. تثبيت Python dependencies.
2. Flake8.
3. Bandit.
4. Django check/migrations.
5. pytest.
6. pip-audit.

مثال نتيجة صحيحة: pytest أخضر وBandit لا يسبب medium/high وpip-audit strict ناجح.

## 7. فحوص Frontend وDocker

- Frontend: `.github/workflows/frontend-ci.yml` → npm audit وbuild وESLint.
- Docker: `.github/workflows/docker-ci.yml` → بناء الصور وTrivy وCompose.
- Security: `.github/workflows/security-scan.yml` → Dependency-Check وZAP/Sonar عند توفر الأسرار.

## 8. الأدلة التي يجب حفظها

| الدليل | مثال المقصود |
| --- | --- |
| اختبار محلي | output pytest أخضر |
| CI | screenshots أو export للـ workflow run |
| SAST | تقرير Bandit وDependency-Check |
| DAST | تقرير ZAP فعلي |
| Docker | نتيجة Trivy وDocker scan |
| الاختبار اليدوي | Burp reports أو steps من إعادة الإنتاج |

وجود workflow فقط لا يثبت نجاح الفحص؛ يجب حفظ run حقيقي وتاريخه.

## شرح الكود: الوظيفة أو الدالة المسؤولة وكيف تعمل

- **اختبار المصادقة:** يختبر `LoginAPIView.post()` و`LoginAttemptTracker` عبر إرسال محاولات صحيحة وخاطئة وفحص الاستجابة والعداد والقفل.
- **اختبار عزل الفنادق:** يختبر `accessible_hotels()` و`HotelScopedObjectPermission` باستخدام مستخدمين من فندقين مختلفين والتأكد من منع الوصول المتبادل.
- **اختبار الدفع:** يختبر `PaymentViewSet` و`StripeGateway.verify_webhook()` التوقيع والمبلغ والمرجع ومنع الحدث المكرر.
- **اختبار التشفير:** يختبر `EncryptedCharField` و`encrypt_value()` و`decrypt_value()` الفرق بين القيمة في ORM والقيمة المخزنة.
- **اختبار التنبيهات:** يختبر `raise_security_alert()` و`log_security_event()` إنشاء التنبيه وسجل الحدث ونطاق ظهوره.
- **CI:** `.github/workflows/backend-ci.yml` يشغل lint وBandit وفحوص Django وmigrations وpytest وpip-audit.

ملف الاختبار يثبت السلوك المقصود، لكن لا تكتب أن الاختبار ناجح إلا عند وجود Run فعلي ناجح أو سجل محلي محفوظ بالتاريخ.
