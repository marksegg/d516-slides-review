# d516 review: Financial Aid FAFSA slides

task id: 698e3f0e5582ab659dc2d516  
reviewer: mark shi, 2026-04-06  
ubuntu, screenshot-only, opus 4.6

---

## verdict: good to send. 2/4 pass. two different genuine failure modes.

gold file verified correct with python-pptx. both failures are real model errors confirmed at the property level (not verifier artifacts). runs 3-4 pass clean.

---

## task

format 3 slides in a Financial Aid FAFSA presentation:
- slides 3, 4, 5: center title, bold, 36pt
- slide 3: italicize "How do I apply?", indent last 2 questions as sub-bullets
- slide 4: bold "Grants"/"Work-study"/"Loans"/"Scholarships", underline "Grants"
- slide 5: background #F2F2F2, append "Review eligibility requirements" to speaker notes

---

## gold file verification

checked every property with python-pptx:

| requirement | gold value | correct? |
|-------------|-----------|----------|
| slide 3 title 36pt bold centered | 36pt, bold=True, CENTER | yes |
| "How do I apply?" italic | italic=True | yes |
| last 2 questions as sub-bullets | level=1 | yes |
| "Grants" bold + underlined | bold=True, underline=True | yes |
| "Work-study"/"Loans"/"Scholarships" bold | bold=True | yes |
| slide 5 background | SOLID #F2F2F2 | yes |
| slide 5 notes | ends with "Review eligibility requirements" | yes |

---

## failure 1 (run 1): bold lost during undo cascade

the model applied bold to the slide 3 title early on. later, while fixing sub-bullet indentation, it used Ctrl+Z multiple times. the undo cascade silently reverted the bold. the model didn't notice.

python-pptx confirms: slide 3 title bold=False in model output, bold=True in gold. size (36pt) and alignment (CENTER) are correct. everything else across all 3 slides matches gold.

at step 126, the Properties panel shows the B button is NOT pressed. but the model says "appears to be pressed" and declares success.

### step 126: Properties panel shows bold is OFF (look at B button in Character section)

![run1 hallucination](https://raw.githubusercontent.com/marksegg/d516-slides-review/main/screenshots/run1_hallucination_step126.png)

### run 1 final state

![run1 final](https://raw.githubusercontent.com/marksegg/d516-slides-review/main/screenshots/run1_final.png)

---

## failure 2 (run 2): sub-bullets indented too deep

the model correctly applied bold this time. but the last two questions ("What happens next?" and "Where can I get more info?") are at indent level=2 instead of level=1.

the task says "indent as sub-bullets" which means one level. the model pressed Tab one too many times.

python-pptx confirms: level=2 in model output, level=1 in gold. bold=True (correct), 36pt (correct), CENTER (correct). everything else matches.

### run 2 final state

![run2 final](https://raw.githubusercontent.com/marksegg/d516-slides-review/main/screenshots/run2_final.png)

---

## passing run (run 3): solvability

![run3 final](https://raw.githubusercontent.com/marksegg/d516-slides-review/main/screenshots/run3_final.png)

---

## python-pptx property comparison

```
             GOLD          RUN_1         RUN_2         INITIAL
slide 3 title:
  bold       True          False         True          False
  size       36pt          36pt          36pt          40pt
  align      CENTER        CENTER        CENTER        None

slide 3 sub-bullets:
  level      1             1             2             0

slide 3 "How do I apply?":
  italic     True          True          True          None

slide 4 "Grants":
  bold       True          True          True          False
  underline  True          True          True          None

slide 5 title:
  bold       True          True          True          False
  size       36pt          36pt          36pt          (inherited)
  align      CENTER        CENTER        CENTER        None

slide 5 bg:
  color      #F2F2F2       #F2F2F2       #F2F2F2       None

slide 5 notes:
  ends w/    "Review..."   "Review..."   "Review..."   (no)
```

run 1 differs from gold ONLY on slide 3 title bold.
run 2 differs from gold ONLY on slide 3 sub-bullet indent level.

---

## files for manual inspection

download from `synth-task-gen`:
```
results-final/ubuntu/claude_computer_use/screenshot/claude-opus-4-6/libreoffice_impress/698e3f0e5582ab659dc2d516/
  run_1/assets/Financial_Aid_FAFSA.pptx      (model output, bold missing)
  run_1/assets/Financial_Aid_FAFSA_Gold.pptx  (gold reference)
  run_1/assets/initial_Financial_Aid_FAFSA.pptx (starting state)
  run_2/assets/Financial_Aid_FAFSA.pptx      (model output, indent too deep)
```

also downloaded locally at: `review_tasks_Apr6/d516_evidence/`
- gold.pptx
- run1_model_output.pptx
- run2_model_output.pptx
- initial.pptx
