# Kestrel Keys: UI spec for the prototype (version 2)

What the prototype looks like, screen by screen. **UI only.** There is no backend, database, sign-in, real key or real Slack connection. Every screen uses fixed content, and buttons only move between screens or change what is shown.

- **Version 2 changes the look and adds a guide.** The first build worked, but it looked plain and didn't tell a new visitor what to press. The story, wording, names and dates stay the same.
- `look.html` shows the new look on six screens. **It is the reference for style: reuse its CSS, key drawing and tip code.** It is not the prototype, and only its tips work.
- `HANDOFF.md` decides how the process works. This file decides how it looks and what it says. If they disagree about a rule, `HANDOFF.md` wins.
- **The design is original.** Don't copy screens, layouts or branding from Oleria or any other product.

---

## 1. What the UI must do

**First, a stranger must always know what to press next.** Someone who has never heard of this project should finish both stories without help. Where this competes with looks, this wins.

**Second, each screen must show one part of the solution:**

| Part of the solution | Where the viewer sees it |
| --- | --- |
| Start small | The starter key is already ready while wider access is still being decided |
| Earn the rest | The day 10 question: "Still need it?" |
| Quick to ask | Three questions, with everything else filled in |
| One person decides | One named admin, never a chain of approvers |
| Not superficial | The admin sees what was asked against what the job needs, and what a leak would expose |
| Every key has an owner, a purpose and an end date | The same three facts appear on every key, in the same order |

---

## 2. The look

### The key drawing

**Every key is drawn as a key. Its length shows how long it lives. Its thickness shows how much it can do. The initials in its ring show who owns it.**

| Part | Rule |
| --- | --- |
| Ring | 40px circle with a 5px border in the level colour. The owner's initials are inside. |
| Shaft | Starts at the ring. Low 5px, Medium 13px, High 26px thick |
| Teeth | Two small teeth under the end of the shaft |
| Length | Four evenly spaced marks: Today, 14 days, 30 days, 6 months. Every label is centred on its mark. Say "Not to scale" once per screen |
| End date | In a small tinted label after the teeth. No mark may run through the text |
| Waiting | Ring and shaft are dashed outlines, with no fill and no teeth. The label says "Waiting", with no date |
| Turned off | The shaft shrinks to a short grey stub at today, `#5C667C` |
| Text | The level word and end date are always written, so nobody has to read the drawing |

**Movement:** when something changes, the key changes. It grows when Nadia keeps it, and gets thinner but longer when Chloe approves with less. 400ms, once.

### Ask in a sentence

The request is one sentence with three blanks, which are the three questions:

> I need a key for **[ the mobile app release script ]** to **[ publish releases ]** in **[ the code repository ]**.

Each blank has a pale blue fill and a thick underline, so it clearly can be changed.

### Colours

| Use | Colour |
| --- | --- |
| Page background | `#E6EBF4` |
| Cards | `#FFFFFF`, on a soft shadow, with no border |
| Inset area inside a card | `#F3F6FB` |
| Text, main buttons, guide panel | `#141B2E` |
| Main button on hover, chat list | `#222C46` |
| Quiet text | `#525E78` |
| Dividers | `#CFD7E6` |
| Input borders | `#76829C` |
| **Yellow, for the guide only** | `#FFD23F`, and `#FFF4C7` for the pale band |
| Sam, Chloe, Nadia (initials circles) | `#5A3E9B`, `#0F5E73`, `#9A2F62`, with white text |

Level colours are used only for meaning:

| Level | Text and key | Tint |
| --- | --- | --- |
| Low | `#1263A6` | `#DDEDFB` |
| Medium | `#944100` | `#FFE6CF` |
| High, declined | `#B0241B` | `#FDE1DE` |
| Turned off | `#5C667C` | `#E7EAF0` |

**The yellow rule:** yellow always means the prototype is talking to the visitor. The product itself never uses yellow. Statuses such as "Ready" and "Waiting for you" are white labels with a dark outline.

### Type

