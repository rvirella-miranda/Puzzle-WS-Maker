# Worksheet Maker

A printable math worksheet generator with two worksheet types:
- **Earn & Shop**: students solve problems to earn money, then "shop" on page 2.
- **WhoDunnit**: a math mystery. Students solve problems, match answers to clues, and cross off suspects, locations and hiding spots until one of each is left. Includes clue pages, a teacher answer key and an alternate-ending page.
- **Bee Maze**: octagon cells joined by honeycomb paths. Students solve each problem and follow the path labeled with their answer from the bee to the hive.

## Topics
73 problem types aligned to Common Core math for Grade 7 (7.RP, 7.NS, 7.EE, 7.G, 7.SP), Grade 8 (8.NS, 8.EE, 8.F, 8.G) and Algebra 1 (N-RN, A-SSE, A-APR, A-CED, A-REI, F-IF, F-BF, F-LE), each with Easy / Medium / Hard levels.

## Put it on GitHub Pages
1. Upload `index.html` and the `banks` folder to a repository.
2. Settings → Pages → Deploy from branch → `main` / root.

## Question banks (.json)
Upload a bank with **Upload .json file(s)**, or type its path (e.g. `banks/graphs-and-pictures-sample.json`) and click **Load**.
Each question needs `answer` plus at least one of `text`, `graph`, or `image`. Optional: `label`, `level` (1–3).
Images can be a path in your repo (e.g. `images/triangle.png`, relative to the JSON file) or a full link.

For mazes, a long answer can include a `short` version to show on the maze paths, e.g. `"short": "(x − 5, y − 3)"`.

## WhoDunnit mystery files
Upload a mystery `.json` under **Question banks** (or type `mysteries/unit-4-coffee-caper.json` and click Load).
A mystery file has `suspects`, `locations` (`name`, `doing`), `hidingSpots` (`name`, `clue`, `at`), story text, and optional `questions`
(`text`, `answer`, `choices` = three wrong answers). Use **Download this mystery as .json** in the app to get a ready-made example.

Or write a mystery right in the app: pick WhoDunnit, click **Write my own mystery**, and fill in the story, suspects, locations and hiding spots. The problems, answers, wrong answers and clues are generated for you.

Your own typed problems can include wrong answers (`question | answer | wrong | wrong | wrong`) and a picture (Add a picture to one of your problems).
