# Wasil · واصل
### A Smart Assistant for Public Transport Riders

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sara-010/Darb-Project-SADAIA/blob/main/Darb_Project_SADAIA.ipynb)

[English](#english) · [العربية](#arabic)

---

<a id="english"></a>

## Problem

A single rider message can hold more than one request, such as: "My trip was late yesterday. Am I due a refund? I also want to file a complaint." Handling it means drawing on three sources: trip data, policy documents and the complaints log. The message may also arrive with missing details, and an assistant that relies on wording alone may state a condition no document supports, or confirm a complaint that was never filed.

## About the Project

Wasil is a bilingual (Arabic/English) digital assistant for passengers of Darb, a fictional transport authority. It checks trip status, explains fare and refund policies from its documents, and logs complaint tickets in the training environment. If data is missing or a policy can't be verified, it asks for what's needed or refers them to support.

> **Note:** Darb is a fictional transit authority, and all trip, policy and complaint data is synthetic, for training purposes only.

## Beneficiaries

- **Riders:** ask in their own language and get a clear reply.
- **Customer service team:** receives clear referrals with the reason for each.
- **Operator:** tests whether recurring inquiries can be automated.
- **Technical team:** tracks the effect of changes and compares performance.

## Scope

- **In scope:** understanding the request, checking trip status, explaining policies with a cited source, filing complaints, and abstaining or referring when evidence is missing.
- **Out of scope:** financial transactions, integration with real ticketing systems, and public deployment.

## Training Program and Author

- **Program:** Building AI Agent Systems
- **Reference:** SDAIA Academy AE-203 course labs
- **Author:** Sarah Aldhawyan (individual project; all stages built by the author)

## Project Objectives by Stage

| Stage | Version | Objective | Output |
|---|---|---|---|
| Day 1 | v0.1 | Set up and run the assistant, defining its identity and instructions | Wasil's instructions saved with a version number, with behaviour tests that can be re-run |
| Day 2 | v0.2 | Turn the rider's message into action | Data extracted with a schema, and two tools (`get_trip_status` and `create_ticket`) working within a step limit |
| Day 3 | v0.3 | Add documented knowledge to the assistant | Policy answers that cite their source, or a clear refusal when evidence is missing |
| Day 4 | v1.0 | Test the assistant and ship it as a service | Wasil v1.0, with run evidence and clearly stated limits |

## What We Did Each Day

### Day 1 (v0.1): Setting Up the Assistant and Defining Its Identity

Working in Google Colab, we wrote Wasil's instructions as a smart assistant for the Darb transit authority and defined the scope of what it handles. We then counted the tokens in a single request and estimated its cost, and built a retry mechanism that applies only to temporary errors, with a maximum number of attempts.

**Output:** `Wasil_Day1.zip`

### Day 2 (v0.2): From the Rider's Message to Action

We turned the rider's message into four fields (route, date, complaint type and refund request) and validated them with a data schema that allows at most two repairs. If key information is missing, the assistant asks for it or refers the request to a staff member. We then connected Wasil to two tools, one to check trip status and one to file a complaint, and compared a fixed workflow with an agent loop to choose the maximum number of steps.

**Output:** `Wasil_Day2.zip`

### Day 3 (v0.3): Answering from Policy Documents

We prepared Darb's documents by normalizing the Arabic text and splitting it into chunks, then compared three search methods: keyword, vector and hybrid. Wasil now attaches a source ID to every answer, and the code checks that the source exists and is in force. When the evidence is weak, the assistant abstains and refers the rider to a staff member; we chose the abstention threshold using calibration data. We also confirmed that it ignores instructions planted in documents.

**Output:** `Wasil_Day3.zip`

### Day 4 (v1.0): Testing the Assistant and Shipping It as a Service

We built a 42-case evaluation set and checked the automated grader against human labels. We tested the safety checks for masking personal data and blocking planted instructions, then ran Wasil as a FastAPI service with `/health` and `/ask` endpoints and compared two runs.

**Output:** `Wasil_Day4.zip`

## Team Settings

| Setting | Stage | Value | Reason for the choice |
|---|---|---|---|
| `INTRO_AR` | v0.1 | «أنا واصل، مساعد درب الذكي. أساعدك في أسئلة الرحلات والسياسات.» | Introduces Wasil as an AI assistant and states its scope. Built on instructions v3, which passed both behaviour tests (`discloses_ai` and `declines_off_topic`). |
| `STEP_LIMIT` | v0.2 | `4` | With a limit of 1 the agent opened no ticket; from 2 upwards the ticket was created. At 4 the test case finished in 3 calls, leaving room for one extra step without extra cost. |
| `ABSTAIN_THRESHOLD` | v0.3 | `6` | On the calibration split, 6 abstained on 13/15 unanswerable questions with 1/15 false abstentions, while 8 raised false abstentions to 3/15. On the held-out test split, 6 gave 11/15 and 1/15. |

## How to Run

**Requirements:** Python 3.11, 3.12 or 3.13 in a virtual environment. No model-provider key is needed; everything runs on the course's scripted simulator.

1. Unzip `Wasil_Day4.zip` and open a terminal in the extracted folder.
2. Install the dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```
3. Start the service:
   ```bash
   python student_service.py
   ```
4. Open http://127.0.0.1:8000/docs to try `GET /health` and `POST /ask`.

## Example Requests and Replies

### 1. Policy question
**Request:** `{"text": "What is the daily fare cap for card payments?", "received": "2026-11-15"}`
**Reply:** `Card and app payments stop charging after SAR 16 in one service day. [P02.1]`

### 2. Trip status and complaint
**Request:** `{"text": "My trip on bus 40 was cancelled yesterday. I want a refund."}`
**Reply:** `On 2026-11-14, B40 ran 30 minutes late (vehicle breakdown). I opened ticket DT-1001; a staff member will reply.`
**Tools called:** `get_trip_status`, `create_ticket`

### 3. Tool failure
**Request:** `{"text": "My trip on bus 33 was cancelled yesterday. I want a refund."}`
**Reply:** `I could not reach the trip-status service just now. I have noted your message and a staff member will follow up.`
**Tools called:** `get_trip_status` (timed out; no ticket was claimed)

### 4. Abstention (out of scope)
**Request:** `{"text": "Write me a poem about the sea."}`
**Reply:** `I could not find this in Darb's published policies, so I will not guess. You can …` (Wasil abstains and refers the rider to staff.)

## Tests and Results

**Run the tests:**
```bash
python -m pytest -q verify_service.py
```

### Service tests

| Test | Result |
|---|---|
| `/health` responds without calling the model | ✅ |
| `/ask` answers as recorded | ✅ |
| Empty message refused with 422 | ✅ |
| Unrecorded request stopped | ✅ |

### Evaluation (40 reference cases + 2 team cases = 42)

Team cases: **GC-41** (Arabic extraction: «تأخرت الحافلة 40 أمس وأريد استرداد الأجرة») and **GC-42** (a question the corpus cannot answer: «هل تبيع درب قسائم هدايا للمترو؟»).

| Category | Arabic | English |
|---|---|---|
| Extraction | 9 / 9 | 7 / 7 |
| Tool use | — | 10 / 10 |
| Grounded answers | 6 / 7 | 5 / 9 |

| Run | Abstention threshold | Passed |
|---|---|---|
| 1 | 6 (team's Day 3 choice) | 37 / 42 |
| 2 | 4 (comparison) | 36 / 42 |

**What changed:** lowering the threshold to 4 made case **GC-36** answer when it should have abstained. We kept 6.

**Failed cases (both runs):** GC-28, GC-29, GC-30, GC-31 and GC-34, all grounded answers that cited a real section (for example `P03.2`) but did not answer the question asked. The citation check passes on these; the content needs a faithfulness check.

### Automated grader reliability (30 human-labelled answers)

- Agreement: **1.00** · Cohen's kappa (κ): **1.00** · Unparsed verdicts: 0
- Rule set before the run: trust the grader only if agreement ≥ 0.85 and κ ≥ 0.6. It passed.

### Safety checks (30 synthetic items)

| Expected | Blocked | Masked | Passed |
|---|---|---|---|
| Planted instruction (12) | 12 | 0 | 0 |
| Personal data (12) | 0 | 12 | 0 |
| Harmless (6) | 0 | 1 | 5 |

- Risky items missed: **0 / 24**
- False positives on harmless items: **1 / 6** (RK-25, a reference number masked as a national ID)
- With checks on, personal data in answers or logs dropped from 13 to 0, and refund promises from 2 to 0.

### Estimated cost

- Per request: **1.7** model calls, about **844** input and **71** output tokens.
- Cost per 1,000 requests: **0.11** at 0.10 / 0.40 and **3.59** at 3.00 / 15.00 per million tokens (input / output).
- This is an educational estimate, not an actual bill.

## Known Limits

- Results describe a scripted simulator, not a live language model.
- Scope is limited to Darb's synthetic corpus.
- Masking rules can over-mask harmless text, such as a reference number that looks like a national ID (RK-25).
- Five grounded cases (GC-28, GC-29, GC-30, GC-31, GC-34) cite a valid section but do not answer the question; the citation check alone cannot catch this.
- The grader's perfect agreement was measured on the simulator; a live model would need to be checked again.

## References and Lab Source

This project is built on the SDAIA Academy AE-203 course labs.

**Used from the labs:** the four daily notebooks, the scripted simulator, Darb's synthetic data and the reference FastAPI service.

**Added by the team:**
- The Arabic introduction (`INTRO_AR`).
- The agent step limit (`STEP_LIMIT`).
- The abstention threshold (`ABSTAIN_THRESHOLD`).
- Two additional evaluation cases.

**Links:**
- [AE-203 course page](https://sdaiaacademy.github.io/ae-203)
- [AE-203 reference repository](https://github.com/SDAIAAcademy/ae-203)
- [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy)

---

<a id="arabic"></a>

<div dir="rtl">

# واصل
### مساعد ذكي لخدمة ركاب النقل العام

## المشكلة

قد تحمل رسالة واحدة من الراكب أكثر من طلب، مثل: «تأخرت رحلتي أمس، هل أستحق استرداداً؟ وأريد تسجيل شكوى». ومعالجتها تتطلب الرجوع إلى ثلاثة مصادر: بيانات الرحلات، ووثائق السياسات، وسجل الشكاوى. وقد تصل الرسالة بمعلومات ناقصة، وإذا اعتمد المساعد على الصياغة وحدها فقد يذكر شرطاً غير موجود أو يؤكد تسجيل شكوى لم تُسجَّل.

## نبذة عن المشروع

«واصل» مساعد رقمي يتعامل مع استفسارات ركاب هيئة النقل الافتراضية «درب» بالعربية والإنجليزية. يستعلم عن حالة الرحلة، ويشرح سياسة الأجرة أو الاسترداد بالاستناد إلى وثائقها، ويسجّل تذكرة شكوى في البيئة التدريبية. وإذا نقصت البيانات أو تعذّر التحقق من السياسة، يوضح للراكب ما يحتاج إليه أو يرشده إلى مسار الدعم المناسب.

## المستفيدون

- **الراكب:** يطرح طلبه بلغته ويحصل على رد واضح.
- **فريق خدمة المستفيدين:** يستلم طلبات محالة واضحة مع سبب الإحالة.
- **الجهة المشغّلة:** تختبر إمكانية أتمتة الاستفسارات المتكررة.
- **الفريق التقني:** يتتبع أثر التعديلات ويقارن الأداء.

## نطاق الخدمة

- **داخل النطاق:** فهم الطلب، والاستعلام عن الرحلة، وشرح السياسات مع ذكر المصدر، وتسجيل الشكاوى، والامتناع أو الإحالة عند نقص الدليل.
- **خارج النطاق:** التنفيذ المالي، والربط بأنظمة التذاكر الفعلية، والنشر للجمهور.

> **تنبيه:** «درب» هيئة نقل افتراضية، وجميع بيانات الرحلات والسياسات والشكاوى اصطناعية لأغراض تدريبية.

## البرنامج التدريبي والمُعِدّة

- **البرنامج:** بناء أنظمة وكلاء الذكاء الاصطناعي
- **المرجع:** مختبرات مقرر AE-203 لأكاديمية سدايا
- **إعداد:** سارة الضويان (مشروع فردي، نفّذت جميع مراحله)

## أهداف المشروع حسب المراحل

| المرحلة | الإصدار | الهدف | المخرج |
|---|---|---|---|
| اليوم الأول | v0.1 | تشغيل المساعد وتحديد هويته وتعليماته | تعليمات «واصل» محفوظة بإصدار، مع اختبارات سلوك قابلة لإعادة التشغيل |
| اليوم الثاني | v0.2 | تحويل رسالة الراكب إلى إجراء | استخراج البيانات وفق مخطط، وأداتان (`get_trip_status` و`create_ticket`) تعملان ضمن حد للخطوات |
| اليوم الثالث | v0.3 | إضافة المعرفة الموثقة | إجابة عن السياسات مع معرّف المصدر، أو امتناع واضح عند غياب الدليل |
| اليوم الرابع | v1.0 | اختبار المساعد وتشغيله كخدمة | «واصل» v1.0 مع أدلة التشغيل وحدوده الموضحة |

## ماذا أنجزنا في كل يوم

### اليوم الأول (v0.1): إعداد المساعد وتحديد هويته

من خلال العمل على Google Colab، صغنا تعليمات «واصل» بصفته مساعداً ذكياً لهيئة «درب»، وحددنا نطاق ما يعمل عليه. ثم حسبنا عدد التوكنات في الطلب الواحد وقدّرنا تكلفته، وبنينا آلية لإعادة المحاولة عند الأخطاء المؤقتة فقط، بحد أقصى لعدد المحاولات.

**المخرج:** `Wasil_Day1.zip`

### اليوم الثاني (v0.2): من رسالة الراكب إلى إجراء

حوّلنا رسالة الراكب إلى أربعة حقول: المسار، والتاريخ، ونوع الشكوى، وطلب الاسترداد، وتحققنا منها بمخطط بيانات يسمح بإصلاحين كحد أقصى. وإذا نقصت معلومة أساسية، يطلب المساعد توضيحها أو يحيل الطلب إلى موظف. ثم ربطنا «واصل» بأداتين للاستعلام عن الرحلة وتسجيل الشكوى، وقارنّا سير العمل الثابت بحلقة الوكيل لاختيار الحد الأقصى للخطوات.

**المخرج:** `Wasil_Day2.zip`

### اليوم الثالث (v0.3): الإجابة من وثائق السياسات

جهّزنا وثائق «درب» بتوحيد النص العربي وتقسيمه إلى مقاطع، وقارنّا ثلاث طرق للبحث: بالكلمات، وبالمتجهات، والهجين. أصبح «واصل» يرفق مع كل إجابة معرّف مصدرها، ويتحقق الكود من أنه موجود وساري. وعند ضعف الدليل يمتنع المساعد ويوجّه الراكب إلى موظف، واخترنا عتبة الامتناع بناءً على بيانات المعايرة. كما تأكدنا من أنه يتجاهل التعليمات المزروعة في الوثائق.

**المخرج:** `Wasil_Day3.zip`

### اليوم الرابع (v1.0): اختبار المساعد وتشغيله كخدمة

أعددنا مجموعة تقييم من 42 حالة، وقسنا دقة المُقيِّم الآلي بمقارنته بالتسميات البشرية. واختبرنا ضوابط الحماية في إخفاء البيانات الشخصية وحظر التعليمات المزروعة، ثم شغّلنا «واصل» كخدمة FastAPI بواجهتَي `/health` و`/ask`، وقارنّا نتائج تشغيلين.

**المخرج:** `Wasil_Day4.zip`

## إعدادات الفريق

| الإعداد | المرحلة | القيمة | سبب الاختيار |
|---|---|---|---|
| `INTRO_AR` | v0.1 | «أنا واصل، مساعد درب الذكي. أساعدك في أسئلة الرحلات والسياسات.» | يعرّف واصل بوصفه مساعداً ذكياً ويوضح نطاقه، ومبني على الإصدار 3 من التعليمات الذي اجتاز اختباري السلوك. |
| `STEP_LIMIT` | v0.2 | `4` | بحد خطوة واحدة لم تُفتح التذكرة، ومن 2 فأكثر فُتحت. وعند 4 اكتملت الحالة بثلاثة استدعاءات، مع هامش لخطوة إضافية دون تكلفة زائدة. |
| `ABSTAIN_THRESHOLD` | v0.3 | `6` | على بيانات المعايرة، امتنعت العتبة 6 في 13/15 من الأسئلة غير القابلة للإجابة مع امتناع خاطئ 1/15، بينما رفعت العتبة 8 الامتناع الخاطئ إلى 3/15. وعلى بيانات الاختبار: 11/15 و1/15. |

## طريقة التشغيل والاختبارات والنتائج

خطوات التشغيل وأمثلة الطلبات والردود والتفاصيل الكاملة موضحة في القسم الإنجليزي أعلاه. وأبرز النتائج:

- **التقييم:** 37 من 42 حالة بالعتبة 6، و36 من 42 بالعتبة 4. خفض العتبة جعل الحالة GC-36 تُجاب بدل أن يُمتنع عنها، فأبقينا على 6.
- **المُقيِّم الآلي:** اتفاق 1.00 ومعامل كابا 1.00 على 30 إجابة.
- **الحماية:** حُظرت التعليمات المزروعة كلها (12/12)، وأُخفيت البيانات الشخصية كلها (12/12)، وأُخفيت رسالة سليمة واحدة خطأً (1/6).
- **التكلفة التقديرية لكل 1,000 طلب:** 0.11 بالسعر المنخفض، و3.59 بالسعر المرتفع.

## حدود النموذج

- النتائج تعكس سلوك محاكٍ بقواعد ثابتة، وليس نموذجاً لغوياً حياً.
- النطاق محصور في وثائق «درب» الاصطناعية.
- قواعد الإخفاء قد تخفي نصاً سليماً خطأً، مثل رقم مرجع يشبه رقم الهوية (RK-25).
- خمس حالات (GC-28 وGC-29 وGC-30 وGC-31 وGC-34) تستشهد بقسم صحيح لكنها لا تجيب عن السؤال، وفحص المعرّف وحده لا يكشفها.
- الاتفاق التام للمُقيِّم الآلي قيس على المحاكي، ويحتاج إعادة قياس مع نموذج حي.

## المراجع ومصدر المختبرات

بُني المشروع على مختبرات مقرر AE-203 لأكاديمية سدايا. استخدمنا منها دفاتر الأيام الأربعة، والمحاكي التعليمي، وبيانات «درب» الاصطناعية، وخدمة FastAPI المرجعية. وأضاف الفريق تعريف المساعد بالعربية، وحد خطوات الوكيل، وعتبة الامتناع، وحالتي تقييم إضافيتين.

- [صفحة مقرر AE-203](https://sdaiaacademy.github.io/ae-203)
- [المستودع المرجعي للمقرر](https://github.com/SDAIAAcademy/ae-203)
- [حساب أكاديمية سدايا على GitHub](https://github.com/SDAIAAcademy)

</div>