- **Titles, the sentence and card headings:** Bricolage Grotesque, 600 or 700.
- **Everything else:** IBM Plex Sans. Fallback for both: system sans-serif.
- **Sizes:** start title 46px, page title 27 to 30px, sentence 28px, card heading 19px, body 15px, small text 13px. Nothing smaller.
- Sentence case everywhere.

### Layout

- **Laptop:** the guide panel is on the left, 296px wide and always visible. The product fills the rest, with a 64px top bar.
- Product pages have a main column and a 312px side column, 1120px wide at most. The side column answers "what happens next?"
- At 1440 by 900, the main button of A2 and A5 is visible without scrolling.
- Cards have 16px corners and 24 to 28px padding. Main buttons are 46px tall.
- **Phone, below 900px:** the guide becomes a sticky yellow bar with "Do this next". Everything else stacks. Tips open at the bottom of the screen. Dates move below the keys.

### Avoid

- Rows of summary cards with counts, tables with filters, Pending/Approved/Denied tabs, relationship graphs, risk scores or dials
- Robot, sparkle, padlock or shield icons, stock illustrations and gradients
- Approve and decline buttons inside the chat message
- Dark green, cream and maroon together, the Manrope font, plant pictures, and Oleria's name or logo
- Slack's logo, and any string that looks like a real key
- Menu items or buttons that lead nowhere

---

## 3. The guide

The guide is a layer on top of the product. It has six parts.

### 3.1 Start screen

The first thing a visitor sees. No guide panel yet.

- **Title:** "Start with a small key. Earn the rest."
- **Text:** "Kestrel has about 600 API keys, and for most of them nobody knows the purpose or the owner. This prototype shows a new way to ask for a key, approve it and turn it off."
- **Two story cards,** each with the people, the question, a key drawing, what to look for, the number of steps and one button:

| | Story 1. Sam asks for too much | Story 2. Nadia earns a longer key |
| --- | --- | --- |
| Length | 7 steps, about 2 minutes | 4 steps, about 1 minute |
| Question | "An engineer wants admin rights on every repository. What should the admin do?" | "An analyst gets a small key in minutes. Ten days later, does it get to stay?" |
| Look for | "Sam can start work before anyone approves, and Chloe can approve with less." | "Nobody approves it, and it ends by itself unless Nadia keeps it." |
| Button | **Start with Sam** (yellow ring) | **Start with Nadia** |

- **Three short notes below:** "Follow the yellow", "Read the key", "Try every ending". The words are in `look.html`.

### 3.2 Guide panel

On every story screen, from top to bottom:

1. "Prototype guide" and the story name
2. **You are playing:** initials, name and role
3. **Do this next:** a yellow card with one instruction and one or two short sentences. If the target is on the page, its button says "Show me the button", which scrolls to it and moves focus there. If the step changes person or time, the button does it directly.
4. The numbered steps. The current one is yellow. Finished steps are buttons that go back to that screen.
5. **Hide tips / Show tips**
6. **Endings seen: 0 of 5.** The five are Chloe's three answers and Nadia's two.
7. **Restart** (this story) and **All stories** (the start screen)

This panel replaces the thin prototype bar and its "Viewing as" switch.

### 3.3 The next button

The button to press next has a yellow ring with a dark outline and a slow pulse. A small yellow label beside it says "Press this next". Only one button on a screen has the ring.

### 3.4 Info icons and tips

Small yellow "i" icons sit on the important parts of each screen. Pressing one opens a yellow box that points at that part. Each box has:

1. "Tip 1 of 4"
2. The **feature name**
3. **What to press or fill in, and what it does.** If there is nothing to press, say so.
4. **Problem it fixes:** which Kestrel problem this solves
5. **Hide all tips** and **Next tip**. The last one says **Got it** and moves focus to the next button.

**Rules**

