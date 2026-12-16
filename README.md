# Worksheet Maker

A printable math worksheet generator with two worksheet types:
- **Earn & Shop**: students solve problems to earn money, then "shop" on page 2.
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
