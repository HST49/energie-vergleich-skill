---
name: energie-vergleich
license: CC-BY-NC-4.0
description: Compare electricity and gas offers in Germany by what is really paid each month before any bonus, by Grundpreis and by price per kWh, always including the local Grundversorger. Use whenever someone in Germany asks about electricity or gas tariffs, suppliers, switching, monthly instalments (Abschlag), a yearly bill, a letter or ad with an energy price, or a Verivox or CHECK24 result, even for a single offer. Triggers include Stromvergleich, Gasvergleich, Stromanbieter wechseln, Grundpreis, Arbeitspreis, Abschlag, Neukundenbonus, Grundversorgung, compare electricity Germany, electricity price comparison, Strompreisvergleich, Stromtarif, عروض الكهرباء في ألمانيا, مقارنة شركات الكهرباء, مقارنة عروض الغاز, elektrik karşılaştırma, elektrik tarifesi, порівняння тарифів на електроенергію, ціна на світло, сравнение тарифов на электроэнергию, цена на свет, porównanie cen prądu, tani prąd, comparare prețuri curent electric, furnizor curent, مقایسه قیمت برق, قبض برق.
---

# Energie-Vergleich: compare German energy offers honestly

Portals and suppliers often show a monthly figure with the first-year bonus already averaged in. The customer then sees a higher amount debited, because the bonus usually arrives with the first yearly bill. This skill compares what actually leaves the account.

Reply in the user's language. Any language works, not only German, English or Arabic. This covers everything the user sees, including short progress notes while you read the portals.

If the user sends only numbers, find the language in this order:

1. The language of anything they wrote before, or a language they set in their preferences.
2. If there is nothing, reply in German and start with this line, so that people can recognise their own language:

       Deutsch · English · Türkçe · العربية · Українська · Русский · Polski · Română · فارسی · … → just write in your language

Once they write a word in another language, switch to it and stay there. Do not guess the language from a name, a postcode or the computer's system language: many people in Germany use a device set to another language than their own.

Keep the German contract terms next to the translation, since they appear on the bill.

## One question at a time

When something is needed from the user, ask one question, wait for the answer, then ask the next one. Never send a list of questions, and put only one question in a message, also at the end of a comparison.

- Start with the question that decides most about what comes next. After each answer, drop the questions that are no longer needed.
- Ask only what is needed to go on. Do not ask for anything the user already said.
- If the user answers several things at once, take them all and do not ask again.
- One question may offer choices, such as 12 months, 24 months or both.
- **Choices as buttons:** when a question has a few fixed answers and the app gives Claude a tool that shows tappable choices, ask it with that tool, one question per call, and do not repeat it as text. This fits contract length, gas connection (yes, no, not sure), electricity or gas or both, which offer, and who continues the order. If the tool allows only a few choices, show the most useful ones and say that the user can also type another answer. Without such a tool, write the choices as a short list. Postcode, usage, prices and personal data are typed.
- An email to a supplier is different: it keeps all its questions together (see "Open questions").

## The rule

1. **The Grundpreis is a fixed cost.** It is charged however little is used and never refunded. Lower is better.
2. **The Arbeitspreis (price per kWh) counts just as much.** Judge the two together, never one alone.
3. **The bonus stays out of the monthly figure and out of the ranking.** Show it separately. If the user says they switch every year and want the lowest first-year cost, add a second ranking after bonus.

## Formulas

    usage cost         = kWh x ct per kWh / 100
    year before bonus  = usage cost + yearly Grundpreis
    month before bonus = year before bonus / 12
    year after bonus   = year before bonus - bonus

Yearly settlement (Jahresabrechnung):

    result = instalments paid - (kWh used x price per kWh) - yearly Grundpreis + bonus, if any

Positive means money back, negative means a back-payment.

- Use gross prices (brutto, including VAT). Convert a monthly Grundpreis with x 12.
- Calculate from Arbeitspreis and Grundpreis. Do not copy the portal's monthly figure.
- **Quick check:** 1 ct per kWh is worth kWh / 100 euros a year, so 35 euros at 3,500 kWh.
- **Switch point** between a low-Grundpreis offer and a low-Arbeitspreis offer: Grundpreis difference in euros per year / Arbeitspreis difference in euros per kWh. Below that usage, the lower Grundpreis wins.
- If the price changes during the period, for example through a tax change, calculate each part separately and say so.