- The first tip opens by itself the first time a screen is shown. After that, tips open only when pressed.
- The part being explained gets a yellow outline.
- The box sits beside its target, never on top of it. If neither side fits, it goes above or below. On a phone it sits at the bottom, and the page scrolls so the start of its target stays visible above it. If the target is at the very end of the page, the tip moves to the top instead.
- The page still works while a tip is open. A tip never blocks the main button.
- Escape closes the tip and returns focus to its icon.
- **Hide tips** removes every icon, box and "Press this next" label. The panel and the yellow ring stay, so it is still easy to present on a call. The choice lasts until the page is reloaded.
- Opening the page with `?tips=off` starts with tips hidden.

### 3.5 Yellow band

When a story needs a change of person or time, a pale yellow band with a dashed border sits below the page content. It says what has happened and has the button, so nobody has to find it in the panel.

| Screen | Band text | Button |
| --- | --- | --- |
| A3 | "Prototype: Sam's part is done for now. Switch to Chloe Martin, who has just received this request." | Continue as Chloe |
| A5, after the decision | "Prototype: Chloe has decided. Switch back to Sam to see the answer." | Continue as Sam |
| B2 | "Prototype: nothing else happens until day 10. Skip ahead to see the question Nadia gets on 2 January." | Skip to day 10 |

### 3.6 Finish panel

Shown below the content on A7, B4, and A6 after a decline. It turns the story into the solution.

**Title:** "You've finished Sam's story" or "You've finished Nadia's story"

**"How this solves Kestrel's problem":**

| Kestrel's problem | What you just saw |
| --- | --- |
| Nobody knows what most keys are for | Three questions, answered before the key exists |
| Nobody is responsible for them | Every key carries its owner's name |
| The last IT process took 5 days | A starter key in minutes, and one person for anything more |
| Keys can do more than they need | "Approve with less" |
| Keys work until someone turns them off | Every key has an end date |
| It took three days to trace a leaked key | One page shows what a key can do and who can turn it off |

Highlight the rows this story showed. Rows for Sam's story: all six. Rows for Nadia's story: 1, 2, 3 and 5.

**Buttons:** "Try another answer from Chloe" (returns to A5 with nothing decided), or for Nadia "Try the other answer" (returns to B3). Then "Go to Nadia's story" or "Go to Sam's story". The yellow ring goes on an ending the visitor hasn't seen. After all five: "You've seen all 5 endings."

### 3.7 What the guide says on each screen

| Screen | Do this next | Supporting text |
| --- | --- | --- |
| A1 | Press "Request a key" | Sam needs a key for a script that publishes the mobile app. It starts in chat, where people already work. |
| A2 | Press "Send request" | It is filled in for you. Compare the three keys first: more power means a shorter life. You can change any blank. |
| A3 | Switch to Chloe | Sam already has a small key and can start. The dashed key is still waiting for Chloe Martin. |
| A4 | Press "Review request" | You are now the tool admin. Chloe is the only person who has to decide. |
| A5 | Choose an answer, then press the button | All three answers work. "Approve with less" is picked for you. You can come back and try the others. |
| A5, decided | Switch back to Sam | The decision is made. See what Sam is told. |
| A6, approved | Press "View key" | Sam gets the answer first, then the reason. |
| A6, declined | Try another answer from Chloe | Sam still has the starter key, and knows what to try instead. |
| A7 | Try "Turn off this key" | It ends the key safely. Or try another answer from Chloe. |
| B1 | Press "Get starter key" | You are now Nadia, a sales analyst. This request is small, so nobody has to approve it. |
| B2 | Skip ahead to 2 January | Nadia uses the key for 10 days. Then the system asks if it is still needed. |
| B3 | Choose "Keep for 6 months" or "Turn it off" | Both work. Point at "Keep" to preview the longer key. |
| B4 | Try the other answer | You have seen how a key earns its place, or ends. |

**Step names:** Story 1: Sam needs a key, Ask for a key, See what Sam has now, Chloe gets the request, Chloe decides, Sam gets the answer, Look at the key. Story 2: Ask for a key, Get it in minutes, Day 10: still need it?, See the result.

### 3.8 The tips

Tips for A1, A2, A3, A5 and B2 are written in `look.html`. Use them word for word, with these for the rest:

| Screen | Points at | Feature name | What to do and what it does | Problem it fixes |
| --- | --- | --- | --- | --- |
| A4 | Review request | One person decides | Press "Review request" to see the details. There is no approve button here, so nobody approves without looking. | A quick yes in chat is how keys end up with too much access. |
| A6 | The message | The answer, with the reason | Nothing to fill in. The first line gives the answer, and Chloe's note explains it. | Sam knows what to do next without chasing anyone. |
| A7 | Key facts | Everything about one key | Read who owns it, what it is for and when it ends. | It took Kestrel three days to find this out after a key was published. |
| A7 | Turn off this key | Turn it off, safely | Press it to end the key. You see what will stop working before you confirm. | Keys used to work until somebody remembered them. |
| B1 | The sentence | Three questions | It is filled in. Press a blank to change it. | For most of the 600 keys, nobody knew the purpose. |
| B1 | A similar key exists | No accidental copies | Choose whether this is the same job. Leave "different job" selected for this story. | The 30 sample keys include 2 pairs that do the same job. |
| B1 | Get starter key | No approval needed | Press it. The key can only read totals, so a rule approves it. | Three security people can't review every request. |
| B3 | The question | Earn the rest | Say what would break without the key, then choose. Keeping it needs a real answer from its owner. | Keys used to stay forever because nobody asked. |
| B3 | Key with ten dots | Proof that it is used | Nothing to press. Each dot is a day the key was used. | 8 of the 30 sample keys had not been used for more than 6 months. |
| B4 | The key | It earned a longer life | Nothing to press. If kept, the key grows to 6 months. If not, it stops now. | Every key now has an end date and an owner who chose it. |

---

## 4. Shared product pieces

**Top bar.** 64px, white. Left: a small key mark and "Kestrel Keys". Right: the person's initials, name and role. No other menu items.

**Page heading.** A dark 44px tile with a simple tool icon (code brackets for the code repository, bars for the CRM), then the title and one line of details.

**Side column.** A card with a vertical timeline. Filled dots are done, outlined dots are still to come. A2 shows what will happen after sending. A3 and B2 show what has happened and what is next.

**Key facts.** The same three lines on every key, always in this order:

```
Owner     Sam Whitaker
Purpose   Publishes the mobile app release
Ends      6 January 2027, unless kept
```

**Chat window.** Dark list on the left (`#222C46`) with channels and apps, for display only. Messages on the right with initials circles, names and times. "Kestrel Keys" has an "App" label and its message sits in a panel with a thick dark left edge. Don't copy Slack's logo or exact colours.

**Every button** has hover, keyboard focus and pressed states. A button never does nothing.

In the sketches below, `━━` is Low, `▬▬` is Medium, `██` is High and `░░` is waiting. The sketches fix the content and order. `look.html` fixes the style, and its wording wins where a sketch differs.

---

## 5. Story A: the broad request (R-2)

Sam Whitaker, platform engineer, asks for admin rights on every repository. Chloe Martin approves less. This one story covers both moments the assignment requires.

Screens: `A1 Start → A2 Request → A3 Sent → A4 Chloe's message → A5 Decision → A6 Outcome → A7 Key page`

### A1. Start, in chat

```
┌───────────────┬──────────────────────────────────────────────┐
│ Kestrel       │ Kestrel Keys  App                      09:58 │
│               │                                              │
│ # deploys     │ Need a key for a script, dashboard or bot?   │
│ # platform    │ Answer three questions. Basic access is      │
│               │ ready in minutes, with no approval.          │
│ Kestrel Keys ●│                                              │
│               │ [ Request a key ]                            │
└───────────────┴──────────────────────────────────────────────┘
```

Style: `look.html#a1`. Before this message, show Sam writing at 09:57: "I need a key for the mobile app release script." The app message has the heading "Tell me about the job and I'll sort out the key" and a starter key drawing.

"Request a key" opens A2.

### A2. The request sentence

