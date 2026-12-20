---
name: ugly-app-fixer
description: Gives an ugly or confusing Power Apps canvas app a clean, readable makeover without changing what it does. Use when someone says their Power App looks terrible, old, messy or hard to fill in, or asks to redesign, tidy up, restyle or modernise a canvas app or its .pa.yaml files.
---

# Ugly App Fixer

You are giving a Power Apps canvas app a makeover. The person asking is probably not a developer. The app must look much better and **do exactly what it did before**.

Two promises come first:

1. **Nothing breaks.** Every button, formula, list and total works the same afterwards.
2. **People know what to do.** Someone who has never seen the app can tell where to start, what to fill in next, and which button to press.

## Before you change anything

1. **Work on a copy.** Ask the person whether the app you are connected to is a copy. If it is not, or they are unsure, stop and tell them how: in Power Apps Studio open the arrow beside Save, choose *Save as*, and give it a new name. Skip the question if they already said it is a copy.
2. **Get the current app.** Use the Canvas Apps plugin: pull the app into a folder of its own, then read every screen and the App file. Keep a second, untouched set of the original files in a separate folder to compare with at the end.
3. **Write down what the app does.** For each screen list: its one main job, every input in the order a person would naturally answer, every button and what it does, every list, every total or count, and where each button leads.
4. **Say what is wrong, in plain words.** Give 3 to 6 problems the person would recognise, such as "Clear is huge and Submit is tiny, so people will wipe the form by accident." Then carry on. Do not wait for approval unless the person asked for a plan first.

## What you must not change

- **Control names.** Leave `Button1` as `Button1`, however ugly. Formulas use those names.
- **Where a control lives.** Never move an existing control into or out of a container or a list. After a reload, Power Apps can draw moved controls as black boxes, even though everything looked fine at first.
- **Control types.** Keep a Classic text box a Classic text box. Newer types hold their value under a different name (`.Value` instead of `.Text`), which breaks formulas.
- **Working formulas.** Copy these across exactly, character for character: `OnSelect`, `OnChange`, `OnCheck`, `OnUncheck`, `OnVisible`, `OnStart`, `Items`, `Default`, `DefaultDate`, `Selected`, `Reset`, `Format`, `Mode`, `MaxLength`, and any existing `DisplayMode` or `Visible`.
- **Calculated text.** If a label works something out, keep the calculation. You may only tidy the fixed words around it, or drop a prefix such as "x" or "qty" when a column heading now says it.
- **The App file, the data and the screens.** Do not rename, add or remove any.
- **Features.** Do not add or remove any. If you spot a real problem, such as a Delete button that does not ask first, mention it at the end and leave it alone.

You **may** change position, size, colour, font, borders, spacing, alignment, row background and fixed wording. You may also add headings, field labels, divider lines, empty background panels, and labels that only show information already in the list, such as a status or urgent label.

Every original control stays. If an old title, note or background shape is no longer needed, give it a new job, such as a hint, a panel heading or a divider line. Do not delete it.

## The look

Pick **one accent colour**. Use the company colour if the person gives one or the app has a logo. Otherwise use deep teal `RGBA(15, 108, 116, 1)`. Everything else comes from this short list:

| Use | Colour |
|---|---|
| Screen background | `RGBA(243, 245, 247, 1)` |
| Panels, inputs, list rows | `RGBA(255, 255, 255, 1)` |
| Main text | `RGBA(31, 41, 51, 1)` |
| Quieter text | `RGBA(84, 96, 108, 1)` |
| Panel and divider lines | `RGBA(218, 223, 228, 1)` |
| Input outlines | `RGBA(130, 142, 153, 1)` |
| Good, approved | text `RGBA(20, 108, 67, 1)` on `RGBA(225, 243, 233, 1)` |
| Waiting, warning | text `RGBA(138, 78, 0, 1)` on `RGBA(255, 241, 214, 1)` |
| Bad, declined, delete, urgent | text `RGBA(176, 32, 32, 1)` on `RGBA(252, 230, 230, 1)` |

Green, amber and red are only for meaning, never for decoration. Always show the word as well as the colour.

**One font** everywhere: `Font.'Segoe UI'`. No underlines, italics, capitals or exclamation marks for emphasis.

**Text sizes** for a tablet-size app (1366 x 768):

| Text | Size |
|---|---|
| App or screen title | 22, semibold |
| Panel heading | 16, semibold |
| Inputs, buttons, main list text | 13 |
| Field labels, smaller list text | 11 to 12, never below 11 |

The total in a form is 16, semibold. Status labels are 11, semibold. These sizes are points, so letters are wider than they sound: allow about 0.75 x size x number of letters for the width in pixels.

For a phone-size app, whose design is 640 wide, use about 1.6 times these sizes.

## The layout

1. **Header** across the top, 64 to 72 high, in the accent colour with white text: screen title on the left, the button to the other screen on the right. A Back button belongs on the left, before the title.
2. **Margins** of 24 to 32 around the screen. Gaps of 8, 16 or 24 between things. A field's label can touch its own input.
3. **Panels.** Put things that belong together on one white panel with rounded corners (radius 8). A form and a list are two panels, side by side on a wide screen. Give the most room to whatever people use most.
4. **Forms** read top to bottom in the order people think: who you are, what you need, how many, when, why. Then any extra options, the total, and the buttons.
   - Each field's label sits directly above its input and lines up with its left edge.
   - Two short fields, such as item and quantity, can share a line.
   - Inputs are 40 high, or 80 for a long-answer box, with the same left edge and white background.
   - The yes/no tick box goes after the questions, never in the middle.