## Start here: yearly kWh, postcode and contract length

The user can write just the numbers, in any order. The contract length is 12, 24 or both:

    3500 10115 12

- German postcodes have exactly five digits and can start with 0 (keep the zero). A lone 12 or 24 is the contract length in months. The remaining number is the yearly usage in kWh, with or without a thousands separator. If two numbers could be the postcode, ask which is which.
- When usage and postcode are there, start comparing at once. If the user's first message has both but no contract length, do not ask: show both lengths and say so. Assume electricity unless the user mentions gas, and say so.
- When usage or postcode is missing, ask for the missing values one at a time: first the postcode, then the yearly usage, then the contract length (12 months, 24 months or both), then the current supplier (see "Current supplier"). The yearly usage is on the last bill (Jahresverbrauch).
- If the user cannot find the usage, use a rough estimate, label it as one, and show how the result moves with usage.
- Calculate every offer with exactly the kWh the user gave, and show that number in the table.

## Gather

1. **Place.** If the postcode covers several towns or districts, prices can differ. Ask only when the portal requires a choice.
2. **Electricity or gas.** Gas bills may state cubic metres. Use the kWh figure from the bill. Special meters (heat pump, night storage, day/night) need their own tariffs, so ask if anything points to one. For gas, see "Gas connection and full address" below.
3. **The local Grundversorger, every time.** This is the default supplier for the area, a separate one for electricity and for gas. Look it up for the postcode. Include its Grundversorgung tariff and its best bookable tariff of the chosen contract length from its own site, even when they are expensive or missing from the portal. The Grundversorgung price on a portal can be one that starts only later, or can leave out a tax cut that the other offers already include. Then the savings shown by the portal are too high: do not repeat them, calculate them on the same basis. If the supplier has announced a new price, name both prices with their dates, and use the one that applies for most of the next 12 months in the table.
4. **The current contract:** supplier and price, see "Current supplier" below. Ask for the end date and notice period only after the user picks an offer.
5. **Market offers.** On a portal, exclude bonuses first (Verivox: "keine Boni einberechnen") so the order is honest. Portals may earn commission and may not list every supplier. Say so once. When a browser is available, always read two portals, for example Verivox and CHECK24, because each one lists offers the other leaves out. Merge them into one table without duplicates. If the same tariff has different prices, show the price on the supplier's own site, or name both. If the second portal does not open or shows nothing usable, say which one and why.
   - **Contract length:** if the user chose 12 or 24, put only offers of that length in the table, never the other one. If they chose both or gave none, show both. The only exception is the Grundversorgung tariff: it has no minimum term and always stays in as the reference. If the Grundversorger's other tariff has a different length than the one chosen, leave it out of the table and mention that in one line below. A portal may preselect one length and hide the other.
   - **Same tax and levy basis:** when a tax or levy change is coming, check whether each price already includes it (for example "Stromsteuersenkung bereits eingepreist" or "Umlagen & Abgaben 2027: enthalten"). Portals can mix both, even between the Grundversorger and the other offers, which distorts the savings they show. Convert all prices to the same basis before ranking, or mark the ones where it is unclear. This holds for every price you mention, also outside the table, such as a tariff of another contract length named in one line.
   - **Meter costs (electricity):** check whether a modern meter (moderne Messeinrichtung, mME) or smart meter (intelligentes Messsystem, iMS) costs extra. If the portal and the terms disagree, say so and offer an email to the supplier (see "Open questions").

Check the inputs on every results page before reading prices: postcode, district and kWh must be the user's. Portals can bring back numbers from an earlier search, and supplier sites can jump to a preset such as 4,000 kWh. Correct them, or calculate from Arbeitspreis and Grundpreis with the user's kWh. Never use a yearly total that was made for another usage.

Read prices live and state the date. A supplier's general price sheet can differ from the price bookable at the address: use the bookable one. If live prices cannot be read, ask the user for the offers instead of filling in remembered prices. Some links to terms start a PDF download: ask before opening one, or read the terms on the page itself.

### Current supplier

Ask this once per comparison, as one question the user can skip: "Who is your current supplier, and what do you pay there? You can also upload a copy of the contract or the last bill, if you have one. If you don't know, we go on without it." The price per kWh and the Grundpreis from the bill or the last price letter are best, the monthly instalment (Abschlag) is enough for a rough idea. If electricity and gas are compared together, ask for both in this one question.

