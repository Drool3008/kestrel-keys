# Kestrel API key process: full handoff

Everything decided so far for the Oleria Product Intern Assignment, written so that Claude Code can build the clickable prototype from this file alone.

- **Date:** 23 December 2026
- **Main idea:** start small, earn the rest
- **Done:** design, assumptions, mock data
- **Not done:** clickable prototype, 2-page brief
- **Approved by Dhawal:** the "Who decides" rules (section 5.2). The rest was built on Dhawal's direction, but has not been confirmed point by point.

## How to use this file in Claude Code

1. Put this file in an empty project folder as `HANDOFF.md`.
2. Put `UI.md` and `look.html` in the same folder. `UI.md` describes every screen and the guide. `look.html` shows the style.
3. Start with this prompt:

> Read HANDOFF.md for the rules, UI.md for the screens and look.html for the style. Build the prototype as one HTML file, index.html. UI only, no backend.

Rules for whoever builds it:

- Use the names, numbers and rules in this file. Don't invent new ones. If something is missing, ask.
- Section 5 is the source of truth for how the process behaves.
- It should look well made, but clear decisions come before visual polish. Oleria does not grade polish.
- The look is original. Don't copy screens, layouts or branding from Oleria or any other product.
- No real keys, sign-in, backend or outside services. Everything is simulated in the page.

---

## 1. The assignment

Design the process for getting a new API key at Kestrel, a fictional software company: from "I need a key" to the key working, and from there to the key being turned off when it is no longer needed.

**To send to Oleria**

1. A brief of 2 pages or less, as a PDF.
2. A link to a clickable prototype that works without signing in, or a walkthrough video of 3 minutes or less.

A 30-minute call follows, where Dhawal explains the reasoning.

**Limits**

- 5 days from receiving it. The exact deadline is in the original email.
- 8 to 10 hours of work expected.
- AI tools are allowed, but the brief must say where they were used.
- It is an individual assignment. Don't share it or the answers with other candidates.

**In scope:** asking for a key, deciding on it, turning it off, and the decisions each person makes.

**Out of scope:** how keys are created, stored or rotated technically. Assume an approved key reaches the requester securely.

**How it is graded**

| What Oleria looks at | What good looks like |
| --- | --- |
| Understanding the problem | Finds the real problem behind the CTO's decision and shows it with numbers from the mock data |
| Judgment | Clear choices about what to build first and what to leave out, with reasons |
| The design | Works for the requester and the person who decides, including the hard cases |
| Measuring success | The numbers would show if the process is failing, not only that people use it |
| Clarity | The brief is easy to follow and the reasoning can be explained on the call |

Visual polish and security knowledge are not graded.

**Terms.** A "key" here means an API key, a token, or an account made just for an integration. It keeps working with nobody signed in, can do everything its permissions allow, and works for anyone who gets hold of it.

---

## 2. The problem

### Facts from the assignment

- Kestrel has 500 employees. Engineers and analysts connect tools all the time.
- Anyone with admin rights in a tool creates keys, and nobody else is told.
- About 40 new keys are created every month.
- Security found about 600 keys. For most, nobody knew the purpose or who was responsible.
- Some were created by people who have left.
- An engineer accidentally published a key. It took three days to find out what it could access and who could turn it off.
- From next quarter, the CTO wants every new key to go through a request.
- Engineers are unhappy. The last IT process took 5 days, and anyone can still make a personal key in two minutes.

### The real problem

**Kestrel's problem is not missing approval. Its keys have no owner, no recorded purpose and no end date.** The CTO's rule only helps if each request captures those three things, quickly enough that people don't go around it.

### Numbers from the mock data

| Count | Number |
| --- | --- |
| Keys in the sample | 30 |
| Nobody knows why it exists | 18 |
| No current owner | 21 |
| Creator has left | 9 |
| Unused for more than 6 months (over 183 days) | 8 |
| Keys with a known purpose | 12 |
| Known purpose, but more access than needed | 6 |
| Something important depends on it | 5 |
| Important, and the creator has left | 3 |
| Pairs doing the same job | 2 |
| High access today | 8 |
| High access with no owner | 5 |

