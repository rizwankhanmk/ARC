# Bot the Builder

An idea generator for architects at the very start of a project. Group project for MGMT6114, Creative Idea Generation with AI.

**Open it:** https://rizwankhanmk.github.io/ARC/

## What it does

The architect makes the first move. Bot pushes it further, argues back, and draws the one you choose. There are four screens:

1. **Welcome.** One button: start as a guest.
2. **Your work.** Ideas still growing on the left, saved ideas on the right, by name and by who made them. Saved always shows one live example, so nobody starts on an empty page.
3. **Studio.** A working board with six stages across the top: Discover, Explore, Challenge, Develop, Evaluate, Confirm. Finished stages get a coloured tick, and a score line counts stages, notes and sparks. The brief sits on the left, including the location (with a small map) and the plot size, and folds away once your first move is down so the board gets the room. You write your own first move (six starter tiles can get you going, and you edit the sentence they give you), or add a sketch that Bot reads and keeps in mind for every later step, then Bot adds one idea closer to the brief and one bolder. Four sparks develop any note: flip a limit, borrow from far away, argue against it, combine two. For borrow from far away, you pick the place Bot looks: hawker centre, reef, port, theatre, beehive, ship, or surprise me. After each move Bot adds a short remark, a meter shows how new the picked note is, and a small line suggests the next spark to try. Two sliders steer Bot. You can add more ideas of your own at any time, and they sit on the board like any other note. Open any Bot note to remove it. If you try to draw before playing any spark, the app asks you to test the idea first, though you can draw anyway. When you pick the one to draw, you can say why in your own words, and that reason shows on the Sketch page. Every note stays on the board, joined to the one it grew from.
4. **Sketch.** A picture of the chosen idea by day, at night and in rain, plus a massing model and a section drawn from the day picture when you ask for them, which you can download, with the creative journey from your first move, who did what, a comparison with what a plain AI says for the same brief (you record which of the two is more original), your own score from 1 to 5 for how new it is, how buildable it is and how well it fits the brief, shown beside Bot's guess with the biggest gap called out, a novelty score, whether your firm could build it, what is fact and what is a guess, and one weak spot with a fix. A "Print the idea sheet" button prints the whole run on a page or two: the brief, your first move, every note in order, the picked idea and why, both sets of scores, the comparison and who did what. Choose "Save as PDF" in the print window to keep it as a file.

## Where it stands

- **Bot's ideas are live.** The studio sends your brief and notes to a small server function, which asks an OpenAI model. No key is stored in this repo or in the page.
- **If Bot cannot be reached, the app falls back to prepared lines.** They are written for a school when the brief says school, and in general terms for any other building. It says so in a message, and tags each such note "prepared".
- **The novelty number and Bot's scores are Bot's own estimates**, not outside measures. The architect's scores are kept separately beside them. When Bot is offline its scores are sample values, and the page says so.
- **Pictures are live.** The same server function asks a Google Gemini image model for the day view, then redraws that view at night and in rain. If a picture cannot be made, the sketch screen shows a simple drawing instead.
- **Guest sign-in works. Google sign-in is not connected yet**, so the welcome page offers the guest button only.
- **Saving is per browser.** An idea you save shows only on your own device for now. The one shared example comes from `example.json` in this repo.
- Saving an idea shows a short "Idea complete" message with the stages, notes and sparks used.
- While Bot works, a timer at the top shows how many seconds it has taken.
- There is a daily limit on how much each person, and the whole group, can ask Bot.
- It is built for a Mac-sized screen. It works on a phone, but that is second-best.

## Testing so far

Round one, 13 Dec: a practising architect ran four projects of her own. She asked for a more prominent board, plot size and a real location, and more visuals inside the work. She also never played a spark, which led to the nudge before drawing. Plot size, location with a map, the wider board and the nudge are built. Massing and section views and visual starter prompts were added after that. The section is the image AI's reading of the outside, so the rooms inside are a guess.

## How to run it

Open `index.html` in any browser. There is nothing to install. The whole page is that one file; live answers need an internet connection. The shared example only loads from the web link, not from a file opened on your computer.

## How to change something

1. Edit `index.html`. The sample content (brief, ideas, sparks, fixes) sits at the top of the `<script>` section.
2. Open the file in a browser and click through all four screens to check it still works.
3. Commit with a short message saying what you changed and why.

Please keep to the rules the design follows: one main button per screen, plain words, and never show technique names (such as SCAMPER or TRIZ) to the user.

## What comes next

Google sign-in, ideas saved to a shared database, and two rounds of testing with people outside the group.