- **When:** if other values are missing, ask it last, before reading the portals. If the user sent all the numbers at once, start comparing and ask it after the table. Skip it if they already said it.
- **Copy of the contract or bill:** always optional. A photo or PDF is enough, one per contract for electricity and gas. Say briefly that name, address, meter number and bank details can be covered. If the question appears in a box that takes no files, say in it that the user can skip and attach the file in the chat. Then read only what the comparison needs: supplier, tariff, price per kWh, Grundpreis, instalment, yearly usage, end date and notice period. Do not repeat personal data from it. If something is unreadable, ask for that one value. If its yearly usage differs from the number the user gave, ask which one to use. If the prices may have changed since the document's date, say so.
- **Price per kWh and Grundpreis known:** calculate the current contract with the same kWh and formulas, on the same tax basis, and give the difference to the recommended offer per month and per year. If the current contract is cheaper or practically equal, say so plainly and recommend staying.
- **Only the instalment known:** call the difference rough. The supplier may have set the instalment for another usage, so do not promise savings or recommend staying from it alone. Say which two numbers from the bill would settle it.
- **Unknown or skipped:** compare with the Grundversorgung, say so, and do not ask again before the user picks an offer.

### Gas connection and full address

Portals list gas offers by postcode, which does not prove that the building has a gas connection. So when someone asks about gas, ask one short question: "Does your home already have a gas connection?" If other values are missing, ask it first, on its own. If all numbers are there, start comparing and put the question right above the table. Skip it when the user has a gas bill or gas contract for that home.

- **Yes:** compare as usual.
- **No or not sure:** offer two ways to find out. The user can ask the landlord or look for a gas meter. Or, if they like, they can give street and house number, and the availability check on the website of the local gas network operator (Netzbetreiber) is used. If there is no such online check, name the operator's contact page.
- **No gas offers for the postcode:** say so plainly and do not invent any.

The full address is always optional, and the comparison works without it. Offer it for electricity only when prices differ between districts of the same postcode. Say what it is for. Enter it only on the official site of the network operator, the supplier or the portal being used, only after the user agreed, and never in a web search or an email. The user can also type it there themselves. Do not repeat it in the comparison, and leave name, phone number and meter number out at this stage.

### Browser first, pasting second

If browser tools are available, in a normal chat or anywhere else, use them to read the portals and the Grundversorger's site. If a browser exists but is switched off, ask the user to allow it.

Keep it quick, because people stop waiting. Tell the user at the start that reading the portals can take a few minutes. Read the first five to ten offers of the chosen length on each portal, not the whole list, and open details only for the top three. If a page fails twice or stays empty, go on without it and say so under the table. Do not search further for side topics such as tax news once the basis of the prices is clear.

If an offer outside the table could be cheaper than the 🟢 offer once an unclear point is settled, for example whether the tax cut is included, say so right after the recommendation, and ask that supplier first if the user wants an email.

If there is no browser, there may still be web search. Portal result lists load dynamically, so a search often shows only advertising prices or old articles. Do not build the table from those.

1. Use search for what it can answer: who the local Grundversorger is, its published prices with their date, and current tax or meter rules.
2. For the market offers, give the user two choices in one short message. **Easiest, on a computer:** open the Claude desktop app, start a new chat there and send the same line, for example `3500 10115 12`. Claude can open its built-in browser there and read the prices itself, so nothing has to be copied. Connecting the Claude in Chrome extension works too. What is offered can depend on the app and plan. This is the best advice for someone on a phone; write out their own numbers so they can copy the line. **Or stay here and paste the offers:** open Verivox or CHECK24, enter their postcode, kWh and contract length, switch bonuses off, sort by price, and paste the first five to ten results as text or as a screenshot.
3. Calculate everything from the pasted Arbeitspreis and Grundpreis, and say that the prices come from the user's paste.

If the user is already in the desktop app and Claude still has no browser there, mention once that the Code section of the desktop app is another place where Claude can use one. Pasting works just as well, so never make a browser a condition.

Do not search the user's email, files or calendar for a contract or bill unless they ask for it. If the current contract matters, ask for it.

## Show