These describe a made-up sample of 30 keys. Don't present them as facts about all 600.

---

## 3. The people

| Person | What they need | Their part |
| --- | --- | --- |
| Requester (engineer or analyst) | A working key fast, and a clear answer | Answers three questions, then owns the key: keeps it or ends it |
| Tool admin (one or two per tool) | Enough detail to decide quickly, and few interruptions | Decides Medium and High requests, and can turn keys off |
| Manager | No approval queue, and no surprises when someone leaves | Doesn't approve. Names a new owner when someone leaves |
| Security (3 people) | To know what keys exist without reviewing each request | Sets the rules, sees every key, gets High alerts, checks 10 instant approvals a month |
| IT | Fewer access tickets and a clear process | Runs the process, and covers Medium requests when a tool's admins don't answer |

---

## 4. The idea: start small, earn the rest

Most processes ask "may this person have a key?" before anyone knows how it will be used. This one gives a safe starter key in minutes, then asks "should this key stay?" once it has been used.

Dhawal set three conditions, and the idea answers each:

| Condition | How the idea meets it |
| --- | --- |
| Different from what they do now | The main decision moves from before the key exists to after it has been used |
| Feasible | Uses simple rules, a form and reminders, starting with three tools |
| A short approval chain without weak security | One tool admin at most in the normal path. Safety comes from limits on the key, not from more approvers |

"They" was read as Oleria's current product. Oleria's public pages already describe approval rules, short-term access, automatic owners and expiry reminders. They don't describe a starter key that stays only if it is used. The product may do more than its pages say, so **the brief should not claim that Oleria lacks this.**

---

## 5. How the process works

### 5.1 What the requester is asked

1. **What is the job?** Picked from a short list, plus one line of detail.
2. **Which tool?**
3. **What will use the key?** The name of the script, dashboard or bot.

Asking for more than a starter key adds one question: **why isn't the starter key enough?**

- Owner, team and manager are filled in automatically.
- The form shows the route and expected time before the person submits.
- End date and what would break are asked later, when someone wants to keep the key.
- The form is a short web page opened from Slack. The answer arrives in Slack.

### 5.2 Who decides (approved)

| Level | What the key can do | Who decides | Target | Longest life |
| --- | --- | --- | --- | --- |
| **Low** | Read data that isn't confidential, or post to one internal place | A rule | 5 minutes | 14 days, then 6 months if kept |
| **Medium** | Read customer or confidential data, change things in one limited area, or post where customers can see it | One tool admin | 4 working hours | 6 months |
| **High** | Delete, admin rights, or changes across a whole tool | One tool admin, with security alerted | 1 working day | 30 days, then a fresh decision |

- The highest answer wins. The level depends on what the key can really do, not only on what was asked.
- The admin has three choices: **approve, approve with less, or decline with a reason.**
- Nobody approves their own request.
- For High, security is told at once and can pause the key, but isn't a second approver.
- Source code counts as confidential. A starter key never reads a private repository.
- If neither admin answers in the target time, IT covers Medium (its approvals last 7 days) and security covers High. The same applies when the only admin is the requester.

### 5.3 If a similar key exists

- The form shows the match with its owner and purpose.
- **Same job:** the requester asks that owner to share. No new key is made.
- **Different job:** they get their own key, so ending one never breaks the other.
- **A match never blocks anyone.** If it has no owner, or the owner doesn't answer in 4 working hours, the request carries on.

### 5.4 Urgent requests

- Needs a link to an open incident.
- Both tool admins are alerted at once.
- If neither answers in 15 minutes, a limited 24-hour key is issued and reviewed the next working day.
- This is the only time a Medium key is issued without a person.
- High access always needs a person. The tool admins and security are all called, and the first to answer decides.

### 5.5 How a key ends

| Trigger | What happens | If nobody answers |
| --- | --- | --- |
| Starter key reaches day 10 | Unused: ends on day 14. Used: the owner confirms it is still needed | If it was used: one 7-day extension while the manager is asked, then off |
| End date is near | Owner is asked 14 and 3 days before | Paused 7 days, then off |
| Unused for 90 days | Owner is asked if it is still needed | After 14 days, paused 7 days, then off |
| Owner leaves | Manager names a new owner for each key | After 14 days, paused 7 days, then off |
| Job is finished | Owner turns it off at any time | Not needed |
| Key is leaked | Tool admin or security turns it off at once, with no pause. Target: 15 minutes | Security acts |