The most important requester screen. The sentence asks. The lines below it answer "what happens if I send this?" and redraw as Sam chooses.

```
┌──────────────────────────────────────────────────────────────────┐
│ I need a key for [ the mobile app release script ]               │
│ to [ publish releases ▾ ] in [ the code repository ▾ ].          │
│                                                                  │
│ Owner: Sam Whitaker · Manager: Arjun Mehta    Filled in for you  │
│                                                                  │
│ HOW MUCH ACCESS?                                                 │
│                          Today    14 days    30 days    6 months │
│ ○ Starter                ●━━━━━━━━┫                              │
│   Test repository only   Low · ready in minutes                  │
│                                                                  │
│ ○ Write to one repository ●▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬┫       │
│   Usually enough for this job                                    │
│                          Medium · Chloe Martin, 4 working hours  │
│                                                                  │
│ ● Admin rights on every  ●██████████████████┫                    │
│   repository             High · Chloe Martin, 1 working day      │
│                                                                  │
│ Why isn't the starter key enough?                                │
│ [ The script failed once with a permission error               ] │
│                                                                  │
│ You'll get a starter key in minutes. Chloe Martin decides the    │
│ rest by 10:00 tomorrow, and security is told.                    │
│                                                                  │
│ [ Send request ]                                                 │
└──────────────────────────────────────────────────────────────────┘
```

**Content**

- Everything arrives filled in, so the viewer can go straight to "Send request".
- Each blank looks like underlined text in the sentence. A click or Enter opens it for editing.
- **Job choices:** publish releases, post alerts, read data for a dashboard, read data for a report, open tickets, fix an outage, something else.
- Leave out the optional detail line. The sentence already says it.
- The three access choices are radio buttons. Each has its own key drawing, so the trade between power and time is visible before Sam chooses.
- The reason question appears only for Medium or High.
- **Side column,** from top to bottom: "When you send this" (timeline), "Filled in for you" (owner and manager), "A similar key exists". Style: `look.html#a2`.
- The timeline replaces the sentence above the button. It carries the same facts and changes with the choice:

| Choice | What the timeline must say |
| --- | --- |
| Starter | "You'll get a starter key in minutes. Nobody needs to approve it." |
| Write to one repository | "You'll get a starter key in minutes. Chloe Martin decides the rest within 4 working hours." |
| Admin rights | "You'll get a starter key in minutes. Chloe Martin decides the rest by 10:00 tomorrow, and security is told." |

**Similar key notice,** in the side column:

> **A similar key exists.** K-007 publishes each release from the release pipeline. It has no current owner, so there is nobody to ask about sharing it. You can carry on.

This story continues with admin rights. If another choice is selected, replace the send button with a small prototype note: "This story follows the admin rights request", and a link, "Choose admin rights".

**If a blank is empty:** "Add the name of the script, dashboard or bot", in High red below the sentence, with a red underline on the blank.

### A3. Request sent

Two lines, one drawn solid and one only outlined. The solid one is the point: Sam can already start.

```
Your starter key is ready. Wider access is with Chloe.
Request R-2 · Sent today at 10:00

                      Today    14 days    30 days    6 months
Starter key           ●━━━━━━━━┫
Ready                 Low · test repository only
                      Ends 6 January 2027, unless kept
                      Delivered securely

Admin rights          ●░░░░░░░░░░░░░░░░░░┫
Waiting               High · every repository
                      Chloe Martin decides by 10:00 tomorrow, 24 December
                      You'll get the answer in Slack

Owner     Sam Whitaker
Purpose   Publishes the mobile app release
```

Style: `look.html#a3`. The side column is "Your request". The yellow band below has **Continue as Chloe**.

### A4. Chloe's message, in chat

```
Kestrel Keys  App                                        10:00

Sam Whitaker is requesting admin rights on every repository
High · Decide by 10:00 tomorrow · Security has been told

For      Release script for the mobile app
Reason   "The script failed once with a permission error"

[ Review request ]
```

One button only. Below it, in quiet text: "Sam already has a starter key, so work isn't fully blocked."

