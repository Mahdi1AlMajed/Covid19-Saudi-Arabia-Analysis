# COVID-19 in Saudi Arabia: Data Analysis 🇸🇦
An analysis of how the COVID-19 pandemic unfolded in Saudi Arabia from March 2020 to May 2023, based on a file of 841,469 records. It shows how cases moved over time, where they were concentrated, who was affected most, and whether vaccination coincided with a drop in infections.

## Key Findings

- The highest peak was recorded on 21 January 2022, at a 7-day average of 5,446 cases per day. Seven waves appeared over the period, and January 2022 was the highest month with 128,557 cases. Of the recorded cases, 98.4% recovered and 1.1% died.

- The strongest relationship we found was with age. The death rate for people aged 50 and over was 3.53%, compared with 0.16% for those under 50, which is about 22 times higher. Gender showed no notable difference: the death rate was 1.16% for males and 1.12% for females.

- Cases were concentrated in three regions, Makkah, the Eastern Province and Riyadh, which together account for 66% of the records.

## Data

- The analysis uses the case file Saudi_COVID19_Analytical_Dataset_841469.csv, where each row represents one case. Vaccination data comes from Our World in Data, specifically the number of people fully vaccinated per 100 people in Saudi Arabia.

- The main columns are date, region, city, gender, age, age group and status. The case file is not included in this project and must be placed in the data folder before running the notebook.

## Data Checks and Cleaning

- The file has no missing values, and the record ID is unique. We found 176,179 records that are identical in every column except the record ID, about 21% of the file. We kept them because each record has a different ID, and we cannot be sure they are true duplicates.

- The two pre-computed total columns in the file match the actual counts, but we did not sum them, to avoid double counting. We counted rows directly instead. We also confirmed that each city belongs to only one region.

## Tools Used
- Python: the analysis language.
- Jupyter Notebook: the environment for writing and running the code and documenting the results.
- Pandas: reading and cleaning the file, and grouping cases by date, region, age, gender and status.
- NumPy: supporting numerical operations.
- Matplotlib: drawing the charts and saving them as images.
- Seaborn: chart styling and the yearly cases chart.
- SciPy: detecting wave peaks with the find_peaks function.


## Questions and Results
1) Distribution of cases by status

- Out of 841,469 records, 827,923 recovered (98.4%), 3,900 are still active (0.5%), and 9,646 died (1.1%). There are no critical cases in the file.

2) Monthly trend

- The highest month was January 2022 with 128,557 cases. May 2023 has only a few days of data, so it should not be compared with the other months.

3) Peaks and number of waves

- Seven waves were detected using a 7-day moving average. Their peaks are:

- 21 June 2020: 4,418 cases per day
- 9 November 2020: 422 cases per day
- 2 July 2021: 1,374 cases per day
- 21 January 2022: 5,446 cases per day (the highest peak)
- 22 June 2022: 1,021 cases per day
- 30 October 2022: 254 cases per day
- 10 April 2023: 339 cases per day

The highest single day was 20 January 2022 with 5,648 cases. Note that the number of waves depends on the peak detection settings, so changing them may change the count.

4) Regions with the most recorded cases

- Makkah came first with 196,068 records, then the Eastern Province with 179,948, then Riyadh with 179,718. These numbers refer to the records in the file and do not represent the official total for each region.

5) Recovery and death rates across regions

- Recovery rates are very close, from 98.18% in Hail to 98.80% in Al Jawf. Death rates ranged from 0.77% in Al Jawf to 1.33% in Hail. Differences between regions are limited, and small regions have few records, so their rates are less stable.

6) Did vaccination coincide with a drop in cases?

- Full vaccination started around mid-2021, and coverage rose from about 5 to about 70 per 100 people by the end of 2021, then levelled off between 75 and 79. Cases stayed relatively low in the second half of 2021 and after the January 2022 wave.