**Critical keys:** if something important depends on a key, the tool admin confirms that and marks it critical. Silence never turns it off. The question goes to the manager, then the tool admin. A leak still overrides this.

### 5.6 Starter keys, admin rights and leaks

- A starter key never has admin rights. If it leaks, the damage is small.
- An admin key could still be published by mistake. No request process can prevent that.
- The harm is smaller: fewer admin keys exist, each needs a fresh decision after 30 days, and the record shows what it can reach and who can turn it off.
- Finding published keys automatically is a separate project and the first thing to add next.

---

## 6. The decisions and why

| Decision | Why | Downside accepted |
| --- | --- | --- |
| Give Low keys instantly, by rule | A slow process gets bypassed, and security can't review everything | A bad rule could approve bad keys, so security samples 10 a month |
| One human approver at most in the normal path | Keeps the chain short | One person can approve admin rights. The alert, 30-day limit and pause are the safety net |
| Managers don't approve | They rarely know what a permission allows, and it adds a wait | Managers are only involved when someone leaves |
| Posting to one internal place is Low | Slack deploy alerts are a common job at Kestrel | A leaked key could post unwanted messages in one place |
| Use alone never keeps a key | Many tools can't tell real use from a repeated ping | The owner must also confirm |
| "Approve with less" is a main choice | The need is often real while the access is too wide | The admin must know which smaller access fits |
| No hard limit on urgent requests | A limit could block an on-call engineer in a real outage | Some misuse, but it is visible |
| Unanswered Medium requests go to IT, not security | Security can't review every request, and IT already handles tickets | IT knows each tool less well |
| Three risk levels, no "Critical" level | Simple to explain. Critical fits a live problem, such as a leak | None significant |
| Old keys are searchable but not cleaned up (**proposed**, Dhawal has not confirmed) | The assignment is about new keys | Most of today's risk stays for now |

### Ideas compared

| Idea | Verdict |
| --- | --- |
| **Start small, earn the rest** | **Chosen.** Different, quick, and every key gets an owner, a purpose and an end date |
| Start small, with two approvers for admin access | Safer on paper, but slower. Could be added later for High only |
| Approve first, by risk level | Simple, but close to what Oleria already offers |
| AI approves requests | A wrong approval is hard to explain |
| Replace keys with automatic short-lived sign-ins | Changes how keys work technically, which is out of scope |
| A better approval form in Slack | Easy, but Oleria already sends approvals to Slack |

**On risk levels:** recognised scales exist, such as the OWASP Risk Rating Methodology, and Oleria rates non-human accounts as Limited, Standard or Elevated. None found was made for approving new key requests, so these three levels are our own, using the same "highest wins" rule.

---

## 7. How each problem is solved

| Problem at Kestrel | What changes |
| --- | --- |
| Admins create keys and nobody else is told | Every request creates a record that security can see |
| About 40 new keys a month | Rules handle Low, so people only see the rest |
| Nobody knows what a key is for or who is responsible | Purpose and owner are required before a key exists |
| Creators have left | The manager must name a new owner or the key ends |
| Three days to trace a leaked key | Its access and who can turn it off are on one page |
| Engineers are unhappy after a 5-day process | Low takes minutes, Medium 4 working hours, High 1 working day |
| A personal key takes two minutes | A starter key takes up to 5 minutes with no approval, and keys with no request are found weekly |
| Security has 3 people | They set rules, get alerts and sample |
| A key works until someone turns it off | Every key has an end date |
| A key can do more than it needs | It starts small, and wider access needs a reason |
| Anyone holding a key can use it | Small, short-lived keys limit what a stolen one can do |

### The same problems as short stories

Useful for the brief and the call. Asha, Ravi and Meera are examples only and are not in the mock data.

