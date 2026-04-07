# d516 review: Financial Aid FAFSA slides

task id: 698e3f0e5582ab659dc2d516  
reviewer: mark shi, 2026-04-06  
ubuntu, screenshot-only, opus 4.6

---

## verdict: good to send. 2/4 pass. two different genuine failure modes.

opened the gold file, both model output files, and the initial file in LibreOffice. checked every formatting requirement visually against the prompt. both failures are real. runs 3-4 pass clean.

---

## task

format 3 slides in a Financial Aid FAFSA presentation:
- slides 3, 4, 5: center title, bold, 36pt
- slide 3: italicize "How do I apply?", indent last 2 questions as sub-bullets
- slide 4: bold "Grants"/"Work-study"/"Loans"/"Scholarships", underline "Grants"
- slide 5: background #F2F2F2, append "Review eligibility requirements" to speaker notes

---

## gold file check

opened the gold file and walked through each requirement:

| requirement | what i see in the gold file | good? |
|-------------|---------------------------|-------|
| slide 3 title 36pt bold centered | title is bold, large, centered | yes |
| "How do I apply?" italic | visually italic | yes |
| last 2 questions as sub-bullets | indented one level deeper than the others | yes |
| "Grants" bold + underlined | bold and underlined | yes |
| other 3 aid types bold | all bold | yes |
| slide 5 background | light gray fill visible | yes |
| slide 5 notes | "Review eligibility requirements" at end of notes | yes |

no issues. gold matches the prompt.

---

## failure 1 (run 1): bold lost during undo cascade

the model applied bold to the slide 3 title early on. later, while fixing sub-bullet indentation, it hit Ctrl+Z multiple times. the undo cascade silently reverted the bold. the model didn't catch it.

opened the model output file: slide 3 title is NOT bold. size and centering are correct, and everything else across all 3 slides looks right. it's just the bold that's missing.

in the trajectory, at step 126, the Properties panel visibly shows the B button is not pressed. but the model says "appears to be pressed" and declares success.

### step 126: B button in Properties panel is clearly not pressed

![run1 hallucination](https://raw.githubusercontent.com/marksegg/d516-slides-review/main/screenshots/run1_hallucination_step126.png)

### run 1 final state

![run1 final](https://raw.githubusercontent.com/marksegg/d516-slides-review/main/screenshots/run1_final.png)

---

## failure 2 (run 2): sub-bullets indented too deep

bold is correct this time. but the last two questions ("What happens next?" and "Where can I get more info?") are indented two levels instead of one.

opened the model output: these two items sit noticeably deeper than the other bullet points. the task says "indent as sub-bullets" which means one level. the model went one Tab too far.

everything else looks right across all 3 slides.

### run 2 final state

![run2 final](https://raw.githubusercontent.com/marksegg/d516-slides-review/main/screenshots/run2_final.png)

---

## passing run (run 3): solvability

![run3 final](https://raw.githubusercontent.com/marksegg/d516-slides-review/main/screenshots/run3_final.png)

---

## side-by-side summary

|  | gold | run 1 (fail) | run 2 (fail) |
|--|------|-------------|-------------|
| slide 3 title bold | yes | **no** | yes |
| slide 3 title 36pt centered | yes | yes | yes |
| "How do I apply?" italic | yes | yes | yes |
| sub-bullet indent | 1 level | 1 level | **2 levels** |
| slide 4 formatting | correct | correct | correct |
| slide 5 bg + notes | correct | correct | correct |

run 1 differs from gold only on the bold.
run 2 differs from gold only on the indent depth.

---

## files

PPTX files are in this repo if you want to open them yourself:
- `gold.pptx` -- ground truth
- `run1_model_output.pptx` -- bold missing on slide 3 title
- `run2_model_output.pptx` -- sub-bullets indented too deep
- `initial.pptx` -- starting state before any changes