- There is one important exception: the largest wave occurred in January 2022, after vaccination had already reached about 70 per 100, so vaccination did not prevent it. The chart shows coincidence only and does not prove that vaccination was the cause. Other factors may have played a role, such as natural immunity after infection, precautionary measures, and the nature of the variants.

7) How did the fatality rate change?

- In the first months (March to May 2020) the rate was high and unstable, approaching 4%, because few cases had been recorded. It then fell to about 1.1% in mid-2020, rose gradually to about 1.75% in early 2021, and declined to about 1.6% by the end of 2021. During the January 2022 wave it dropped to about 1.2%, then stabilised near 1.15% through 2023.

- This rate is cumulative, meaning total deaths divided by total cases. Its decline in 2022 therefore partly reflects the entry of very large numbers of new cases, and does not by itself prove that the disease became less deadly.

8) Age and death

- The age group with the most recorded cases is 30 to 39 with 210,451 cases, and the fewest is 90 to 99 with 3,886 cases. The death rate rises clearly with age:

10 to 19: 0.02%
20 to 29: 0.06%
30 to 39: 0.13%
40 to 49: 0.35%
50 to 59: 1.07%
60 to 69: 3.13%
70 to 79: 6.73%
80 to 89: 12.99%
90 to 99: 17.16%
----

9) Cases per year

According to the chart, there were about 362 thousand cases in 2020, about 192 thousand in 2021, about 272 thousand in 2022, and about 14 thousand in 2023 (up to 7 May only). These values are approximate because they were read from the chart.

10) Males and females

Males make up 65.0% of the records (546,938) and females 35.0% (294,531). Despite this difference in numbers, the death rate is very close: 1.16% for males and 1.12% for females.

-----------------------------------------------
## Conclusion
- 98.4% of records recovered and 1.1% died.
- Seven waves appeared, and the highest peak was on 21 January 2022.
- Makkah, the Eastern Province and Riyadh account for 66% of the records.
- Recovery rates are close across regions (98 to 99%).
- Age is the strongest factor we found: the death rate rises from 0.16% under 50 to 3.53% at 50 and over.
- There is no notable difference in death rate between males and females.

## Limitations
- The file is a sample, not the full official figures, so the results apply to this file only.
- Each record has a single status as a snapshot, so we cannot track a patient moving from active to recovered.
- The regional distribution in the file may not match official figures.
- About 21% of records are identical in every column except the record ID, which may affect the counts if they are true duplicates.
- The relationships in this analysis are descriptive and do not prove causation.



---

## نبذة بالعربي

تحليل كوفيد-19 في المملكة العربية السعودية

تحليل لتطور جائحة كوفيد-19 في السعودية من مارس 2020 إلى مايو 2023، اعتمادًا على ملف يضم 841,469 سجلًا. يوضح التحليل كيف تحركت الحالات عبر الزمن، وأين تركزت، ومن تأثر أكثر، وهل تزامن التطعيم مع انخفاض الإصابات.

أبرز ما وجدناه

أعلى ذروة سُجلت في 21 يناير 2022 بمتوسط 5,446 حالة يوميًا. ظهرت سبع موجات خلال الفترة، وكان يناير 2022 أعلى شهر بعدد 128,557 حالة. تعافى 98.4% من المسجلين وتوفي 1.1%.

أقوى علاقة وجدناها كانت مع العمر. نسبة الوفاة لمن أعمارهم 50 سنة فأكثر بلغت 3.53%، مقابل 0.16% لمن هم أقل من 50، أي أنها أعلى بنحو 22 ضعفًا. أما الجنس فلم يُظهر فرقًا يُذكر، إذ بلغت نسبة الوفاة 1.16% للذكور و1.12% للإناث.

تركزت الحالات في ثلاث مناطق هي مكة والمنطقة الشرقية والرياض، وتمثل معًا 66% من السجلات.

البيانات

اعتمد التحليل على ملف الحالات Saudi_COVID19_Analytical_Dataset_841469.csv، وكل صف فيه يمثل حالة واحدة. أما بيانات التطعيم فمصدرها موقع Our World in Data، وتحديدًا مؤشر عدد المطعّمين تطعيمًا كاملًا لكل 100 شخص في السعودية.