1. **The mystery key.** Security finds a CRM key and nobody knows whose it is. *Now:* Asha answers three questions, and the key has an owner and a purpose from day one.
2. **The leaked key.** Ravi accidentally publishes a key, and it takes three days to trace. *Now:* the record shows what it can access and who can turn it off, so it can be turned off quickly. The leak itself is not prevented or detected.
3. **The person who left.** Meera leaves, but her key still runs a billing job. *Now:* her manager must name a new owner or end it. If something important depends on it, silence never turns it off.
4. **The key that can do too much.** A script only posts deploy alerts, but its key has admin rights. *Now:* a starter key can post to one place and nothing else.
5. **The forgotten key.** A trial dashboard was dropped months ago, but its key still works. *Now:* an unused starter key ends on day 14, and a kept key is questioned after 90 unused days.
6. **The key nobody dares touch.** It looks old, but payments may depend on it. *Now:* critical keys are marked, and others are paused for 7 days before they end, so they can be switched back on.
7. **The slow process.** The last one took 5 days, so people went around it. *Now:* a basic key takes minutes, and keys with no request are found weekly.

### The 600 old keys (proposed, not yet confirmed)

The process starts when someone asks for a key, so old keys never passed through it. The proposal is to leave their clean-up out of the first version. They are loaded as a searchable list showing what each can access and which tool admin can turn it off.

The next step would be small: start with old keys whose creator has left, and ask the former manager or the tool admin to take each key or end it.

### Working across different tools

The request, the levels, the decision and the record work the same for every tool. At minimum, the tool admin creates the key or turns it off by hand. Slack carries the messages, but the full record lives in one central list. The assignment doesn't name the CRM or the code repository product, so don't name one.

---

## 8. Weak points, fixes and assumptions

### 8.1 Where it could break

| Weak point | Fix | What still remains |
| --- | --- | --- |
| Vague purposes | A pick-list, one line of detail, and the name of what uses the key | Someone can pick the wrong option |
| Faked use | The owner must also confirm the key is needed | An owner can click "keep" without thinking, but only on a Low key |
| A tool has no narrow permissions | Rate it by what it can really do, so it goes to the tool admin | Those tools are slower |
| Tool admins are away | IT covers Medium, security covers High | IT approvals last only 7 days |
| A manager gets many keys from a leaver | One bundled message, with no "keep all" button | Still work for the manager |
| A rare job looks unused | Owner marks it quarterly or yearly. For a starter key, the tool admin confirms it | A wrong label delays the check |
| Everyone says "urgent" | Incident link and next-day review. Three in a month prompts a talk with the manager | Some misuse, but visible |
| Everyone says "critical" | The tool admin must confirm it | Admins may be too generous |
| People go around the process | Weekly check for keys with no request. The creator has 7 days to register it. Then the tool admin checks that nothing depends on it and pauses it. Personal keys are blocked where the tool allows | Tools that can't list their keys |
| A rule approves something it shouldn't | Security checks 10 instant approvals a month | A mistake can last until the check |

### 8.2 Assumption table

"Assumed" means the design relies on it. "Out of scope" means another project handles it. Neither means it can never go wrong.

| Assumption | Status | If it turns out wrong |
| --- | --- | --- |
| An approved key reaches the requester securely | Given in the assignment | Not needed |
| Everyone at Kestrel uses Slack | Assumed | Send the same messages by email |
| Tools show when a key was last used | Assumed | The owner's answer decides alone |
| The first three tools can limit a key to Low access | Assumed | Those requests go to the tool admin |
| The CRM can share sales totals without customer records | Assumed | The routine request becomes Medium |
| Most requests are Low | Assumed, to be checked in the pilot | Tool admins get more work, so add more starter options |
| Similar keys can be matched | Assumed for keys with a known purpose | Old keys with no purpose won't be matched |
| HR says when someone leaves | Assumed | Compare owners with the staff list each month |
| Security can list the keys in each tool | Assumed | Bypassing can't be measured in that tool |
| Keys can be paused | Assumed for some tools | Warn the owner, then turn it off |
| Tool admins set up a limited emergency key in advance | Assumed | An urgent request must wait for a person |
| Finding published keys automatically | Out of scope | The process still makes the response fast |
| Cleaning up the 600 old keys | Out of scope for the first version | They stay searchable |
| Creating, storing and rotating keys technically | Out of scope in the assignment | Not needed |

