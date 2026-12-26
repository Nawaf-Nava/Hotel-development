# دليل التطبيق العملي — النشر والحاويات والسحابة

هذا الملف يربط متطلبات نشر المشروع الآمن بملفات Docker وNginx وKubernetes الموجودة فعلياً.

## 1. Docker Compose

الملف: `docker-compose.yml`

مثال تفصيلي:

- `db`: PostgreSQL داخلي مع healthcheck.
- `redis`: Redis ذا cache وCelery.
- `backend`: Django/Gunicorn كـ container غير جذر.
- `celery`: مهام غير متزامنة.
- `celery-beat`: جدولة المهام.
- `frontend`: صورة React + Nginx.

الفوائد:

- Restart تلقائي عند تعطل الحاوية.
- الشبكة الداخلية تمنع الوصول المباشر للـ DB من الخارج.
- volumes تحافظ على PostgreSQL والـ Redis والـ media.

## 2. Hardening الحاويات

الطبق في Compose:

```text
read_only=true
cap_drop=ALL
no-new-privileges=true
tmpfs=/tmp
```

مثال عملي: إذا تم تنفيذ أمر داخل الحاوية يحاول الكتابة إلى `/usr` أو نصب حزمة، تكون root filesystem للقراءة فقط.

## 3. TLS وNginx

الملف: `nginx/nginx.conf`

مثال الطلب:

```text
http://host/api/payments/
→ nginx يرجع HTTPS redirect

https://host/api/payments/
→ proxy إلى backend:8000
```

مضافات الحماية:

- TLS 1.2/1.3
- HSTS
- X-Frame-Options
- X-Content-Type-Options
- Referrer policy
- Rate limiting
- حجم body = 10MB

## 4. أسرار البيئة

يجب أن تكون الأسرار في `.env` ولا تُشحن Git:

```text
SECRET_KEY
JWT_SECRET_KEY
FIELD_ENCRYPTION_KEY
RDS_PASSWORD
STRIPE_SECRET_KEY
STRIPE_WEBHOOK_SECRET
```

في `backend/hotel_management/settings.py` تُقرأ هذه القيم عبر `decouple.config()`.

مثال عملي: في production، عدم وجود `SECRET_KEY` أو `FIELD_ENCRYPTION_KEY` يوقف تشغيل Django بدلاً من استخدام مفتاح افتراضي غير آمن.

## 5. Kubernetes

الملفات في `k8s/`:

- `backend-deployment.yaml`
- `frontend-deployment.yaml`
- `services.yaml`
- `network-policies.yaml`
- `configmap.yaml`
- `secret.example.yaml`

قبل النشر:

1. لا تستخدم secret.example القيمة الحقيقية.
2. غيّر الصورة والإصدار.
3. ربط Secret Manager أو Kubernetes Secret.
4. تشغيل network policy.
5. توصيل health probes بالمناطق الصحيحة.

## 6. Monitoring وELK

ملفات المراقبة:

- `docker-compose.monitoring.yml`
- `monitoring/filebeat.yml`
- `monitoring/logstash/`
- `monitoring/kibana/`

مثال تدفق:

```text
Django logger security
→ stdout JSON
→ Filebeat
→ Logstash
→ Elasticsearch
→ Kibana
```

## 7. النسخ الاحتياطي

في Docker يوجد volume باسم `postgres_data`، لكنه لا يمثل backup مشفراً آلياً.

مثال متبقي تشغيلياً:

```bash
pg_dump --format=custom hotel_management > backup.dump
openssl أو KMS encrypt
رفع النسخة إلى private object storage
اختبار restore في بيئة معزولة
```

يجب إثبات RPO وRTO في بيئة حقيقية؛ غير موجودان تلقائياً في docker-compose فقط.

## 8. ما الذي تم وما الذي يحتاج اعتماد تشغيل

تم:

- Compose وhealthchecks
- TLS/Nginx
- container hardening
- Kubernetes templates

متبقٍ:

- DNS وتجديد الشهادة في السحابة
- Secret Manager
- نسخ احتياطية آلية مشفرة
- restore drill
- load test
- WAF/DDoS
- تسجيل العمليات في SIEM مستقل

## شرح الكود: الوظيفة أو الدالة المسؤولة وكيف تعمل

- **PostgreSQL:** خدمة `db` في Compose تشغل قاعدة البيانات، وتحفظ البيانات في volume، وتستخدم `pg_isready` لفحص الجاهزية.
- **Redis وCelery:** Redis يوفر broker/cache؛ خدمة `celery` تنفذ المهام غير المتزامنة، و`celery-beat` ترسل المهام المجدولة.
- **Django:** خدمة `backend` تنفذ migrations وcollectstatic ثم تشغل Gunicorn.
- **Hardening:** `read_only` و`cap_drop` و`no-new-privileges` و`tmpfs` تقلل صلاحيات الحاوية وتحدد أماكن الكتابة المؤقتة.
- **Nginx:** كتل `server` و`location` في `nginx/nginx.conf` تستقبل HTTPS، تضيف رؤوس الحماية، تطبق rate limit، ثم تمرر الطلب إلى backend أو frontend.
- **الأسرار:** `decouple.config()` في `hotel_management/settings.py` تقرأ الإعدادات من متغيرات البيئة.
- **Health:** `health_check()` يقدم endpoint لفحص استجابة التطبيق.
- **Backup:** لا تظهر في Compose دالة نسخ احتياطي تلقائية. الـ volume ليس نسخة احتياطية مستقلة؛ يلزم job منفصل للنسخ والتشفير والتخزين واختبار الاستعادة.

