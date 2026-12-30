<p align="center">
  <a href="https://scudlen7.github.io/dev-AI-edu-product/">
    <img src="assets/cover.png" width="100%" alt="AI GeoGebra. Open the course presentation in Chinese.">
  </a>
</p>

<p align="center">
  <strong><a href="https://scudlen7.github.io/dev-AI-edu-product/">View the slides</a></strong> · <a href="https://47.123.3.22/">Try the live app</a> · <a href="https://github.com/Scudlen7/AIGeoGebra">Application source</a> · <a href="README.md">中文</a>
</p>

<p align="center">Minghua Yan · East China Normal University · Intelligent Education Product Development</p>

## The assistant said EQ and EP were equal. It had only measured EQ.

I asked AI GeoGebra to draw a parallelogram and its diagonals, then asked two follow-up questions about the same construction. GeoGebra ran 19 commands across the three turns. The final answer claimed **EQ = EP**.

The last command, `s1 = Segment(E, Q)`, measured just one segment. I calculated EP from the coordinates, replayed the original commands in GeoGebra, and measured EP independently.

| Segment | Evidence | Approximate length |
| --- | --- | ---: |
| EQ | Reading from the original session | 1.726 |
| EP | Coordinate calculation and a second measurement | 3.021 |

[Open the presentation](https://scudlen7.github.io/dev-AI-edu-product/), press <kbd>O</kbd>, and select slide 8 to inspect the original answer, all 19 commands, and the calculation. The slides and most of the app are in Chinese.

## From a classroom prototype to a working math tool

The original prototype used scripted examples. The [live app](https://47.123.3.22/) accepts questions in Chinese, images, and PDFs. The model calls GeoGebra to construct objects and read measurements. Students can drag a point and keep asking questions about the same drawing.

The six modes are Geometry, 3D, Graphing, Probability, Scientific, and CAS. For a quick example, choose **圆中的直角 → 课堂演示** on the home page. Move P along the semicircle and see which angles change and which stays fixed. This activity requires neither an account nor a model call.

I defined the requirements, designed the approach, and verified the results. AI assisted with implementation. Three problems shaped the project.

- **An undefined intersection.** The perpendicular met the extension of a segment. After the app [reported the undefined coordinates](https://github.com/Scudlen7/AIGeoGebra/blob/e10eda92327f2751aee889e1c9c236c209f52f48/src/board-exec.ts#L225-L233), the assistant used the line through the endpoints.
- **A name collision.** A wrong object name can be corrected while keeping successful steps. If existing objects disappear unexpectedly, the app tries to [restore the previous snapshot](https://github.com/Scudlen7/AIGeoGebra/blob/e10eda92327f2751aee889e1c9c236c209f52f48/src/chat.ts#L238-L262).
- **An edit without a new message.** The app [listens for changes on the board](https://github.com/Scudlen7/AIGeoGebra/blob/e10eda92327f2751aee889e1c9c236c209f52f48/src/App.tsx#L289-L292) so a saved session can retain both the original conversation and the latest drawing.

### Slides 9–10 · Two versions, the same 100 problems

The EQ and EP example came from a separate session. To see how often the explanation went wrong, I tested both versions on [the same 100 held-out problems](https://github.com/Scudlen7/AIGeoGebra/blob/abc6a00fae951eb47ee31e96ff665bc76cf60bde/tests/eval/conclusions.md). The default agent passed the board checks on 78 problems. Eight of those explanations contained errors, leaving **70** that passed both checks. Slide 9 shows all eight examples.

The candidate used **26.39%** fewer tokens per problem and passed both checks on **68** problems. This run left too much uncertainty about quality for me to switch versions. Open **六项指标详情** on slide 10 for the six metrics and their denominators. I reviewed false claims of completion after the run. The [public data](https://github.com/Scudlen7/AIGeoGebra/blob/abc6a00fae951eb47ee31e96ff665bc76cf60bde/tests/eval/agent-conclusions.csv) has no label for these claims.

## Presenting and offline use

The 11 slides take about six minutes. Slide 4 opens the platform in a new tab for a two-to-three-minute live demo. Return to the slides and press <kbd>→</kbd> to continue.

| Action | Keys |
| --- | --- |
| Navigate / open the outline | <kbd>←</kbd> <kbd>→</kbd> / <kbd>O</kbd> |
| Full screen / close a dialog | <kbd>F</kbd> / <kbd>Esc</kbd> |
| Notes / separate presenter window with timer | <kbd>N</kbd> / <kbd>P</kbd> |

**Offline use.** Open [docs/index.html](docs/index.html), choose **Download raw file** in GitHub’s file toolbar, then open the HTML in a browser. Fonts, screenshots, notes, and code excerpts are embedded. The live platform and links to GitHub require a connection.

**Repository layout.** GitHub Pages serves `/docs` on `main`. The [root index.html](index.html) retains the original static prototype and its simulated data. See the [application repository](https://github.com/Scudlen7/AIGeoGebra/blob/main/README.en.md) for setup and deployment.

[MIT license](LICENSE)