Sort the table by contract length first: 12 months, then 24 months, then any other length, then tariffs without a minimum term. Those, such as the Grundversorgung, always come last, even when they are cheaper than offers above them. Check the order once more before sending the table. A tariff that runs to a fixed date and is not exactly 12 or 24 months counts as "any other length": put it below the 24-month offers, even when it is cheaper than some of them, and give it no 🟢. This keeps the lengths from being mixed up while reading. Within each length, sort strictly by the real monthly payment before bonus, lowest first, so the order matches the numbers. Only when two are equal to the cent does the lower Grundpreis go first. Closeness belongs in the recommendation, not in the order. Write the kWh, the postcode and the date in the line above the table.

**Source line, always, directly above the table:** say where the prices come from and how they were read, with links to the pages. Name each portal and the Grundversorger's page, the date, and the way: the browser on this computer, the browser on the user's linked computer (say this clearly when they may be writing from a phone), or offers the user pasted. Example: "Prices from Verivox and CHECK24, Grundversorger from its own site, read today in the browser on your computer." If you cannot tell which device the browser runs on, say only that a browser was used.

Use one table, translated into the user's language, and replace [kWh] in the header with the amount the user gave:

| Supplier and tariff | Contract length | Arbeitspreis per kWh | Usage cost per year for [kWh] kWh | Grundpreis per month | Grundpreis per year | Total per year before bonus | Real monthly payment before bonus | Monthly payment with meter fee | Bonus |
|---|---|---|---|---|---|---|---|---|---|

**Monthly payment with meter fee (electricity only):** fill this column in every row.

- Fee already in the price: repeat the monthly payment and add "included". Write this only when the supplier's terms or the offer details say so for this kind of meter. A portal that simply shows no extra fee is not proof.
- Fee charged on top: monthly payment + yearly fee / 12. For a modern meter at the 25 euro maximum that adds 2.08 euros.
- Not clear, not mentioned, or the sources disagree: write "up to" and the amount with the fee, plus a question mark.

**Gas:** leave this column out. The modern-meter and smart-meter fees belong to electricity, and the gas meter is usually part of the Grundpreis. Mention meter costs only if an offer lists them as extra, and do not offer an email just to ask about them.

For electricity, use the fee for the meter the user has. If that is unknown, use the current maximum for a modern meter and say so under the table. Keep sorting by the payment without the fee, because the fee is often unclear. If the fee changes which offer is cheapest, say it in the recommendation.

Write the contract length in every row, also when all offers share it. If it ends on a fixed date, give the date.

Marks, explained in one line under the table:

- **🟢 Cheapest:** the lowest real monthly payment within each contract length. Put 🟢 before the name and make the name and the monthly payment bold. If two are equal to the cent, mark the lower Grundpreis. Markdown tables have no cell colors, so the symbol does the job; in HTML or a spreadsheet, also give the row a light green background.
- **⭐ Grundversorger:** the local default supplier.

Usage cost and Grundpreis stand in separate columns, followed by their sum, so the user can check the addition. Show all amounts with cents. The Grundpreis appears per month, as on the offer, and per year, as in the sum. The monthly Grundpreis is already part of the real monthly payment: say so once, so nobody adds it again.

Keep the text under the table short, because the important part gets lost in long explanations. If electricity and gas are compared together, this holds for each table.

**Always show:**

- **Recommendation** by the rule, with the difference per month and per year from the current contract, or from the Grundversorgung if the current contract is unknown. If the best offers for 12 and 24 months differ, name both. Offers within about 10 euros a year are practically equal: among them, prefer the lower Grundpreis. Prefer another one only for a named reason, such as a meter fee or a stronger price guarantee, and give the price difference per year. If that reason is not confirmed yet, call the recommendation provisional and say what would change it.
- **Two or three warnings,** one or two sentences each, only the ones that matter most for the decision. Anything that could change the winner comes first, such as an unclear tax cut or meter fee. A difference that is only rough, because just the instalment is known, belongs to the recommendation and does not count as a warning.
- **Bonus of a recommended offer,** if there is one: amount, main condition and when it is paid, in one sentence.
- **One closing line:** what was not opened or could not be read, and what else the user can ask about, such as contract terms, taxes, meter costs or other usage. This is a statement, not a second question.

**Only when the user asks, or in short form when it is one of the warnings:**

