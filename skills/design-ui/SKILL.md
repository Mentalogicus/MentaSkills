---
name: design-ui
description: Design calm, focused screens by cutting before drawing, guided by the Laws of UX. Use when designing, prototyping or building a screen, page or component the user will see, or when reviewing or simplifying an interface that feels crowded or confusing.
---

# Design a user interface

A good screen makes one job obvious. An AI's habit is the opposite: it adds every control, number and card it can think of, gives them all the same weight, and calls the result complete. This skill works by **subtraction**: decide the job, cut what does not serve it, give the rest a structure, and only then draw.

Stay within what the project already decided: its specification, its design system, its platform's guidelines, its existing components. An approved specification says what the *feature* does; this skill decides what each *screen* shows, and when.

- **New screen**: follow the steps in order.
- **Existing screen to review or simplify**: look at it running first, take its current elements as the inventory of step 2, and go on from there. If the user asked only for a review, report what to cut, tuck or regroup, worst first, and change nothing.
- **Small change to an existing screen** (one button, one field): place it with steps 2 and 3, then check with step 5. Leave the rest of the screen alone.

## 1. Name the job

For each screen, write one line:

> **[Who]** comes here to **[one job]**; the primary action is **[one action]**.

A screen that only informs has a primary *answer* instead: the one thing the user came to find out. Two unrelated jobs are two screens, or one job and a link to the other. When the request leaves the job unclear and the choice would change the screen, ask the user; otherwise state your assumption and go on.

Done when every screen has its line, with one job and one primary action or answer.

## 2. Cut

List everything the screen could show: each control, number, label, icon, image, message. Give each one a verdict:

| Verdict | When | Where it goes |
| --- | --- | --- |
| **Show** | Most users need it, on most visits, to do the job | On the screen |
| **Tuck** | Needed sometimes, or by few users | One step away: a detail page, a menu, "More options", an advanced section |
| **Automate** | The system can know it, guess it or do it | Nowhere: a sensible default, autofill, a remembered choice |
| **Cut** | Nobody asked for it, and the job works without it | Nowhere |

Being unsure means tuck or cut, never show. What the user or the specification asked for is never silently cut: tuck it where it can be found, or propose the cut and let the user decide. Tucking must stay findable: the way in has a clear label, and errors, prices, consequences and anything the user must know before acting are always shown.

These usually arrive uninvited. Each needs a reason from the job to stay:

- a row of statistic cards, a chart or an activity feed on a screen whose job is not monitoring;
- search, filters, sorting, tabs or export for a list short enough to read at a glance;
- a subtitle or helper text that repeats the title or the label;
- an icon beside every label, a badge on every item, an emoji as decoration;
- a hero banner, testimonials, or a feature grid in threes on a page that is a tool;
- row actions shown on every row, when opening the row could offer them;
- invented content: fake numbers, fake customers, features that do not exist.

Done when every element has a verdict and each **Show** can be justified by the job in a few words.

## 3. Structure

Arrange what is left, still without colour or decoration:

1. **Group** what belongs together, and name each group. A screen usually holds together with two to four groups; more is a sign of a second job, or of something to tuck.
2. **Order** the groups by importance to the job: the first place the eye lands holds the primary action or answer.
3. **Rank** into three levels: one thing that dominates, a few that support it, and the quiet rest. When everything is emphasized, nothing is.
4. **Separate with space first.** Less space inside a group than between groups. Add a heading if space is not enough, then a line, then a background or a border. One container level: a card inside a card means the grouping is wrong.
5. **Borrow the pattern** users already know for this kind of screen (settings, checkout, inbox, list and detail) rather than inventing one. Same meaning, same look and same place on every screen.

A dense screen is right for some jobs: a trading desk, a spreadsheet, a monitoring wall, a tool used all day by experts. Density then needs more structure, not less: strict alignment, one ranking, quiet chrome.

Done when the layout, described as plain nested headings, already makes the job clear.

## 4. Draw

Draw it in the project's prototype tool, or build it in its framework, with these rules:

- **One primary button per view**, filled with the main colour. Every other action is visibly quieter; destructive ones sit apart.
- **Few values**: one typeface, about four text sizes, one spacing scale, one accent colour over neutrals, one corner radius family. The design system's named styles come first when there is one.
- **Labels say what happens**: "Send invoice", not "Submit". Prefer a word to an icon whose meaning is not universal.
- **Targets are easy to hit**: at least 44 × 44 points on touch screens, with space between them.
- **Readable and reachable**: text contrast of at least 4.5 to 1, visible keyboard focus, real labels on fields, and never colour alone to carry a meaning.
- **Every state**: empty (says what to do first), loading, error (says how to fix it, and keeps what was typed), success, and long content.
- **Small screens** keep the same job and order; what no longer fits is tucked, not shrunk.

Simple is not bland: spend the care saved on alignment, spacing, type and wording.

For a question a rule above does not settle (how to handle a long form, a long list, a wait, a first visit, a complex choice), read [references/laws.md](references/laws.md): the Laws of UX, sorted by the problem they solve, with what to do for each.

Done when the screen exists with its states.

## 5. Look, then subtract again

Render the screen and look at it, at a phone and a desktop width where both apply, with realistic content. Reading the code is not looking. If nothing can be rendered, say that this check was not done.

1. **Five seconds.** At a glance, is the job clear, and the primary action or answer the first thing seen?
2. **Squint.** Blurred, do the groups of step 3 still stand out, and does exactly one thing dominate?
3. **Remove.** Take away each element in turn, in your mind. If the job still works without it, delete it or tuck it. Then do the same for borders, shadows, colours and words.
4. **Walk the job** from arrival to finish. Count the decisions and the things to remember between steps, and remove one if you can.

Fix and look again until a full pass removes nothing.

Then tell the user, briefly: the job of each screen, and what was tucked, automated or cut and where it went, so they can bring something back. That list is the part of the work they cannot see.
