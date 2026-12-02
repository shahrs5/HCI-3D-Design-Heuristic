# Results and key findings

> **Status: data collection in progress. These are preliminary findings from 1 participant.**
> One person can't show what is typical. Treat everything below as early signals to check in later sessions, not conclusions.
> The detailed tables are generated automatically: [`analysis/results.md`](analysis/results.md).

## Data so far

| | |
|---|---|
| Completed evaluations | **1** |
| Participant | p1: blind or low-vision screen-reader user |
| Condition | OpenSCAD + Claude (no ChatGPT sessions yet) |
| Instrument | The 20-item checklist, via the Google Form ([how it was made](evaluation-app/google-form/create-form.gs)) |

### Mean severity by category (0 = no problem, 4 = catastrophe)

| Category | Mean | Items rated (others "Not sure") |
|---|---|---|
| H1 Agent Interface | 1.50 | 2 of 4 |
| H2 Agent Operation | 1.00 | 4 of 4 |
| **H3 User Operation** | **2.67** | 3 of 4 |
| **H4 Help & Recovery** | **2.67** | 3 of 4 |
| H5 Adaptability & Personalization | 2.00 | 2 of 4 |

### Most severe problems (rated 3 or 4)

| Item | Rating |
|---|---|
| H4.2 The user can undo or revert a bad edit | **4 (catastrophe)** |
| H4.3 There is a non-visual way to check the model matches the request | **4 (catastrophe)** |
| H5.3 Output can be inspected in more than one non-visual way | **4 (catastrophe)** |
| H1.3 Model previews have a text alternative | 3 (major) |
| H3.1 Every function works by keyboard alone | 3 (major) |
| H3.4 The user can interrupt or cancel the agent | 3 (major) |

## Key findings (preliminary)

1. **Checking the result is the biggest barrier.** The three catastrophe ratings all concern
   verifying or inspecting the 3D model without sight (H4.3, H5.3), plus the major rating on text alternatives for the preview (H1.3).
   The participant's comment: *"He should tell what it drew so the person can know what he built without seeing."*
   This supports the project's starting point that verifying spatial output non-visually is the core gap in AI-assisted 3D design.

2. **The conversation itself worked.** The AI's replies were readable with a screen reader (H1.1 = 0), it said what changed after each
   request (H2.2 = 0: *"This is actually good. They get live feedback"*), the edit sequence could be reviewed (H2.3 = 0), and it worked with the participant's
   screen reader (H5.1 = 0). In other words, the **chat** part of the workflow was accessible, and the problems began with the **3D** part.

3. **Moving between separate tools costs effort.** Keyboard operation was rated a major problem (H3.1 = 3) because the code has to be copied
   from the chat into OpenSCAD: *"Copy paste to be done by keyboard. If ai was integrated into openscad then it would've been easier."*
   Integrating the AI into the design tool is a concrete design recommendation.

4. **Recovering from mistakes is hard.** Undoing a bad edit was a catastrophe (H4.2 = 4) and interrupting the agent was a major problem (H3.4 = 3).
   With a separate chat and editor, there is no single place to undo changes to the model.

5. **The participant believed the model was correct, even though they rated the means of checking it as a catastrophe.**
   This is the "confident but unverified" risk the study is designed to detect.
   Whether the model was *actually* correct still needs the researcher's own measurement (`analysis/actual_correctness.csv`).

6. **Some checklist items may need rewording for blind auditors.** 6 of 20 items were answered "Not sure / does not apply":
   H1.2 (labels), H1.4 (colour), H3.3 (focus), H4.1 (error announcements), H5.2 (detail control) and H5.4 (settings persistence).
   Several describe visual or technical interface properties that are hard to judge without sight or without a definition.
   *Vibe Check* reported the same pattern and reduced unclear ratings by refining wording, so these items are candidates for rewording.

## What is still needed before final conclusions

- [ ] More participants (both blind screen-reader users and blindfolded sighted pilots)
- [ ] Sessions in the **ChatGPT** condition, to compare ChatGPT with Claude
- [ ] The researcher's measurement of each final model, to compare what participants believed with what was true
- [ ] Re-run the analysis and update these findings (steps below)

## How to update the results

1. Open the **Rate the 3D design tool (responses)** Google Sheet → **File → Download → Comma-separated values (.csv)**.
2. Save it as `analysis/responses.csv`. This file isn't committed, because it holds raw participant data.
3. Optionally, create `analysis/actual_correctness.csv` with the columns `participant_code,actual` (`Correct` or `Incorrect`).
4. Run `python3 analysis/analyze.py`. It rewrites [`analysis/results.md`](analysis/results.md), with tables per item, per category,
   ChatGPT vs Claude, belief vs reality, and every comment.
5. Update the key findings above to match.