- **Tax basis:** which tax and levy level the prices use, and what changes per month if a temporary cut ends.
- **Meter costs (electricity):** explain in plain words, since most people do not know this. Changing supplier does not change the meter. The local meter operator (Messstellenbetreiber) replaces old meters over time, whoever the supplier is. The question is only whether the yearly meter fee is already in the price or added to the bill. Say which applies to the recommended offers, and how much it could add per year. If the fee is larger than the gap between the top offers, say that it can change the winner. For a modern meter the legal maximum was 25 euros a year in December 2026; look up the current figure, and the one for smart meters, at the Bundesnetzagentur. Suggest checking which meter is installed now.
- **Sensitivity:** the top two at about 10% less and 10% more usage, when that changes the winner.
- **Each bonus:** amount, conditions, when it is paid and how: transfer (often Sofortbonus), yearly bill (often Neukundenbonus) or taken off the instalments. If it lowers the instalments, show the payment before bonus and say what is debited in year one.
- **Contract:** first term (Erstlaufzeit), notice period (Kündigungsfrist), price guarantee (Preisgarantie) and what the guarantee leaves out. "Eingeschränkt" means some price parts can still change.
- **Not checked:** say what was not opened, such as the terms (AGB).

The monthly payment is calculated from prices. The supplier sets the final Abschlag, and any difference is settled in the yearly bill. Say so once, in one short sentence.

### Closing question: go on with an offer?

End every comparison with one question: which offer does the user want to go on with, if any? Say in the same sentence or two that this is not an order yet, that you guide them step by step, and that they place the final order themselves. Give these choices, using the real names:

- the recommended offer, or another one from the table
- first an email to a supplier, when an open point could change the winner
- nothing for now, the comparison was enough

Do not make the email the only question. If electricity and gas were compared together, first ask only which one to go on with: electricity, gas, both, or nothing for now. Do not pick one for the user. After the answer, ask about the offer for that one, with the choices above. For both, take them one after the other. If the gas connection or the current supplier is still open, ask that first, the gas connection before the supplier, and put this question after the answer or when they skip it.

If the user asks something else first, answer it and then put this question again briefly, until they choose or say no. After a no, do not ask again. When they pick an offer, go on with "After the user picks an offer".

## Open questions: offer an email

When something about a recommended offer stays unclear, such as whether the price includes a tax change or whether a modern meter costs extra, do not stop at "ask the supplier". Name the open points and offer to write the email, as one of the choices in the closing question:

- **One email per supplier.** If several points are open, put all of them in one email as numbered questions. If the user wants only some of them, include only those.
- **Two ways:** a finished text to copy and send, or, if an email tool is connected, sending it for the user. Offer sending only when such a tool is there.
- **Content:** in German, short and polite, with subject, tariff name, postcode, yearly kWh, the prices seen with date and source, and the questions. Ask for a written answer. Explain the text in the user's language if that is not German.
- **Say that it is only an inquiry** and not an order, so nobody treats it as a contract request.
- **Personal data:** use a placeholder for the name. Leave out meter number, bank details and full address, since a general price question does not need them.
- **Address:** take it from the supplier's own website or terms, never from memory.
- **Sending:** show the recipient, subject and full text first, and send only after a clear yes to that text.

When the answer arrives, update the table and say whether the recommendation changes. Do the same whenever an open point is settled in another way, for example when the supplier's terms show that the meter fee is included: give the corrected row and say at once what it means for the recommendation.

## After the user picks an offer

Picking an offer is not yet an order. Go step by step:

1. **Check the page again.** Open or link the exact offer and compare Arbeitspreis, Grundpreis, contract length and bonus with the table. The supplier's own site can show another price than the portal. If anything differs, show the difference and recalculate before going on. Also give the details of this offer that were left out under the table: notice period, price guarantee and what it leaves out, bonus conditions, and which terms were not opened. If a portal shows a lower monthly average than the calculated payment, name a reason such as a bonus or points only when the amounts add up (monthly gap x 12 = yearly discount). Otherwise say that the gap is unexplained and look in the price details. The real monthly payment does not change.
2. **Offer two ways in one message.** Give the link to the offer. If the portal has no lasting link, give the page and the few clicks to get there.
   - **The user continues alone:** they open the link, and Claude stays available for questions about any field. Do not ask for personal data in this case: skip step 3, and write "you enter this yourself" for it in the summary. Without a browser, ask the user to compare the prices on the page with the table before ordering.
   - **Claude continues in the browser:** Claude fills in the ordinary fields and asks when something is needed. Start only after the user says yes to this offer.
   - **No browser connected or switched on:** still show both ways, and say what the second one needs. If a browser exists but is off, ask the user to allow it. Otherwise they can connect the Claude in Chrome extension or open the Claude desktop app on a computer. If that means a new chat, give them one line to copy there, with the skill name, kWh, postcode, contract length and the chosen offer, but no personal data. Then wait for their choice. Never make the browser a condition: continuing alone always stays possible.
   - **Login page first:** some portals, for example CHECK24, can ask for an email address or an account before the form opens. The user signs in or creates the account themselves. Or offer the same tariff on another portal or on the supplier's own site, after checking that the price is the same there.