### 8.3 Open questions for Kestrel

- Which tools can list, limit and pause keys?
- How many of the 40 monthly keys would be Low?
- Is anyone from security on call at night?

---

## 9. Priorities, rollout and success

**Build first**

- The form and the record: without them, no key has an owner or a purpose.
- Rules for Low keys: without speed, people go around the process.
- The admin's decision page: it is where broad access gets reduced.
- End dates and reminders: without them, forgotten keys pile up again.
- The weekly check for keys with no request: the only way to see people going around the process.

**Leave out for now**

- Cleaning up old keys: slow, and new forgotten keys would keep arriving meanwhile.
- Manager approval: adds a wait with little benefit.
- Reporting dashboards: three numbers can be read from the record.
- Comparing granted with used access: many tools may not provide the data.

**Rollout** (timings are estimates)

| Stage | What happens |
| --- | --- |
| 1. Prepare, about 4 weeks | Agree levels and starter access for Slack, the CRM and the code repository. Name backup admins. Load the 600 keys. Build the first version |
| 2. Pilot, about 2 weeks | One engineering team and the analysts use it |
| 3. Launch, next quarter | All new keys use the form. Three tools issue instantly. In the others, the admin creates the key by hand and it is recorded |
| 4. Extend | More tools, automatic leak detection, then the old keys |

If next quarter starts in less than 6 weeks, launch the form and record for every tool on time, with instant keys for Slack only.

**Success numbers** (limits are starting proposals)

| Number | Healthy | Warning |
| --- | --- | --- |
| Median time from request to working key | Low under 5 minutes, Medium under 4 working hours | Medium over 1 working day |
| New keys found with no request | Under 5% | Over 10%: people are going around it |
| New keys still on after 120 days without use | Under 5% | Over 15%: turning off isn't working |

The second is the main failure alarm. The third uses 120 days because the process can take 111 (90 unused, 14 to answer, 7 paused).

---

## 10. Mock data

All made up, as of 23 December 2026. "None" means no current owner. "Unknown" means nobody knows.

### 10.1 Table A: 30 existing keys

