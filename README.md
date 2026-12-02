# مكتبة operator للغة APL

كلمات عربية إضافية للغة APL (operator).

## التثبيت

```
عمار مكتبة تحميل operator
```

أو من داخل مشروعك:

```apl
استورد operator
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `عامل_طرح` | `operator.sub` | دالة |
| `عامل_ضرب` | `operator.mul` | دالة |
| `عامل_قسمة` | `operator.truediv` | دالة |
| `عامل_قسمة_أرضية` | `operator.floordiv` | دالة |
| `عامل_باقي` | `operator.mod` | دالة |
| `عامل_أس` | `operator.pow` | دالة |
| `عامل_سالب` | `operator.neg` | دالة |
| `عامل_مطلق` | `operator.abs` | دالة |
| `مساواة_عامل` | `operator.eq` | دالة |
| `أصغر_عامل` | `operator.lt` | دالة |
| `أكبر_عامل` | `operator.gt` | دالة |
| `أكبر_أو_يساوي_عامل` | `operator.ge` | دالة |
| `عامل_و` | `operator.and_` | دالة |
| `عامل_أو` | `operator.or_` | دالة |
| `جالب_عنصر` | `operator.itemgetter` | دالة |
| `حجم_تقريبي` | `operator.length_hint` | دالة |
| `بانتظار_الكل` | `_apl_operator_all` | دالة |
| `أي_من_الكل` | `_apl_operator_any` | دالة |
| `مقلوب_القيمة` | `_apl_operator_invert` | دالة |
| `قوة_مركبة` | `_apl_operator_pow` | دالة |
| `عامل_جمع` | `operator.add` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `operator_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