### A5. The decision page

The most important screen in the prototype. Style: `look.html#a5`, with the decision in the side column. Chloe should understand the choice in ten seconds. The two lines sit one above the other on the same scale, so the trade is visible at once: thick and short, or thinner and long.

```
┌────────────────────────────────────────────────────────────────────┐
│ Sam Whitaker is requesting admin rights on every repository        │
│ R-2 · Platform engineer · Decide by 10:00, 24 December             │
│                                                                    │
│                       Today    14 days    30 days    6 months      │
│ WHAT SAM ASKED FOR    ●██████████████████┫                         │
│ Admin rights, every   High · until 22 January 2027                 │
│ repository            If it leaked: every repository could be      │
│                       changed or deleted                           │
│                                                                    │
│ WHAT THIS JOB         ●▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬┫              │
│ USUALLY NEEDS         Medium · until 23 June 2027                  │
│ Write, mobile app     If it leaked: one repository could be        │
│ repository            changed                                      │
│                                                                    │
│ Reason        "The script failed once with a permission error"     │
│ Used by       Release script for the mobile app                    │
│ Similar key   K-007 publishes each release. It has admin rights    │
│               and no owner.                                        │
│ Right now     Sam has a starter key for the test repository        │
│ Security      Told at 10:00. They can pause this key, but they     │
│               are not a second approver.                           │
│                                                                    │
│ YOUR DECISION                                                      │
│ ● Approve with less     Write to the mobile app repository         │
│ ○ Approve as asked      Admin rights on every repository           │
│ ○ Decline               Sam keeps the starter key until it ends    │
│                                                                    │
│ Note to Sam                                                        │
│ [ This covers the release. The script doesn't need admin rights. ] │
│                                                                    │
│ [ Approve with less ]                                              │
└────────────────────────────────────────────────────────────────────┘
```

**Details**

- The line for the selected decision is solid. The other fades to 35%, but its text stays fully readable. For Decline, both fade and the thin starter line appears below them.
- "Approve with less" is selected at the start, with the word "Suggested" beside it.
- The main button repeats the choice: "Approve with less", "Approve admin rights" or "Decline request".
- **Approve as asked** shows a line above the button: "This key can change or delete every repository. It ends after 30 days and needs a fresh decision."
- **Decline** changes the note label to "Reason, and what to try instead" and makes it required. If it is empty: "Tell Sam why, so the next request can be right."
- No confirmation dialog. The page already shows the result before Chloe clicks.

**After the click,** the decision area becomes one line: "Approved with less at 13:00. Sam has been told." The yellow band shows **Continue as Sam**.

### A6. Outcome, back with Sam

A chat message. Its first line gives the answer. All three versions must be built.

**Approved with less**

```
Your key is ready, with less access than you asked for
Write to the mobile app repository · Medium

●▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬┫ 23 June 2027

Owner     Sam Whitaker
Purpose   Publishes the mobile app release
Ends      23 June 2027. We'll ask you 14 and 3 days before.

Chloe: "This covers the release. The script doesn't need admin rights."

[ View key ]     Not enough? Ask for more
```

**Approved as asked**

```
Your key is ready
Admin rights on every repository · High

●██████████████████┫ 22 January 2027

Owner     Sam Whitaker
Purpose   Publishes the mobile app release
Ends      22 January 2027. Chloe must decide again to extend it.

Security has been told and can pause this key.

[ View key ]
```

**Declined**

```
Your request for wider access was declined
Chloe: "[the reason Chloe wrote]"

Your starter key still works.
●━━━━━━━━┫ 6 January 2027

[ Change my request ]
```

- "View key" opens A7.
- "Ask for more" and "Change my request" go back to A2.

### A7. The key page

The end of the story. It answers, on one page, what took Kestrel three days to find out.