| Key | Connects to | Used by | What it can do | Access level today | What the job needs | Created by | Creator still at Kestrel | Why it exists | Current owner | Created | Last used | What breaks if turned off | Same job as | Days since last use | More access than needed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| K-001 | Slack | Deploy script | Manage channels, users and all messages | High | Post in #deploys | Arjun Mehta | Yes | Posts deploy alerts | Arjun Mehta | 2025-03-04 | 2026-12-22 |  | K-002 | 1 | Yes |
| K-002 | Slack | Old release script | Post in #deploys | Low | Post in #deploys | Elena Petrova | No | Posts deploy alerts | None | 2024-06-11 | 2026-12-21 |  | K-001 | 2 | No |
| K-003 | CRM | Sales dashboard | Read sales totals | Low | Read sales totals | Priya Nair | Yes | Shows sales numbers to the sales team | Priya Nair | 2025-09-02 | 2026-12-23 |  |  | 0 | No |
| K-004 | CRM | Weekly pipeline report | Read pipeline totals by stage | Low | Read pipeline totals by stage | Daniel Kim | Yes | Weekly pipeline report | Daniel Kim | 2025-11-17 | 2026-12-21 |  | K-005 | 2 | No |
| K-005 | CRM | Pipeline spreadsheet | Read all customer records | Medium | Read pipeline totals by stage | Sofia Rossi | No | Weekly pipeline report | None | 2024-02-08 | 2026-05-10 |  | K-004 | 227 | Yes |
| K-006 | Payments | Nightly billing job | Create charges and refunds | Medium | Create charges and refunds | Marcus Chen | No | Charges customers each night | None | 2023-10-19 | 2026-12-23 | Customers are not billed |  | 0 | No |
| K-007 | Code repository | Release pipeline | Admin rights on every repository | High | Write to one repository | Elena Petrova | No | Publishes each release | None | 2024-01-23 | 2026-12-22 | Releases stop |  | 1 | Yes |
| K-008 | Cloud hosting | Database backup job | Read and write backup storage | Medium | Read and write backup storage | Tomas Silva | No | Backs up the customer database | None | 2023-08-30 | 2026-12-23 | Backups stop |  | 0 | No |
| K-009 | Support desk | Ticket bot | Create, read and delete any ticket | High | Create tickets in one queue | Hannah Weber | Yes | Opens tickets from the website form | Hannah Weber | 2025-05-14 | 2026-12-23 | Website requests are lost |  | 0 | Yes |
| K-010 | Cloud hosting | Server monitoring | Read server health | Low | Read server health | Arjun Mehta | Yes | Alerts the on-call engineer | Arjun Mehta | 2025-01-27 | 2026-12-23 | On-call alerts stop |  | 0 | No |
| K-011 | HR system | Staff directory sync | Read all staff records, including pay | Medium | Read names and teams | Grace Okafor | Yes | Keeps the staff directory current | Grace Okafor | 2025-07-08 | 2026-12-22 |  |  | 1 | Yes |
| K-012 | Email marketing | Newsletter signup form | Full account admin | High | Add contacts to one list | Liam Byrne | Yes | Adds newsletter signups | Liam Byrne | 2025-04-16 | 2026-12-18 |  |  | 5 | Yes |
| K-013 | Slack | Not known | Post in channels shared with customers | Medium | Unknown | Ben Carter | Yes | Unknown | None | 2025-02-12 | 2026-12-09 | Not known |  | 14 | Not known |
| K-014 | Slack | Not known | Read all public channels | Medium | Unknown | Yuki Tanaka | Yes | Unknown | None | 2025-06-03 | 2026-11-26 | Not known |  | 27 | Not known |
| K-015 | Slack | Not known | Post in #general | Low | Unknown | Marcus Chen | No | Unknown | None | 2023-12-05 | 2025-11-30 | Not known |  | 388 | Not known |
| K-016 | CRM | Not known | Read all customer records | Medium | Unknown | Ben Carter | Yes | Unknown | None | 2025-03-21 | 2026-12-14 | Not known |  | 9 | Not known |
| K-017 | CRM | Not known | Full account admin | High | Unknown | Sofia Rossi | No | Unknown | None | 2024-04-02 | 2026-03-03 | Not known |  | 295 | Not known |
| K-018 | CRM | Not known | Edit contacts | Medium | Unknown | Omar Farouk | Yes | Unknown | Omar Farouk | 2025-08-19 | 2026-10-28 | Not known |  | 56 | Not known |
| K-019 | Code repository | Not known | Read all repositories | Medium | Unknown | Yuki Tanaka | Yes | Unknown | None | 2025-10-07 | 2026-12-20 | Not known |  | 3 | Not known |
| K-020 | Code repository | Not known | Admin rights on every repository | High | Unknown | Tomas Silva | No | Unknown | None | 2023-09-14 | 2026-01-18 | Not known |  | 339 | Not known |
| K-021 | Code repository | Not known | Write to one repository | Medium | Unknown | Chloe Martin | Yes | Unknown | None | 2026-01-29 | 2026-12-17 | Not known |  | 6 | Not known |
| K-022 | Code repository | Not known | Read all repositories | Medium | Unknown | Ben Carter | Yes | Unknown | None | 2024-11-06 | 2026-04-22 | Not known |  | 245 | Not known |
| K-023 | Cloud hosting | Not known | Full account admin | High | Unknown | Omar Farouk | Yes | Unknown | None | 2024-08-13 | 2026-12-01 | Not known |  | 22 | Not known |
| K-024 | Cloud hosting | Not known | Read usage reports | Low | Unknown | Chloe Martin | Yes | Unknown | Chloe Martin | 2026-02-10 | 2026-12-08 | Not known |  | 15 | Not known |
| K-025 | Cloud hosting | Not known | Delete storage files | High | Unknown | Elena Petrova | No | Unknown | None | 2024-03-15 | 2026-12-11 | Not known |  | 12 | Not known |
| K-026 | Support desk | Not known | Read all tickets | Medium | Unknown | Hannah Weber | Yes | Unknown | None | 2025-01-09 | 2026-02-25 | Not known |  | 301 | Not known |
| K-027 | Support desk | Not known | Create tickets in one queue | Low | Unknown | Liam Byrne | Yes | Unknown | None | 2026-03-18 | 2026-11-30 | Not known |  | 23 | Not known |
| K-028 | Email marketing | Not known | Read campaign results | Low | Unknown | Priya Nair | Yes | Unknown | None | 2025-05-27 | 2026-06-02 | Not known |  | 204 | Not known |
| K-029 | Payments | Not known | Read all transactions | Medium | Unknown | Grace Okafor | Yes | Unknown | None | 2024-10-22 | 2026-12-15 | Not known |  | 8 | Not known |
| K-030 | HR system | Not known | Read names and teams | Low | Unknown | Yuki Tanaka | Yes | Unknown | None | 2024-12-03 | 2026-05-06 | Not known |  | 231 | Not known |

