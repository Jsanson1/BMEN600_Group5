# Building the paper

The paper was drafted in this repository and assembled into Word by script. After the build from commit `735cc85` on 23 November 2026, the group finished the text in Word. The submitted paper, "Cross-Cohort Generalization for Parkinson's Gait", is [`report/final/paper.pdf`](../report/final/paper.pdf); the Markdown drafts in `report/final/` hold the text as of the `735cc85` build.

## What the drafts hold

`report/final/` has one Markdown draft per section (`abstract.md`, `introduction.md`, `methods.md`, `results.md`, `discussion.md`, `conclusion.md`, `statements.md`). Only the text between fixed headings goes into the paper; notes for the group sit above it and a table of where each number comes from sits below it. `report/final/sources.md` holds the references added for the final paper (S21 to S32) with how each was checked, and `report/final/ai_use.md` is the full account of AI use that the paper's AI-Assisted Work statement points to.

The drafts cite sources by label, such as [S12]. The numbers are assigned at assembly, in order of first citation, and sources never cited are left out. The references come from the two source tables, `report/midterm/sources.md` and `report/final/sources.md`.

## Assembling the Word file

`python-docx` and `pillow` (in `requirements.txt`) are needed for this step only.

```bash
python scripts/assemble_paper.py -o paper_labelled.docx --template conference-template-letter.docx --commit <graded commit>   # one .docx in IEEE's conference template
python scripts/renumber_docx_citations.py paper_labelled.docx -o paper.docx      # labels to IEEE numbers in order of first citation; uncited entries removed
soffice --headless --convert-to pdf paper.docx                                    # or open paper.docx in Word and save as PDF
python scripts/check_submission.py paper.docx --pdf paper.pdf                     # placeholders, highlighted notes, citation order, figure and table references, repository link, commit ID, and the page the References start on
```

- The template is IEEE's US-letter Word conference template (`conference-template-letter.docx`, from IEEE's conference author templates page), which is not redistributed here. Word saves it in Strict Open XML, which the script converts with LibreOffice before using its styles. Without `--template`, the script creates the template's styles itself, with the same sizes.
- `assemble_paper.py` numbers the figures in order of first mention, places each figure and table after the paragraph that first cites it, keeps any drafting note in square brackets highlighted so that `check_submission.py` reports it, and writes the graded version's commit ID where the drafts say "[to fill at submission]" (a commit cannot hold its own ID).
- The paper's Figs. 1 and 2 are the repository's Figures 4 and 5 (`figures/figure4_feature_checks.png`, `figures/figure5_generalisation.png`), renumbered in order of first mention. The README's [outputs map](../README.md#where-each-output-comes-from) lists every figure and table of the paper with the script that makes it.