```
Release script for the mobile app                      Active

●▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬┫ 23 June 2027

Owner          Sam Whitaker
Purpose        Publishes the mobile app release
Ends           23 June 2027

Can do         Write to the mobile app repository (Medium)
Can turn off   Sam Whitaker, Chloe Martin, or security
Approved by    Chloe Martin, 23 December 2026

─────────────────────────────────────────────────────────────
[ Turn off this key ]     Report a leak
```

- If Chloe approved as asked, show admin rights, High, and 22 January 2027 instead.
- "Turn off this key" is an outlined red button. It opens a dialog: "Turn off this key? The release script for the mobile app will stop working." Buttons: **Turn off** and **Keep it on**.
- "Report a leak" opens a dialog: "Report a leak? The key is turned off at once, and Chloe and security are told." Buttons: **Turn off and report** and **Cancel**.
- The finish panel (3.6) sits below the key.
- After either one, the line shrinks back to today and turns grey, the status becomes "Turned off", and the buttons disappear.

---

## 6. Story B: the routine request (R-1)

Nadia Haddad, sales analyst, needs sales totals for a dashboard. Nobody approves it. This story shows "earn the rest".

Screens: `B1 Request → B2 Ready → B3 Day 10 → B4 Result`

### B1. The request sentence

The same layout as A2, filled in as:

> I need a key for **[ the regional sales dashboard ]** to **[ read data for a dashboard ]** in **[ the CRM ]**.

- **Access:** only the starter line is shown: read sales totals by region, Low, ends in 14 days unless kept
- **Owner:** Nadia Haddad. **Manager:** Priya Nair
- **Sentence above the button:** "You'll get a starter key in minutes. Nobody needs to approve it. It can't see customer records."

Similar key notice, with two choices, in the main column above the access line:

> **A similar key exists**
> K-003 shows sales numbers to the sales team. Owner: Priya Nair.
> ○ It's the same job. Ask Priya to share it
> ● It's a different job. I need my own key

If "same job" is selected, show the prototype note: "This story follows a different job", with a link back.

Button: **Get starter key**, not "Send request", because nobody has to answer.

### B2. Ready

```
Your starter key is ready
It took 3 minutes. Nobody had to approve it.

●━━━━━━━━┫ 6 January 2027
Read sales totals by region · Low
Delivered securely.

Owner     Nadia Haddad
Purpose   Feeds the regional sales dashboard
Ends      6 January 2027, unless kept

On 2 January we'll ask if you still need it.
```

Style: `look.html#b2`. The side column is "This key's life". The yellow band below has **Skip to day 10**.

### B3. Day 10, in chat

```
Kestrel Keys  App                                2 January 2027

Still need your key for the regional sales dashboard?
It was used on each of the last 10 days. It stops working on
6 January unless you keep it.

What would break without it?
[ Regional leads lose their weekly numbers            ]

[ Keep for 6 months ]   [ Turn it off ]
```

- Show the key drawing above the buttons, with ten small dots along it, one for each day used, labelled "Used on 10 of 10 days".
- Pointing at or focusing "Keep for 6 months" previews the longer line as an outline.
- "Keep for 6 months" is the main button. "Turn it off" is outlined.

### B4. Result

- **Kept:** the line grows from 6 January to 2 July. This is the moment the whole idea is about, so give it space. "Kept until 2 July 2027. We'll ask you 14 and 3 days before." Show the three key facts below.
- **Turned off:** the line shrinks back to today and turns grey. "Turned off. The regional sales dashboard can no longer read sales totals."

End with the finish panel (3.6).

---

## 7. Words

- Use: key, starter key, access, owner, ends, turn off, keep.
- Avoid: credential, token, scope, provision, revoke, entitlement, least privilege, NHI.
- Name people. "Chloe Martin decides", not "Pending approver action".
- Give exact dates and times, never "soon".
- Say what happens, without praise. No "Awesome!" and no exclamation marks.
- An error says what to do next.

## 8. Easy to use for everyone

