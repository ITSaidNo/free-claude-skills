# Ugly App Fixer

A free Claude skill that gives an ugly Power App a clean new look, without changing what it does.

![The same Power App before and after](before-and-after.png)

## Pick your way

| | Way 1: Claude does it all | Way 2: Copy and paste |
|---|---|---|
| **Good for** | Your own computer | A work computer where you can't install anything |
| **You need** | The Claude app with a paid plan, plus two free Microsoft downloads | Any AI chat your workplace allows |
| **Start here** | Keep reading | [Open the copy-and-paste version](PASTE-THIS-PROMPT.md) |

**Always work on a copy of your app.** In Power Apps, click the arrow next to Save, choose **Save as**, and give it a new name.

## Way 1

### Step 1: Add the skill to Claude

1. Open [ugly-app-fixer.zip](ugly-app-fixer.zip) and click the **Download** button. Don't unzip it.
2. In the Claude app, open **Settings**, then **Capabilities**, and switch on **Code execution and file creation**.
3. Click **Plugins** on the left, then **Add**, then **Upload plugin**, and choose the zip.

See **Customize** on the left instead? Click it, then **Skills**, the **+** button, **Create skill**, and **Upload a skill**.

### Step 2: Connect Claude to Power Apps (once)

1. Install Microsoft's free [.NET SDK](https://dotnet.microsoft.com/download), version 10 or later.
2. In the Claude app, click **Code** and choose an empty folder.
3. Send these two messages, one at a time:

```text
/plugin marketplace add microsoft/power-platform-skills
```

```text
/plugin install canvas-apps@power-platform-skills
```

4. Open the **copy** of your app in Power Apps. Go to **Settings**, then **Updates**, and switch on **Coauthoring**.
5. Copy the address from the top of your browser. In Claude, send `/configure-canvas-mcp` and paste the address when it asks.

### Step 3: Ask for the makeover

```text
My Power App looks terrible and people at work hate filling it in.

Use the ugly app fixer skill to give it a makeover. Every button has to keep working exactly the way it does now.

This is a copy, so it is safe to change. Put the finished version straight into Power Apps.
```

Then click every button yourself before anyone else uses it.

## If something goes wrong

| What you see | What to do |
|---|---|
| Boxes hidden behind white panels | Tell Claude: *Send exactly the same version again.* |
| "Read-only" | Click **Override**, save, leave with **Back**, then open the app again |
| Other people still see the old app | That's normal. They see the new one after you click **Publish** |

Keep the app open in one browser tab only, and leave it with the **Back** button at the top left.

## Want to read it first?

[SKILL.md](SKILL.md) is the whole skill, in plain English. There's no hidden code in it.

Please use accounts your workplace allows, and keep private company data out of AI tools. Not affiliated with Microsoft or Anthropic.