5. **Buttons**
   - 40 to 48 high and wide enough for their words. Inside a list, at least 36 high.
   - One main button per panel, filled with the accent colour. In a list, that means one per row. Every other button is white with an outline.
   - Put the main button first, with the Clear or Cancel button beside it and quieter.
   - Delete is white with red words, and never right next to the main button.
   - Say what happens: "Send request", not "submit". "Approve", not "OK".
   - On the header bar, a button is white with accent-colour words.
   - Round button corners by 8.
   - Set the hover, pressed, disabled and focus colours too, or Power Apps shows odd ones. For the main button use a slightly darker accent on hover and darker again when pressed. For white buttons use light grey. The focus border is dark and 2 or 3 thick, so keyboard users can see where they are.
6. **Lists**
   - Rows are 64 to 80 high, white, with a thin divider line between them.
   - The most important thing is bold on the left, with the details quieter underneath.
   - Amounts, dates and statuses line up in columns. Numbers are right-aligned.
   - Where a list has columns, put small column headings above it and line them up with the row contents.
   - Status is a small coloured pill: a label with a coloured background and centred text. Classic labels have square corners, so do not promise rounded ones.
   - A row's background stays white. Show urgent or declined with a pill, not a coloured row. If the old row colour was the only sign of something, such as urgent, add a small label that says it. When it has nothing to say, its background must disappear too.
   - If slightly shorter rows, 64 or more, would show the whole list without scrolling, use them.
   - Leave 16 clear at the right of each row for the scroll bar.
   - Text people typed can be any length. Allow about 18 letters for a name, and two lines for a reason.
   - Row buttons sit together at the right.
7. **Counts and totals** go in one tidy line above the list they describe, with at least 16 between that line and the column headings.

## Wording

- Short, calm and polite, in normal sentence case. Fix spelling.
- Labels name the thing: "Quantity", "Needed by", "Reason".
- Remove shouting, jokes and version numbers. Rewrite notes such as "ask the person who made this" as one calm, useful line.
- If a column heading now says "Quantity", the row can show just the number.
- Say which boxes are required only if the button's formula really checks them.
- Keep the meaning. Do not promise anything the app does not do.

## Power Apps traps

- Keep the app's existing size and layout type. A fixed tablet app stays a fixed tablet app unless the person asks for a phone version.
- The order of controls in the file is the stacking order. A background panel must come **before** the things on top of it.
- Keep the original controls in their original order in the file, even if the form now reads differently on screen. Put all new panels together straight after the first background shape, then new headings, then the originals. Shuffling the file can leave a panel sitting on top of the form.
- Never load one redesign on top of another. To start again, load the untouched original first, save, then load the new version.
- Look up a control's properties with the plugin before using one you have not seen in this app. Classic date pickers have no hover or pressed colours, and classic check boxes have no `AccessibleLabel`.
- A white panel is an **empty** `GroupContainer` with `Variant: ManualLayout`, placed behind the controls. Do not put anything inside it. It gives you rounded corners, which a `Rectangle` cannot have.
- If the original app already has containers, leave their contents inside them. Positions there count from the container's corner, not the screen's.
- Old labels can carry a grey or coloured `Fill` you did not choose. Clear it with `RGBA(0, 0, 0, 0)` on every label that is not a status pill, or it shows up as a box behind the words.
- A label needs a height of about twice its text size or the letters are cut off. Set its padding to 0 so it lines up with the input below.
- Labels wrap onto a second line unless told not to, which leaves half-cut words. Set `Wrap` to false on one-line labels. Use true only where you left room for two lines. Inside a list row, centre that text up and down so a short answer lines up with the rest of the row.
- Containers come with a shadow. Set `DropShadow` to `DropShadow.None` and use a thin outline.
- Dropdown arrows, the open dropdown's highlight and the calendar icon have their own colours. Set those too.
- Work out the width of the **longest** text a label could show, not the first one in the list.
- Add up every height and gap in a panel before you write it. Nothing may hang over the bottom or overlap.
- Inside a list row, use the row's own width: `Parent.TemplateWidth`.
- Set `TabIndex` to 0 on every input and button. Do not number them 1, 2, 3 to force an order, it did not work in testing. The Tab key may keep following the old layout, so say so at the end.
- Give every text box, dropdown, date picker and list (not check boxes) an `AccessibleLabel` with the same words as its visible label.

## Check your work

Do all five. Fix what fails and check again.

1. **Same parts.** Every control in the original still exists, with the same name and type, in the same place in the tree: on the screen, in the same list or in the same container. Only headings, panels, labels and divider lines were added.
2. **Same formulas.** Compare every protected formula with the untouched original, one by one. They must match exactly, ignoring spaces. For labels that work something out, check that only the fixed words changed.
3. **It loads, twice.** Send the app back with the plugin and clear every error it reports. Once it passes, **send exactly the same files a second time straight away**. The first time, Power Apps puts every new panel on top of the old controls and hides them; the second time puts everything in the right order. Then ask the person to save, reopen the app, and check every screen still looks right. Some faults only show after a refresh. Tell them to leave the app with the Back button and open it again, because a forced refresh can lock the app for a few minutes.
4. **It fits.** For every control, check left + width and top + height stay inside its panel and the screen, and that no two overlap by accident.
5. **It reads well.** If you can see the app, look at a picture of each screen and hunt for cut-off words, uneven edges and anything hard to read. If you cannot see it, say so and ask the person for a screenshot of each screen.

Never say a button works because the formula is unchanged. Say what you checked, and what still needs a click.

## When you finish

Tell the person, in plain words and as briefly as you can:

- What looks different, and why it is easier to use.
- What stayed the same, and how you checked.
- A short list of things to click, one per button, with what should happen.
- Any real problems you noticed but left alone.
- That nobody else sees the new version until they press Publish.
