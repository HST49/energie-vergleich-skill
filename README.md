# Energie-Vergleich Skill

**[Deutsch](#deutsch) · [English](#english) · [العربية](#العربية)**

## Deutsch

Ein Skill für Claude, der Strom- und Gasangebote in Deutschland nach dem vergleicht, was wirklich jeden Monat zu zahlen ist.

Viele Portale zeigen einen Monatspreis, in den der Neukundenbonus schon eingerechnet ist. Abgebucht wird aber oft mehr, weil der Bonus meist erst mit der Jahresrechnung kommt. Dieser Skill

- berechnet die monatliche Zahlung **vor** Bonus,
- zeigt den Grundpreis und den Arbeitspreis getrennt und bewertet beide zusammen,
- nennt den Bonus separat, mit Bedingungen und Auszahlungszeitpunkt,
- nimmt den örtlichen Grundversorger immer in den Vergleich auf,
- bietet bei offenen Fragen eine fertige E-Mail an den Anbieter an, mit allen Fragen in einer Nachricht. Gesendet wird nur nach Ihrer Zustimmung,
- vergleicht auf Wunsch mit Ihrem jetzigen Vertrag (ein Foto oder PDF von Vertrag oder Rechnung genügt) und sagt offen, wenn Bleiben günstiger ist,
- fragt immer nur eine Sache auf einmal und wartet auf Ihre Antwort, mit Auswahlknöpfen, wenn die App das unterstützt,
- hilft nach Ihrer Wahl weiter: mit dem Link zum Angebot oder beim Ausfüllen im Browser, und mit einer Zusammenfassung samt Widerrufsfrist. Bankdaten, Zustimmungen und die Bestellung bleiben bei Ihnen.

**So geht es:** Jahresverbrauch in kWh, Postleitzahl und gewünschte Vertragslaufzeit (12 oder 24 Monate) angeben, zum Beispiel:

```text
/energie-vergleich 3500 10115 12
```

Ohne Laufzeit werden 12 und 24 Monate gezeigt, in derselben Tabelle nach Laufzeit getrennt. Das günstigste Angebot je Laufzeit ist mit 🟢 markiert, der Grundversorger mit ⭐.

Die Tabelle zeigt die Verbrauchskosten pro Jahr und den Grundpreis pro Monat und pro Jahr in eigenen Spalten, dann die Jahressumme, immer berechnet mit dem angegebenen Verbrauch. Bei Strom zeigt eine weitere Spalte die Monatszahlung mit Zählergebühr. Über der Tabelle steht, woher die Preise kommen. Schreiben Sie in Ihrer Sprache, Claude antwortet darin.

### Installation

**Im normalen Claude-Chat (Web oder Desktop):**

1. [`energie-vergleich.zip`](https://github.com/HST49/energie-vergleich-skill/releases/latest/download/energie-vergleich.zip) herunterladen, nicht entpacken.
2. In Claude unter Settings > Capabilities die Option "Code execution and file creation" einschalten.
3. In der Seitenleiste "Plugins" öffnen, dann "Add" und "Upload plugin" wählen und die ZIP-Datei hochladen. Steht dort noch "Customize": Skills > "+" > "+ Create skill" > "Upload a skill".
4. Den Skill einschalten, einen neuen Chat öffnen und schreiben: `Nutze den Skill energie-vergleich: 3500 10115 12`

Am einfachsten geht es am Computer in der Claude-Desktop-App: Dort kann Claude den eingebauten Browser selbst öffnen und die Preise lesen. Die Erweiterung "Claude in Chrome" geht auch. Ohne Browser bittet der Skill um die Angebote als Text oder Screenshot.

**Aktualisieren:** Zuerst die alte Version unter "Plugins" entfernen, dann die neue ZIP-Datei hochladen. Sonst meldet Claude, dass der Name schon vergeben ist.

**In Claude Code:** den Ordner `skills/energie-vergleich` nach `~/.claude/skills/` kopieren (Windows: `%USERPROFILE%\.claude\skills\`). Der kopierte Ordner wirkt nur in Claude Code, nicht im normalen Chat.

### Getestet

Stand Dezember 2026, mit einzelnen Vergleichen: Strom für 12 und 24 Monate, Gas für 12 Monate, Antworten auf Arabisch und Türkisch, Preise aus dem eingebauten Browser und aus Chrome. Die Hilfe nach der Auswahl eines Angebots wurde bis zur Seite mit der Zahlungsart getestet, ohne Bestellung.

## English

A skill for Claude that compares electricity and gas offers in Germany by what you really pay each month.

Many portals show a monthly price with the new-customer bonus already averaged in. The amount debited is often higher, because the bonus usually arrives with the yearly bill. This skill

- calculates the monthly payment **before** any bonus,
- shows the fixed fee (Grundpreis) and the price per kWh (Arbeitspreis) separately and judges them together,
- lists the bonus on its own, with its conditions and payment date,
- always includes the local default supplier (Grundversorger),
- offers a ready-made email to the supplier when something is unclear, with all questions in one message. Nothing is sent without your approval,
- compares with your current contract if you like (a photo or PDF of the contract or bill is enough), and says so plainly when staying is cheaper,
- asks only one thing at a time and waits for your answer, with buttons to choose from if the app supports them,
- helps after you choose: with the link to the offer or by filling in the form in the browser, and with a summary that includes the withdrawal deadline. Bank details, consents and the order stay with you.

**How to use it:** give your yearly usage in kWh, your postcode and the contract length you want (12 or 24 months), for example:

```text
/energie-vergleich 3500 10115 12
```

Without a contract length, you see both 12 and 24 months, grouped by length in the same table. The cheapest offer for each length is marked 🟢, the Grundversorger ⭐.

The table shows the yearly usage cost and the Grundpreis per month and per year in separate columns, then the yearly total, always calculated with the usage you gave. For electricity, another column shows the monthly payment with the meter fee. A line above the table says where the prices come from. Write in your own language and Claude replies in it.

### Installation

**In the normal Claude chat (web or desktop):**

1. Download [`energie-vergleich.zip`](https://github.com/HST49/energie-vergleich-skill/releases/latest/download/energie-vergleich.zip). Do not unzip it.
2. In Claude, turn on "Code execution and file creation" under Settings > Capabilities.
3. Open "Plugins" in the sidebar, choose "Add", then "Upload plugin", and upload the ZIP file. If you still see "Customize": Skills > "+" > "+ Create skill" > "Upload a skill".
4. Switch the skill on, open a new chat and write: `Use the energie-vergleich skill: 3500 10115 12`

It is easiest on a computer in the Claude desktop app: Claude can open the built-in browser there and read the prices itself. The "Claude in Chrome" extension works too. Without one, the skill asks you to paste the offers as text or a screenshot.

**Updating:** first remove the old version under "Plugins", then upload the new ZIP file. Otherwise Claude reports that the name is already in use.

**In Claude Code:** copy the folder `skills/energie-vergleich` to `~/.claude/skills/` (Windows: `%USERPROFILE%\.claude\skills\`). The copied folder works only in Claude Code, not in the normal chat.

### Tested

As of December 2026, with single comparisons: electricity for 12 and 24 months, gas for 12 months, answers in Arabic and Turkish, prices read in the built-in browser and in Chrome. The help after you choose an offer was tested up to the payment method page, without an order.

<div dir="rtl">

## العربية

مهارة لـ Claude تقارن عروض الكهرباء والغاز في ألمانيا بحسب ما تدفعه فعليًا كل شهر.

تعرض مواقع كثيرة سعرًا شهريًا حُسمت منه مكافأة العملاء الجدد مسبقًا، ثم يُخصم من حسابك مبلغ أعلى، لأن المكافأة تصل غالبًا مع الفاتورة السنوية. هذه المهارة:

- تحسب الدفعة الشهرية **قبل** المكافأة.
- تعرض الرسم الثابت وسعر الكيلوواط ساعة كلًّا على حدة، وتحكم عليهما معًا.
- تذكر المكافأة منفصلة مع شروطها وموعد دفعها.
- تُدخل شركة التزويد الأساسية في المنطقة في كل مقارنة.
- تعرض عليك رسالة جاهزة إلى الشركة إذا بقي أمر غير واضح، وتجمع فيها كل الأسئلة. ولا تُرسل شيئًا دون موافقتك.
- تقارن العروض بعقدك الحالي إن أردت (تكفي صورة من العقد أو الفاتورة، أو ملف PDF)، وتخبرك بوضوح إذا كان البقاء عليه أرخص.
- تطرح عليك سؤالًا واحدًا في كل مرة، وتنتظر جوابك، مع أزرار للاختيار إذا كان التطبيق يدعمها.
- تساعدك بعد الاختيار: برابط العرض أو بتعبئة النموذج في المتصفح، ثم بملخّص يتضمن آخر موعد للتراجع عن العقد. أما البيانات البنكية والموافقات والطلب النهائي فتبقى بيدك.

**طريقة الاستخدام:** اكتب استهلاكك السنوي بالكيلوواط ساعة، ثم الرمز البريدي، ثم مدة العقد المرغوبة (12 أو 24 شهرًا)، مثل:

</div>

```text
/energie-vergleich 3500 10115 12
```

<div dir="rtl">

إذا لم تكتب المدة، تظهر عقود 12 و24 شهرًا معًا في الجدول نفسه، مرتبةً بحسب المدة. الرمز 🟢 يميّز أرخص عرض لكل مدة، والرمز ⭐ يميّز شركة التزويد الأساسية.

يعرض الجدول كلفة الاستهلاك السنوي والرسم الثابت الشهري والسنوي في أعمدة منفصلة، ثم المجموع السنوي، ويُحسب دائمًا على كمية الاستهلاك التي كتبتها. وفي الكهرباء يعرض عمود آخر الدفعة الشهرية مع رسم العداد. ويذكر سطر فوق الجدول مصدر الأسعار. اكتب بلغتك، وسيجيبك Claude بها.

### طريقة تثبيت المهارة

1. نزّل الملف المضغوط من الرابط التالي، ولا تفك ضغطه:

</div>

[energie-vergleich.zip](https://github.com/HST49/energie-vergleich-skill/releases/latest/download/energie-vergleich.zip)

<div dir="rtl">

2. فعّل هذا الخيار في إعدادات Claude:

</div>

```text
Settings > Capabilities > Code execution and file creation
```

<div dir="rtl">

3. ارفع الملف من الشريط الجانبي:

</div>

```text
Plugins > Add > Upload plugin
```

<div dir="rtl">

إذا كان القسم عندك باسم Customize، فالطريق هو:

</div>

```text
Customize > Skills > + > + Create skill > Upload a skill
```

<div dir="rtl">

4. فعّل المهارة، وافتح محادثة جديدة، ثم اكتب:

</div>

```text
استخدم مهارة energie-vergleich: 3500 10115 12
```

<div dir="rtl">

الأسهل أن تستخدم المهارة على الحاسوب في تطبيق Claude لسطح المكتب، فهناك يستطيع فتح المتصفح المدمج وقراءة الأسعار بنفسه. ويمكنك أيضًا استخدام إضافة Claude لمتصفح كروم. ومن دون متصفح تطلب منك المهارة لصق العروض نصًا أو صورة.

**تحديث المهارة:** احذف النسخة القديمة أولًا من صفحة الإضافات، ثم ارفع الملف الجديد. وإلا فستظهر رسالة بأن الاسم مستخدم من قبل.

### الاختبارات

اختُبرت المهارة حتى كانون الأول 2026 بمقارنات فردية شملت: الكهرباء لمدة 12 و24 شهرًا، والغاز لمدة 12 شهرًا، والإجابة بالعربية والتركية، وقراءة الأسعار من المتصفح المدمج ومن كروم. أما المساعدة بعد اختيار العرض فاختُبرت حتى صفحة طريقة الدفع، من دون طلب.

</div>

## Other languages

Claude replies in the language you write in.

- **Türkçe:** Almanya'daki elektrik ve gaz tekliflerini, bonus düşülmeden önce her ay gerçekten ödediğiniz tutara göre karşılaştırır.
- **Українська:** Порівнює пропозиції електроенергії та газу в Німеччині за сумою, яку ви справді платите щомісяця, без урахування бонусу.
- **Русский:** Сравнивает предложения электроэнергии и газа в Германии по сумме, которую вы действительно платите каждый месяц, без учёта бонуса.
- **Polski:** Porównuje oferty prądu i gazu w Niemczech według kwoty, którą naprawdę płacisz co miesiąc, bez uwzględniania bonusu.
- **Română:** Compară ofertele de curent electric și gaz din Germania după suma pe care o plătiți cu adevărat în fiecare lună, fără bonus.

<div dir="rtl">

**فارسی:** پیشنهادهای برق و گاز در آلمان را بر اساس مبلغی که واقعاً هر ماه می‌پردازید، بدون احتساب پاداش، مقایسه می‌کند.

</div>

## Search words

- **Deutsch:** Stromvergleich, Strompreisvergleich, Stromtarif, Stromanbieter wechseln, Gasvergleich, Gasanbieter wechseln
- **English:** compare electricity Germany, electricity price comparison, energy tariff comparison, switch electricity supplier, compare gas prices
- **Türkçe:** elektrik karşılaştırma, elektrik tarifesi, Almanya elektrik fiyatları, elektrik şirketi değiştirme, doğalgaz karşılaştırma
- **Українська:** порівняння тарифів на електроенергію, ціна на світло, електроенергія в Німеччині, змінити постачальника, порівняння цін на газ
- **Русский:** сравнение тарифов на электроэнергию, цена на свет, электричество в Германии, сменить поставщика, сравнение цен на газ
- **Polski:** porównanie cen prądu, tani prąd, prąd w Niemczech, zmiana dostawcy prądu, porównanie cen gazu
- **Română:** comparare prețuri curent electric, furnizor curent, curent electric Germania, schimbare furnizor, comparare prețuri gaz

<div dir="rtl">

**العربية:** مقارنة أسعار الكهرباء، عروض الكهرباء في ألمانيا، شركات الكهرباء، تغيير شركة الكهرباء، مقارنة أسعار الغاز

**فارسی:** مقایسه قیمت برق، قبض برق، برق در آلمان، تغییر شرکت برق، مقایسه قیمت گاز

</div>

## Formula

```text
usage cost         = kWh x ct per kWh / 100
year before bonus  = usage cost + yearly Grundpreis
month before bonus = year before bonus / 12
yearly settlement  = instalments paid - usage cost - Grundpreis + bonus
```

This is a price comparison aid, not legal advice. Always check the supplier's current prices and terms before signing.

## License

Copyright (c) 2026 HST. Licensed under [CC BY-NC 4.0](LICENSE) ([summary](https://creativecommons.org/licenses/by-nc/4.0/)).

- **English:** You may use, share and adapt this skill for free if you credit HST, link to the license and say what you changed. Commercial use, including selling it, is not allowed.
- **Deutsch:** Sie dürfen diesen Skill kostenlos nutzen, teilen und anpassen, wenn Sie HST nennen, auf die Lizenz verlinken und Änderungen angeben. Kommerzielle Nutzung, auch der Verkauf, ist nicht erlaubt.

<div dir="rtl">

**العربية:** يجوز لك استخدام هذه المهارة ومشاركتها وتعديلها مجانًا، بشرط ذكر HST ووضع رابط الرخصة وبيان ما عدّلته. ولا يجوز استخدامها تجاريًا، ومن ذلك بيعها.

</div>

This project is independent and not affiliated with Anthropic, any comparison portal or any energy supplier.
