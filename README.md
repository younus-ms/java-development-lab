# Java Development Lab

> **An offline Java practice lab in one HTML file: 35 code-defect challenges, a Java code simulator and 9 guided labs, with trainer mode and CSV export.**
>
> **مختبر تدريب جافا يعمل بدون إنترنت في ملف HTML واحد: ٣٥ تحدّيًا لاكتشاف الأخطاء في الكود، ومحاكي جافا، و٩ معامل موجّهة، مع وضع المدرّب وتصدير CSV.**

<p align="center"><img src="docs/screenshot.png" width="760" alt="Challenge 01 in Java Development Lab: a record that accepts any Money"></p>

## What it is

A training tool for a Java development course. Each challenge shows real Java, Spring, Angular or Dockerfile code with one defect in it. The trainee chooses the fix, picks the faulty line, orders the remediation steps, or repairs a whole program and runs it against tests. Every answer comes with an explanation in English and Arabic. The whole app is one HTML file. It needs no server, no internet and no accounts.

## What is inside

- **35 challenges across 8 modules**: language and design, functional and concurrency, Spring Boot, persistence, Angular, testing and security, containers. 21 choose-the-fix, 5 pick-the-line, 3 order-the-steps and 6 fix-the-code. 10 points each, 350 in total.
- **9 individual labs, 27 checked steps**: guided work done alone, 5 points a step, 135 in total. So 350 + 135 = 485 points.
- **A code simulator.** Type Java and run it, or step through it statement by statement with the variables and the output beside it. It is a **simulation of a defined subset of Java, not the JVM**. The supported and excluded constructs are listed on the simulator screen. Not in the subset: `BigDecimal`, streams and lambdas, records, `switch`, enums, annotations, interfaces, threads, file and network I/O. Anything outside the subset stops with a message naming the construct. Do not use it to settle a question about real Java behaviour.
- **Trainer mode**, behind a PIN: every trainee on that copy of the file with score, solved count, lab points, hints and activity, a cell per challenge, and **CSV export** (35 challenge columns plus 9 lab columns, one row per trainee).
- **Scoring**: a wrong answer costs 1 point and shows why that option fails, a hint costs 3, and a solved challenge never scores below 2. Running tests in fix-the-code exercises is free.

`Trainer-Note.pdf` is a one-page guide for the trainer: opening the file, scoring, the simulator, a three-day plan, trainer mode and known limits.

## How to run

1. Download `java-development-lab.html`.
2. Open it in Chrome or Edge (double-click). That is all: no server, no internet.

Each trainee types a name once. Results are stored in that browser, for that file, on that machine. Deep links: `#c=c23` opens a challenge, `#lab=l4` a lab, `#sim` the simulator, `#trainer` trainer mode.

## Notes

- **Change the trainer PIN before real use.** It ships as a demo default (`2468`) in the `CONFIG` object near the top of the script in the HTML file.
- **The app contains its own answer key.** It is an offline training tool, not an exam system. Grading runs in the browser, so a determined trainee can read or edit the file or the stored data. Results stay on each machine; there is no central database.
- The Arabic toggle covers the explanation panels. Questions, code and labs are in English.

## Files

| File | What |
|---|---|
| `java-development-lab.html` | The whole app |
| `Trainer-Note.pdf` | One-page trainer guide |
| `docs/screenshot.png` | Screenshot of challenge 01 |

---

<div dir="rtl">

## عن المشروع

أداة تدريب لكورس تطوير جافا. كل تحدٍّ فيه كود حقيقي (جافا أو Spring أو Angular أو Dockerfile) بعيب واحد: المتدرب يختار الإصلاح، أو يحدّد السطر الغلط، أو يرتّب خطوات المعالجة، أو يصلح برنامج كامل ويشغّله على اختبارات. كل إجابة معاها شرح بالعربي والإنجليزي. التطبيق كله ملف HTML واحد، بدون سيرفر ولا إنترنت ولا حسابات.

## المحتوى

- **٣٥ تحدّيًا في ٨ وحدات**: اللغة والتصميم، البرمجة الوظيفية والتزامن، Spring Boot، التخزين، Angular، الاختبار والأمان، الحاويات. كل تحدٍّ ١٠ نقاط، يعني ٣٥٠.
- **٩ معامل فردية، ٢٧ خطوة** بتتفحص تلقائيًا: ٥ نقاط للخطوة، يعني ١٣٥ نقطة.
- **محاكي كود**: بتكتب جافا وتشغّلها أو تمشي عليها سطر سطر وتشوف المتغيرات والمخرجات. المحاكي **محاكاة لجزء محدّد من جافا، مش الـJVM**، وقائمة المدعوم والمستبعد مكتوبة في شاشته.
- **وضع المدرّب** بكلمة سر (PIN): نتيجة كل متدرب على النسخة دي، وتصدير CSV.

## التشغيل

نزّل `java-development-lab.html` وافتحه في Chrome أو Edge. كده.

## ملاحظات مهمة

- **غيّر الـPIN الخاص بالمدرّب قبل أي استخدام حقيقي**: القيمة الافتراضية `2468` للعرض فقط، وهي في كائن `CONFIG` داخل ملف الـHTML.
- **التطبيق فيه مفتاح الإجابات**، لأنه أداة تدريب أوفلاين مش نظام امتحانات. التصحيح بيتم في المتصفح.

</div>
