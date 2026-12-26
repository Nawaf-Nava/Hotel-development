# دليل التطبيق العملي — المراقبة والحوادث والصيانة

يربط هذا الملف خطة الاستجابة والمراقبة بالتنبيهات والسجلات والأحداث الموجودة في المشروع فعلياً.

## 1. أين السجلات

### AuditLog

الملف: `backend/core/models.py`

يحوي عمليات الفاعل والهدف والفندق والوقت والنشاط. الواجهة read-only في:

- `backend/core/views.py`
- endpoint: `/api/audit-logs/`

مثال:

```text
مدير يعيد مبلغاً بقيمة 50 جنيه
→ action: payment_refund
→ hotel: الفندق الحالي
→ actor: اسم المدير
→ target_id: رقم الدفع
```

### LoginAuditLog

الملف: `backend/authentication/models.py`

مثال: نجاح الدخول أو فشله يُسجل مع username وIP وuser agent وسبب الفشل.

### SecurityAlert

الملف: `backend/core/alerts.py`

عند رفع Alert:

1. يُنشأ SecurityAlert.
2. تُضاف Notification للفندق أو الدور المناسب.
3. يُكتب AuditLog في `log_security_event()`.

## 2. مثال حريق مصادقة

سيناريو Credential stuffing:

1. LoginAPIView يسجل Failed attempts.
2. LoginAttemptTracker يقفل المستخدم بعد 5 محاولات.
3. يُرفع SecurityAlert.
4. يظهر التنبيه للمدير/الأدمن حسب hotel scope.

خطوة الرد حسب `INCIDENT_RESPONSE.md`:

- عزل الحساب.
- إبطال JWT refresh حيث يلزم.
- مراجعة LoginAuditLog وIP.
- فرض إعادة كلمة المرور.

## 3. مثال هجوم Webhook

إذا وصل Webhook بتوقيع خاطئ:

- `StripeGateway.verify_webhook()` يرفض التوقيع.
- لا ينشئ GatewayEvent ناجحاً ولا يغير Payment.

خطوة التحقيق:

- افتح GatewayEvent للسجلات المقبولة.
- راجع AuditLog وPayment status.
- تحقق من secret وrotation.

## 4. مثال تسريب أو وصول غير مصرح

أداة البدء:

- `/api/audit-logs/`
- LoginAuditLog
- SecurityAlert
- GatewayEvent
- application logs

الرد العملي:

1. حفظ السجلات قبل حذف أو تغيير الحسابات.
2. إلغاء المستخدم أو قفل الحساب.
3. تدوير JWT وFIELD_ENCRYPTION_KEY أو Stripe secrets حسب نطاق التسريب.
4. مراجعة cross-hotel permissions والـ queryset.
5. إعادة تشغيل الاختبارات ذات الصلة.

## 5. الصيانة والترقيعات

الملف المرجعي: `PATCH_MANAGEMENT_PLAN.md`

أمثلة:

- ثغرة حرجة → خلال 7 أيام.
- ثغرة عالية → خلال 30 يوماً.
- ثغرة متوسطة → خلال 90 يوماً.

التنفيذ العملي:

- يكتشف pip-audit أو npm audit الثغرة.
- يضاف issue وسالة ومالك.
- تحدث النسخة ويعاد بناء Docker.
- تعاد اختبارات الاختبار والأمن.

## 6. Health والمراقبة

Endpoint: `/health/`

الكود: `backend/hotel_management/urls.py`

المخطط العملي:

```text
Docker/Kubernetes يستدعي health
→ Django يرجع status=ok
→ إذا لم يكن Healthy يعاد تشغيل container
```

أمثلت التنبيه التي يفترض ربطها ببيئة خارجيه:

- DB disk >80%
- backup job فشل
- رقم failed logins مرتفع
- Stripe webhook failures
- lock provider failures
- API 5xx عالي

## 7. الاحتفاظ بالسجلات

المتطلب الوثقي:

- 12 شهراً على الأقل للسجلات الأمنية.
- آخر 3 أشهر متاحة مباشرة.

التنفيذ الحالي:

- السجلات محفوظة في DB ومخرجات logger.
- الشحن إلى SIEM واحتفاظ طويل لا يزال متطلباً تشغيلياً متبقياً.

## شرح الكود: الوظيفة أو الدالة المسؤولة وكيف تعمل

- **سجل التدقيق:** `log_event()` و`log_security_event()` في `core/audit.py` تجمعان بيانات الحدث والفاعل والهدف والطلب وتحفظان السجل.
- **تتبع الدخول:** `LoginAttemptTracker` يعد المحاولات ويطبق القفل، بينما `AuditLogger` يسجل نتائج الدخول.
- **التنبيه الأمني:** `raise_security_alert()` في `core/alerts.py` ينشئ SecurityAlert ويربطه بالإشعارات ويسجل الحدث الأمني.
- **الإقرار بالتنبيه:** `acknowledge_alert()` تسجل تعامل المستخدم المخول مع التنبيه.
- **Webhook:** `StripeGateway.verify_webhook()` يتحقق من التوقيع قبل أن يعالج `GatewayWebhookView.post()` الحدث.
- **فحص الصحة:** `health_check()` يقدم نقطة HTTP، لكنه لا يثبت وحده سلامة كل الخدمات التابعة.
- **تجميع السجلات:** Filebeat يقرأ السجلات ويرسلها إلى Logstash لمعالجتها ثم Elasticsearch لتخزينها وKibana لعرضها. يلزم تشغيل هذه المكونات وربطها فعلياً.

**التسلسل:** اكتشاف الحدث ← تسجيله/رفع تنبيه ← مراجعة الأدلة ← احتواء السبب ← تدوير الأسرار عند الحاجة ← إعادة الاختبارات ← توثيق الإغلاق.
