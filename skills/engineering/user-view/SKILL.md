---
name: user-view
description: Goes through a screen as a first-time user, one item at a time, and reports what is too much, unclear, missing, wrong or broken. Use on a first mockup or prototype before the code, on a finished screen before it is shown for review, and when someone asks "do we need this?", "does this look good?" or "what is this?" about a UI.
---

# User view: go through the screen as the user

A user does not see a "form" or a "panel". They read one word, then one field, then one button, and at each they wonder something. Do the same. A screen can be correct, pass every test and still confuse the person using it.

## Rules

- **You are the user.** You did not build this and do not know how it works inside. That holds also when you built it. If a piece can only be defended by explaining the system, it is a finding.
- **One item at a time.** Never judge a group, a section or a row of fields in one go.
- **Remove before you explain.** A new hint or a better name is the second choice.
- **Report and propose. The user decides.** Change nothing until they say yes.
- **Fixes follow the same rules.** Go through what you changed again before you show it.

## Steps

### 1. Say who you are and why you came

- one line: who you are, what you want to get done, how you will know it worked
- three to six questions you need **this screen** to answer. Each is something you must decide or do here. "I might like to know" belongs on another screen
- the words you already know from this product

Write this before you study the screen. If nobody told you, state your guess.

Done when all three are written.

### 2. Live it: one real person, one bad day

A calm click-through forgives everything. Real people are busy, worried and interrupted. Imagine a company that uses this product, and be one employee there. Write a short story before you touch the screen:

- **Who:** a name, a job, and how long they have used the product
- **What went wrong today:** something real that sends them to this screen
- **The pressure:** a deadline, someone waiting, a small phone, a call in the middle
- **What a mistake costs them:** money, an angry customer, a lost evening

Follow this shape, with your own story for the screen in front of you:

> Maya runs the front desk at a small clinic, three weeks into the job. The doctor called in sick, and twelve patients booked for today must be moved before the first arrives in 20 minutes. The phone is ringing. A patient moved to the wrong day will not get their medicine.
>
> She opens the booking screen. "Reschedule" moves one patient at a time: twelve times over? *(losing patience)* Did the patient get a message? It does not say. *(afraid to go on)* The phone rings, she comes back, and the form is empty. *(gives up and uses paper)*

Then open the screen and do the job **as that person, in that hurry**, from where they would start. Read only what they would read. Watch what each action does: progress, success, failure, undo, and what is still there after an interruption.

Write down each moment where they would swear, stop, guess, ask a colleague or give up: what they were doing, what the screen did, and what they needed instead. Each of these is a finding. The story sets the pressure; the screen supplies the facts. Never report a problem you imagined but did not see.

Then ask once more as their manager: would I trust a new employee to do this alone on that day?

What you could not open or do is **not seen**; reading the code is not seeing.

Done when the story is written, you have reached the goal or know where that person gave up, and each bad moment is written down.

### 3. Go through the screen, item by item

Read top to bottom, left to right. Stop at **every** item: title, label, field, each choice inside a field, value, unit, each status or colour, each part of a picture, column, filter, button, link, hint and message. Open dropdowns, tooltips, collapsed parts and error states, and do the same inside them.

At each item, ask what a user silently asks:

| The user wonders | For example |
|---|---|
| What is this? | "Restocking fee": what fee, and when do I pay it? |
| Why do I need it here? | A sign-up form asks my birth date before I can look around |
| What do I put in it? | A bank account number: spaces or not, how many digits? |
| Have I seen this already? | A booking shows both dates and also "3 nights" |
| Do these agree? | The order says "Preparing" and the text message says "On the way" |
| What happens if I use it? | "Archive": is my email deleted or only moved? |
| Who sees it, what does it cost? | "Anyone with the link": can strangers download my file? |
| Why would I pick the other one? | Almost everyone wants the default, so why ask? |
| Did I not tell you this already? | A clinic asks my city after I picked the branch |
| What if it is empty or zero? | "Discount: 0.00" on every order |
| How do I go back? | Wrong appointment slot: can I change it without cancelling everything? |

Then ask one more, at every item: **what would I do differently if this were not here?** Nothing means it is **too much**, even when it is true and easy to understand. So does an item that answers no question from step 1 and that you do not need in order to act.

Write one line per item, in this table, with all its columns:

| Item | What I wondered | Does the screen answer it? | Same fact elsewhere | Without it, I would... | Finding or keep |
|---|---|---|---|---|---|

- One line means one thing on the screen. A name with a comma, "and", "+" or a count ("5 rows") is several items: split it.
- A dropdown or switch gets a line for itself and a line for each choice that means something different.
- The last column holds a finding number or "keep". An item you did not try is not checked yet: try it. If you cannot, write "not seen" and why.
- A long screen is not a reason to group. Give the last section the same care as the first.

Before you propose to remove an item, check it with every kind of data, user and setting. What looks useless in one case can be needed in another.

Done when every item has its own line, with every column filled.

### 4. Ask what is missing

Take your questions from step 1. Is each answered on the screen? Can you tell what the screen is about before the details, what changed since you last looked, and what to do when something is wrong?

Done when each question has an answer or a finding.

### 5. Use it the way real people do

Use real trouble, not only tidy data: each setting at its largest and smallest, nothing there yet, far too much, slow, failed, wrong input, double click, refresh halfway, no permission, a narrow window, keyboard only. Measure how much really fits in the space, also for what you propose. Read the screen again each time: is every sentence still true?

Fill this table, every row:

| Case | Checked, not seen or not possible | What happened |
|---|---|---|
| Largest and smallest value of each setting | | |
| Nothing there yet | | |
| Far too much, very long names | | |
| Slow or failed | | |
| Wrong input | | |
| Double click, refresh halfway, coming back later | | |
| No permission | | |
| Narrow window | | |
| Keyboard only | | |

Done when no row is empty.

### 6. Step back and compare

- **The whole screen:** things line up, spacing is even, nothing sits alone beside a large gap.
- **Your own screens together:** one thing has one name everywhere, and the same number agrees in every place.
- **The nearest screen of the same product:** same layout, order, words and statuses. If the product already has this window or set of tabs, copy it and list each difference.

For the nearest screen, name it and list every difference. If you cannot open one, write **not seen**; remembering it is not comparing.

Done when all three have a written result.

### 7. Report

Short plain sentences, worst first inside each part.

**The story**: who, what went wrong, and the moments they would have given up, in a few lines.

**Too much**: items to remove or merge. Put this first, so that broken things do not bury it.

**Broken, missing or confusing**

| # | What the user sees | Why it hurts | Level | Fix |
|---|---|---|---|---|

Levels: **Blocked** (cannot finish, or loses data), **Misled** (believes something untrue), **Slowed** (stops, guesses, extra steps), **Noise** (takes attention, answers nothing).

Then, in this order:

- **Keep**: looks extra but is needed, with what the user would do differently without it.
- **Compared with**: the result of step 6.
- **Hard cases**: the table from step 5.
- **Item list**: the table from step 3.
- **Not seen**: everything you could not check.

Before you send, read the item list once more: split any grouped line, and fill any empty cell.

Done when every part above is in the report.

## After a yes

- Remove it everywhere it shows: every screen, filter, hint, legend, email, empty text and translation, in the prototype and the real product. Search for it.
- Walk the same case again. A removal can leave a new gap.