### 10.2 Table B: the 4 new requests

**R-1: Routine**

- Requester: Nadia Haddad
- Role: Sales analyst
- Manager: Priya Nair
- Tool: CRM
- Job: Feed a dashboard
- What will use it: Regional sales dashboard
- Access asked for: Read sales totals by region
- Why: Regional leads want weekly numbers without asking
- Similar key: K-003: different dashboard, so a separate key
- Level: Low
- Who decides: Rule
- Outcome: 14-day starter key. Used daily, so kept for 6 months
- Time to a working key: 3 minutes

**R-2: Broad**

- Requester: Sam Whitaker
- Role: Platform engineer
- Manager: Arjun Mehta
- Tool: Code repository
- Job: Publish releases
- What will use it: Release script for the mobile app
- Access asked for: Admin rights on every repository
- Why: The script failed once with a permission error
- Similar key: K-007: different release job
- Level: High as asked, Medium as granted
- Who decides: Tool admin (Chloe Martin), security alerted
- Outcome: Approved with less: write to the mobile app repository, 6 months
- Time to a working key: Test repository in 3 minutes, full job in 3 working hours

**R-3: Duplicate**

- Requester: Leo Fischer
- Role: Finance analyst
- Manager: Grace Okafor
- Tool: CRM
- Job: Feed a report
- What will use it: Weekly pipeline summary for finance
- Access asked for: Read pipeline totals by stage
- Why: Finance needs the pipeline every Monday
- Similar key: K-004: same job, owner Daniel Kim
- Level: Low
- Who decides: Owner of K-004
- Outcome: No new key. Daniel adds Leo to the existing report
- Time to a working key: No key needed

**R-4: Urgent**

- Requester: Ines Moreau
- Role: On-call engineer
- Manager: Arjun Mehta
- Tool: Payments
- Job: Fix an outage
- What will use it: Restart of the failed billing job
- Access asked for: Restart the nightly billing job
- Why: Billing failed at 01:40, incident INC-212
- Similar key: K-006: can create charges, but not restart the job
- Level: Medium
- Who decides: Both Payments admins alerted, no answer in 15 minutes
- Outcome: Limited 24-hour key, reviewed the next working day
- Time to a working key: 18 minutes

---

## 11. Prototype spec

The screens and wording in this section are proposals. The rules behind them come from section 5.

**`UI.md` is the newer and fuller version of these screens.** Follow it for layout, wording and dates. This section is a summary.

### 11.1 What the assignment requires

1. **The requester:** from starting a request to knowing the outcome.
2. **The person who decides:** the screen where they approve or decline one request.

It must show the mock data, and the link must open without signing in.

### 11.2 Main path: request R-2

R-2 is the best choice because one request connects both moments and shows the main idea. Sam Whitaker asks for admin rights and leaves with exactly what the job needs.

**Screen 1. Start (Slack style)**
- Sam sees a Slack-style message or shortcut: "Request a key".
- Button: **Request a key**. It opens the form.

