# The copy-and-paste version

Use this if you cannot install anything at work. You copy your app's code out of Power Apps, paste it into an AI chat your workplace allows, then paste the new code back.

**First:** open your app, click the arrow next to Save, choose **Save as**, and give it a new name. Only work on that copy.

## Copy this whole message

```text
My Power Apps canvas app is ugly and confusing. Please redesign ONE screen so it looks clean and is easy to fill in, without changing what it does. I am not a developer. I will paste the screen's code (YAML) at the bottom.

Give me back the complete code for the whole screen in one code block, with nothing left out or shortened, so I can paste it into Power Apps.

DO NOT CHANGE
- Control names and control types, even if the names look bad.
- These formulas, copied exactly: OnSelect, OnChange, OnCheck, OnUncheck, OnVisible, Items, Default, DefaultDate, Selected, Reset, Format, Mode, MaxLength, and any existing DisplayMode or Visible.
- Calculations inside labels. You may only tidy the fixed words around them.
- Where each control lives. Never move a control into or out of a container or a list.
- Features. Do not add or remove any. Do not delete old titles or notes; reword them instead.

YOU MAY CHANGE position, size, colour, font, borders, spacing and fixed wording. You may add headings, field labels, divider lines, and white background panels. Each panel is an EMPTY GroupContainer (Control: GroupContainer@1.3.0, Variant: ManualLayout), placed behind the controls with nothing inside it.

THE LOOK
- One accent colour: RGBA(15, 108, 116, 1). Screen background RGBA(243, 245, 247, 1). Panels and inputs white. Text RGBA(31, 41, 51, 1), quieter text RGBA(84, 96, 108, 1), input outlines RGBA(130, 142, 153, 1).
- Green, amber and red only for status, urgent or delete, always with a word. Urgent and delete are red. Green RGBA(20, 108, 67, 1) on RGBA(225, 243, 233, 1). Amber RGBA(138, 78, 0, 1) on RGBA(255, 241, 214, 1). Red RGBA(176, 32, 32, 1) on RGBA(252, 230, 230, 1).
- Divider lines and panel outlines RGBA(218, 223, 228, 1).
- Font.'Segoe UI' everywhere. Title 22, panel headings 16, inputs and buttons 13, labels 11 to 12. Nothing smaller than 11. On a phone-size app use 1.6 times these sizes.

THE LAYOUT
- A header bar across the top with the screen title and the button to other screens.
- Things that belong together go on one white panel. Gaps of 8, 16 or 24 only.
- The form reads top to bottom: who, what, how many, when, why, options, total, buttons. Each label sits directly above its input. Inputs are 40 high, long-answer boxes 80.
- One main button per panel in the accent colour, 40 to 48 high, named for what it does. Other buttons are white with an outline. Delete is white with red words.
- List rows are white, 64 to 80 high, with a divider line, the main thing in bold, and amounts, dates and status in straight columns. If a row colour used to mean something, such as urgent, add a small label that says the word instead.
- Set hover and pressed colours on every button. Date pickers do not have them.

POWER APPS RULES
- Keep the screen's size and layout type. Work the size out from the widest and lowest controls. Nothing may go past its edges or overlap.
- You may change the order of controls in the code. Background panels come before the things on top of them in the code.
- Every property value starts with =. Put any value that contains a colon followed by a space on its own lines after |-
- Labels need a height of about twice their text size. Set Wrap to false on one-line labels.
- Set DropShadow to DropShadow.None on panels.

BEFORE YOU ANSWER, check that every control from my code is still there with the same name, and that every protected formula matches mine exactly.

After the code, tell me in plain words what changed, and give me a list of what to click to test it.

Here is my screen's code:
```

Then paste your screen's code straight after it.

## Getting the code out of Power Apps

1. In the Tree view on the left, right-click the screen's name.
2. Choose **View code**. It is at the bottom of the menu, so you may need to scroll.
3. Click **Copy code**.

## Putting the new code back

1. Copy the whole code block from the chat.
2. In the Tree view, right-click the old screen and choose **Delete**. You are on a copy, so this is safe. Delete first, then paste, so the names stay the same.
3. Click another screen in the Tree view and press **Ctrl + V**. (No other screen? Add a blank one first.)
4. The new screen lands below the others. If it was your first screen, right-click it and choose **Move up** until it is back on top.
5. Click **Save**, refresh the page, and test every button.

Do one screen at a time. If the AI chat cuts the code off halfway, say "carry on from where you stopped".