أهم أعمدة الملف: التاريخ، المنطقة، المدينة، الجنس، العمر، الفئة العمرية، والحالة الصحية. ملف الحالات غير مرفق مع المشروع، ويجب وضعه في مجلد data قبل تشغيل المفكرة.

فحص البيانات وتنظيفها

لا توجد قيم فارغة في الملف، ورقم السجل فريد. وجدنا 176,179 سجلًا متطابقًا في كل الأعمدة عدا رقم السجل، أي نحو 21% من الملف. أبقيناها لأن لكل سجل رقمًا مختلفًا، ولا يمكن الجزم بأنها تكرار حقيقي.

عمودا الإجمالي الجاهزان في الملف يطابقان العد الفعلي، لكننا لم نجمعهما حتى لا يتكرر العد، واستخدمنا عدّ الصفوف مباشرة. وتأكدنا أن كل مدينة تتبع منطقة واحدة فقط.

## الأدوات المستخدمة
Python: لغة التحليل.
Jupyter Notebook: بيئة كتابة الكود وتشغيله وتدوين النتائج.
Pandas: قراءة الملف وتنظيفه وتجميع الحالات حسب التاريخ والمنطقة والعمر والجنس والحالة.
NumPy: العمليات الحسابية المساندة.
Matplotlib: رسم المخططات وحفظها كصور.
Seaborn: تنسيق الرسوم ورسم مخطط الإصابات السنوية.
SciPy: اكتشاف قمم الموجات بدالة find_peaks.

## الأسئلة والنتائج
1) توزيع الحالات حسب الحالة الصحية

من 841,469 سجلًا: تعافى 827,923 (98.4%)، وبقي نشطًا 3,900 (0.5%)، وتوفي 9,646 (1.1%). لا توجد حالات حرجة في الملف.

2) التطور الشهري

أعلى شهر كان يناير 2022 بعدد 128,557 حالة. شهر مايو 2023 فيه أيام قليلة فقط، فلا يصح مقارنته ببقية الأشهر.

3) الذروات وعدد الموجات

اكتُشفت سبع موجات بحساب المتوسط المتحرك لسبعة أيام، وقمتها كالتالي:

21 يونيو 2020: 4,418 حالة يوميًا
9 نوفمبر 2020: 422 حالة يوميًا
2 يوليو 2021: 1,374 حالة يوميًا
21 يناير 2022: 5,446 حالة يوميًا (أعلى ذروة)
22 يونيو 2022: 1,021 حالة يوميًا
30 أكتوبر 2022: 254 حالة يوميًا
10 أبريل 2023: 339 حالة يوميًا

أعلى يوم منفرد كان 20 يناير 2022 بعدد 5,648 حالة. ويُلاحظ أن عدد الموجات يتأثر بإعدادات اكتشاف القمم، فتغييرها قد يغيّر العدد.

4) المناطق الأكثر تسجيلًا

جاءت مكة في المقدمة بـ 196,068 سجلًا، ثم المنطقة الشرقية بـ 179,948، ثم الرياض بـ 179,718. وهذه الأعداد تخص سجلات الملف ولا تمثل الإجمالي الرسمي لكل منطقة.

5) التعافي والوفاة بين المناطق

نسب التعافي متقاربة جدًا، من 98.18% في حائل إلى 98.80% في الجوف. ونسب الوفاة تراوحت بين 0.77% في الجوف و1.33% في حائل. الفروق بين المناطق محدودة، والمناطق الصغيرة سجلاتها قليلة فنسبها أقل استقرارًا.

6) هل تزامن التطعيم مع انخفاض الحالات؟

بدأ التطعيم الكامل تقريبًا في منتصف 2021، وارتفعت النسبة من نحو 5 إلى نحو 70 لكل 100 بحلول نهاية 2021، ثم استقرت بين 75 و79. وبقيت الحالات منخفضة نسبيًا في النصف الثاني من 2021 وبعد موجة يناير 2022.

