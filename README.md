# ARC

An idea generator for architects at the very start of a project. Group project for MGMT6114, Creative Idea Generation with AI.

**Open it:** https://rizwankhanmk.github.io/ARC/

## What it does

ARC walks an architect through five steps:

1. **Ask.** Nine quick questions about the site, the building and the direction.
2. **Ideas.** Two starting versions, "By the brief" and "Bolder", or your own. Four moves develop the one you pick: change the goal, drop a rule, combine the two, borrow from elsewhere. Every version is kept.
3. **Check.** Is it new? Would it suit the firm? Does it fit the site? What is fact and what is a guess?
4. **Better.** One weak spot and one fix. You decide whether to use it.
5. **Build.** An editable brief (Builder, Users, Idea, Limits, Deliver), then a concept board: site plan, bubble diagram, and a view by day, at night and in rain.

## Where it stands

- This is version **ARC1**: the front end only.
- **Everything runs on sample data.** No real AI is connected and nothing is sent anywhere.
- One sample case works: a primary school. The firms are made up.
- It is built for a Mac-sized screen. It works on a phone, but that is second-best.

## How to run it

Open `index.html` in any browser. There is nothing to install. The whole app is that one file.

## How to change something

1. Edit `index.html`. The sample content (questions, ideas, moves, fixes) sits at the top of the `<script>` section, under "Sample data".
2. Open the file in a browser and click through all five steps to check it still works.
3. Commit with a short message saying what you changed and why.

Please keep to the rules the design follows: one main button per screen, plain words, and never show technique names (such as SCAMPER or TRIZ) to the user.

## What comes next

Connecting a real AI behind each step. That is not started yet.