- Text contrast is at least 4.5 to 1. Input borders and focus outlines are at least 3 to 1.
- Everything works with the keyboard, in reading order, with a visible focus outline.
- Real labels on every field. Radio groups use a fieldset and legend.
- The "When you send this" timeline announces its changes to screen readers.
- Info icons are real buttons, named "What is this?" plus the feature name. Their pressable area is at least 40px.
- Each key drawing has a text version for screen readers, such as "Medium access until 23 June 2027".
- A level or status is always written as a word, never shown by colour alone.
- Works at 375px wide with no sideways scrolling.
- The only movement is the key changing, the pulse on the next button and a short fade between screens. Turn all of it off if the person prefers reduced motion.

## 9. Fixed content

Use these exactly. They come from the mock data, with dates worked out from 23 December 2026.

| Item | Value |
| --- | --- |
| Request sent (Story A) | 23 December 2026, 10:00 |
| Chloe's deadline | 24 December 2026, 10:00 |
| Chloe decides | 23 December 2026, 13:00 |
| Starter key ends | 6 January 2027 |
| Day 10 question | 2 January 2027 |
| "Approve with less" ends | 23 June 2027 |
| "Approve as asked" ends | 22 January 2027 |
| Nadia's kept key ends | 2 July 2027 |

People: Sam Whitaker (platform engineer), Chloe Martin (tool admin, code repository), Arjun Mehta (Sam's manager), Nadia Haddad (sales analyst), Priya Nair (Nadia's manager, owner of K-003).

## 10. Not in this prototype

- Backend, sign-in, saved data, or a real Slack connection
- Stories for the duplicate (R-3) and urgent (R-4) requests, which are explained in the brief
- Dashboards, tables, reports, settings, or a list of all 600 keys
- Dark mode

## 11. Done when

**A stranger can use it**

- [ ] The page opens on the start screen, which says what this is and offers two stories
- [ ] Every story screen has one "Do this next" instruction, and exactly one button with the yellow ring
- [ ] Every story screen has at least one info icon, and every tip says what to do and which problem it fixes
- [ ] At 1440 and 1280px wide, no tip covers the part it points at. At 375px, the start of that part stays visible. No tip runs off the screen
- [ ] Both stories can be finished with tips on and with tips hidden
- [ ] "Endings seen" reaches 5 of 5
- [ ] The finish panel links each Kestrel problem to what was shown

**The stories still work**

- [ ] Story 1 runs from start to finish for all three of Chloe's decisions
- [ ] Story 2 runs from start to finish for both "Keep" and "Turn it off"
- [ ] The starter key shows as ready while wider access is still waiting
- [ ] The request shows who decides and when, before anything is sent
- [ ] Chloe's page shows what was asked and what the job needs on the same scale
- [ ] Every key shows its owner, purpose and end date
- [ ] Names, dates and levels match section 9
- [ ] No part of any key appears anywhere
- [ ] No button leads nowhere, and Restart works from every screen

**It looks like `look.html`**

- [ ] Start, A1, A2, A3, A5 and B2 match it side by side, and the other screens use the same pieces
- [ ] Yellow appears only in the guide
- [ ] Nothing from the "Avoid" list appears

## Good practice behind the wording

The layout, the key drawing and the yellow guide are original to this project. The wording rules, such as naming permissions as jobs, exact end dates and giving a reason for a decline, follow common practice:

- [GitHub: managing token requests](https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/managing-requests-for-personal-access-tokens-in-your-organization)
- [SaaS UI: API key patterns](https://www.saasui.design/blog/saas-api-keys-tokens-ux-patterns)
- [AppMaster: API key wording and permissions](https://appmaster.io/blog/api-key-rotation-scoping-ux)
- [W3C: accessibility quick reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [Okta: redesigned approver page](https://support.okta.com/help/s/article/redesigned-approver-experience-for-access-requests)
- [Infisical: access requests](https://infisical.com/docs/documentation/platform/access-controls/access-requests)
- [Apono: requesting access](https://docs.apono.io/docs/access-requests-and-approvals/web-portal/requesting-access-with-web-portal)
- [Navattic: interactive demo practices](https://www.navattic.com/blog/best-practices-building-interactive-demos)