لكن هناك استثناءً مهمًا: أكبر موجة حدثت في يناير 2022 بعد أن وصل التطعيم إلى نحو 70 لكل 100، أي أن التطعيم لم يمنعها. والرسم يُظهر تزامنًا فقط ولا يثبت أن التطعيم هو السبب. فقد تكون هناك عوامل أخرى مثل المناعة الطبيعية بعد الإصابة والإجراءات الاحترازية وطبيعة المتحورات.

7) كيف تغيرت نسبة الوفيات؟

في الأشهر الأولى (مارس إلى مايو 2020) كانت النسبة مرتفعة وغير مستقرة وقاربت 4%، بسبب قلة الحالات المسجلة. ثم انخفضت إلى نحو 1.1% في منتصف 2020، وارتفعت تدريجيًا إلى نحو 1.75% في أوائل 2021، ثم تراجعت إلى نحو 1.6% بنهاية 2021. وفي موجة يناير 2022 انخفضت إلى نحو 1.2%، ثم استقرت قرب 1.15% حتى 2023.

هذه النسبة تراكمية، أي إجمالي الوفيات مقسومًا على إجمالي الحالات. لذلك فانخفاضها في 2022 يعكس جزئيًا دخول أعداد ضخمة من الحالات الجديدة، ولا يثبت وحده أن المرض أصبح أقل فتكًا.

8) العمر والوفاة

أكثر فئة عمرية تسجيلًا للحالات هي 30 إلى 39 سنة بـ 210,451 حالة، وأقلها 90 إلى 99 سنة بـ 3,886 حالة. ونسبة الوفاة ترتفع بوضوح مع العمر:

10 إلى 19 سنة: 0.02%
20 إلى 29 سنة: 0.06%
30 إلى 39 سنة: 0.13%
40 إلى 49 سنة: 0.35%
50 إلى 59 سنة: 1.07%
60 إلى 69 سنة: 3.13%
70 إلى 79 سنة: 6.73%
80 إلى 89 سنة: 12.99%
90 إلى 99 سنة: 17.16%
9) الإصابات في كل سنة

بحسب الرسم، سُجل نحو 362 ألف إصابة في 2020، ونحو 192 ألفًا في 2021، ونحو 272 ألفًا في 2022، ونحو 14 ألفًا في 2023 (حتى 7 مايو فقط). هذه القيم تقريبية لأنها مقروءة من الرسم.

10) الذكور والإناث

يمثل الذكور 65.0% من السجلات (546,938) والإناث 35.0% (294,531). ورغم هذا الفرق في العدد، فنسبة الوفاة متقاربة جدًا: 1.16% للذكور و1.12% للإناث.

## الاستنتاجات
98.4% من السجلات تعافي و1.1% وفيات.
ظهرت سبع موجات، وأعلى ذروة في 21 يناير 2022.
مكة والشرقية والرياض تمثل 66% من السجلات.
نسب التعافي متقاربة بين المناطق (98 إلى 99%).
العمر أقوى عامل وجدناه: الوفاة ترتفع من 0.16% تحت 50 سنة إلى 3.53% عند 50 فأكثر.
لا فرق يُذكر في نسبة الوفاة بين الذكور والإناث.
القيود
الملف عينة وليس الأرقام الرسمية الكاملة، فالنتائج تخص هذا الملف فقط.
لكل سجل حالة واحدة كلقطة، فلا يمكن تتبع تحول المصاب من نشط إلى متعافٍ.
توزيع المناطق في الملف قد لا يطابق الأرقام الرسمية.
نحو 21% من السجلات متطابقة في كل الأعمدة عدا رقم السجل، وقد يؤثر ذلك على العد إن كانت تكرارًا فعليًا.
العلاقات في التحليل وصفية ولا تثبت سببًا.
# © Mahdi Al-Majed. All rights reserved.