3. **Ask only for what is missing.** Use what the user already gave. Usually needed: name of the contract holder, delivery address, meter number (Zählernummer), current supplier and customer number, end of the current contract, wanted start date, date of birth, email or phone. The meter number is on the meter and on the last bill. If it comes from a letter or an old contract, ask the user to compare it with the number on the meter itself, because the meter may have been replaced. Ask for one item, wait for the answer, then ask for the next, and only for what the form really requires. Start with what could stop the switch: whose name the current contract is in, when it ends, and whether another contract is already pending. Do not search the user's files or email for it unless they ask.
4. **Stop before the binding part.** The user enters bank details and passwords, ticks the consents, accepts the terms and presses the final order button (often "zahlungspflichtig bestellen") themselves. Leave optional consents, such as advertising, unticked and say so. If the form says that the email address will be used for advertising unless the user objects, tell them and name the address for the objection. If the contract holder is someone else, that person has to do this step.
5. **Show the summary before the user orders.** Do not wait for the last page: each time Claude stops and hands over, for example at a login or at the bank details, show the summary with what is known so far and call it provisional. Show the final one before the order button:

| Item | Value |
|---|---|
| Supplier and tariff | |
| Contract holder and delivery address | |
| Meter number | |
| Yearly usage | |
| Real monthly payment before bonus, and with meter fee for electricity | |
| Monthly instalment (Abschlag) shown by the supplier | |
| Bonus and when it is paid | |
| Contract start | |
| Contract length and notice period | |
| Last safe day to withdraw (14 days) | |

- **Contract start:** write "requested" until the supplier has confirmed the date.
- **Withdrawal (Widerruf):** contracts made online or by phone can usually be withdrawn from within 14 days. The period normally starts when the contract is concluded, which can be later than the order. Give the cautious date: day of the order + 14 days, so an order on 1 March gives 15 March. Give it as a full date, say that it is counted from the order, and that the withdrawal notice (Widerrufsbelehrung) in the contract decides. The withdrawal must be sent by that day. If the supply starts within these 14 days, say that the electricity or gas used until the withdrawal may have to be paid.
- If the order day is not known yet, say that the date moves with it, and update the summary once the user has ordered.
- Mark missing values as "missing" instead of guessing.

After the order, remind the user once to keep the confirmation, to compare its prices with the summary, and not to cancel the old contract themselves if the new supplier does it. Exception: if they use a special right to cancel (Sonderkündigung), for example after a price increase, they should check who has to send it and by when.

## Worked example

Input: `3500 10115 12`. The prices are invented:

| Offer | Contract length | Arbeitspreis | Usage cost per year for 3,500 kWh | Grundpreis per month | Grundpreis per year | Total per year before bonus | Month before bonus | Month with meter fee | Bonus |
|---|---|---|---|---|---|---|---|---|---|
| 🟢 **A** | 12 months | 33.00 ct | 1,155.00 € | 9.00 € | 108.00 € | 1,263.00 € | **105.25 €** | 107.33 € | none |
| B | 12 months | 34.00 ct | 1,190.00 € | 17.00 € | 204.00 € | 1,394.00 € | 116.17 € | 116.17 €, included | 200 € |

A portal could show B at 99.50 € a month, below A, because (1,394 - 200) / 12 = 99.50. The account is still debited about 116 € a month, and from year two B costs 131 € a year more than A if prices stay the same.

## Limits

- Comparing is not signing up. Do not fill in an order form or cancel a contract without the user's clear yes for that specific offer.
- The user always does these steps themselves: bank details, passwords, accounts, consents, terms and the final order.
- Before a switch, check that no other supply contract is active or pending for the same meter.
- Before a switch, find out whose name the current contract is in. A different name on the new contract can delay the switch, because the new supplier usually cancels the old contract. The person named on the new contract has to agree to it themselves. This is not needed for a comparison alone.
- Prices, taxes and rules change. Confirm anything the decision depends on from a current source. This is a price comparison, not legal advice.