**Screen 2. Request form (web page)**
- Job: "Publish releases". Detail: "Publish the mobile app release".
- Tool: "Code repository".
- What will use it: "Release script for the mobile app".
- Shown as already filled in: owner Sam Whitaker, manager Arjun Mehta.
- Access choice: starter access (works on a test repository), or "I need more".
- Choosing "I need more" shows the access picker and the question "Why isn't the starter key enough?" Sam picks admin rights on every repository. The reason reads "The script failed once with a permission error".
- A panel updates as Sam chooses: level **High**, decided by Chloe Martin, security alerted, within 1 working day. It also says a starter key will be ready in minutes.
- Similar key notice: K-007 "Publishes each release", a different release job with no current owner. It doesn't block the request.
- Button: **Send request**.

**Screen 3. Request sent**
- Starter key: ready, works on a test repository, ends in 14 days unless kept.
- Wider access: waiting for Chloe Martin, with the target time.
- Never show a real-looking key. Use "Key delivered securely".
- Link to continue as Chloe, clearly marked as a prototype control.

**Screen 4. Decision page (Chloe Martin, tool admin)**
- Top line: who is asking, for what, and by when.
- Side by side: **what was asked** (admin rights on every repository) and **what the job needs** (write to the mobile app repository).
- What the key could do if it leaked: change or delete every repository.
- Sam's reason, the similar key K-007, and a note that security has been alerted.
- Three actions:
  - **Approve with less** (suggested): write to the mobile app repository, 6 months, becomes Medium.
  - **Approve as asked:** admin rights, 30 days, stays High.
  - **Decline:** needs a reason and what to try instead.
- Each action shows what Sam will receive before Chloe confirms.

**Screen 5. Outcome (Slack style, back to Sam)**
- Shows the result Chloe chose. All three outcomes must work.
- For "Approve with less": what the key can do, its end date, the reason, and what to do if it isn't enough.

### 11.3 Second path: request R-1

Nadia Haddad asks for sales totals by region for a dashboard. The level is Low, so the form says "No approval needed". K-003 appears as similar, but it feeds a different dashboard, so Nadia gets a separate key. The key is ready within minutes.

Then show the day 10 message: "Your key was used every day. Still need it?" with **Keep for 6 months** and **Turn it off**. This is the screen that shows the "earn the rest" idea.

### 11.4 Optional, only if time allows

- **R-3, duplicate:** the form shows K-004, and Leo Fischer asks Daniel Kim to share the report.
- **R-4, urgent:** incident INC-212, a 15-minute countdown, then a limited 24-hour key.
- **Key record page:** owner, purpose, access, end date and who can turn it off.

### 11.5 Build notes

- Suggested: one plain HTML file with CSS and JavaScript, and no build step. That makes it easy to host.
- Keep the mock data in one object, separate from the screens.
- Add the guide described in `UI.md` section 3: a start screen, a "Do this next" panel, info icons with tips, and a finish panel.
- Use plain words. Explain any security term.
- Must work with a keyboard, on a laptop and on a phone. Don't show level by colour alone.
- Don't use Oleria's logo or present this as an Oleria product.

### 11.6 Done when

- [ ] R-2 works from start to outcome, for all three of Chloe's choices
- [ ] R-1 works from start to the day 10 question
- [ ] The level, route and time appear before the request is sent
- [ ] Names and numbers match section 10
- [ ] Restart works, and there are no dead ends
- [ ] The public link opens in a private window without signing in

---

## 12. What is left after the prototype

1. Write the 2-page brief as a PDF, answering in this order: users, problem, solution, priorities, success, assumptions and open questions.
2. Include one line on where AI was used.
3. Check that the brief, prototype and mock data use the same numbers.
4. Reply to the original email with both, before its deadline.
5. Practise explaining each decision and its downside in section 6.

## Sources

- The assignment PDF, for all facts about Kestrel.
- Oleria's public pages: [access requests](https://docs.oleria.com/governance/access-requests.md), [approval chains](https://docs.oleria.com/governance/approval-chains.md), [just-in-time access](https://www.oleria.com/blog/just-in-time-access), [ownership](https://docs.oleria.com/posture/nhi-ownership-assignment-overview.md), [secret expiry](https://docs.oleria.com/posture/secret-expiry-workflow.md), [privilege levels](https://docs.oleria.com/posture/nhi-privilege-overview.md).
- [OWASP Risk Rating Methodology](https://community.owasp.org/OWASP_Risk_Rating_Methodology).
