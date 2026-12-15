# Reveal and adjudicate

In an **assisted verification** package, each field starts with its AI answer and evidence collapsed. Click **Show AI answer and source evidence** once to inspect the proposal, then choose Correct, Revise or Unclear. This changes presentation only; the proposal is already present in an assisted package.

An **independent review** package still excludes AI proposals and other reviewers' feedback from `data.js`. Do not send a coordinator package to independent reviewers before their returns are complete.

After collecting returns, build the coordinator's comparison and adjudication package:

```bash
python3 review-evidence-workflow/scripts/review_workflow.py compare /path/project \
  --returns /path/reviewer-a.json /path/reviewer-b.json \
  --out /path/comparison-v1.json
python3 review-evidence-workflow/scripts/review_workflow.py build-adjudication /path/project \
  --comparison /path/comparison-v1.json --out /path/adjudication-v1
```

Open `/path/adjudication-v1/ADJUDICATE.html`. The panel shows reviewer returns and evidence beside a collapsed AI proposal and the complete PDF. For each field, a coordinator can retain an eligible assisted proposal, select a submitted independent answer, enter a corrected value with source locations, or leave the item unresolved. Pending fields await the required reviewer returns. Decisions save locally and can be imported again from a matching decisions JSON.

To export, enter the actual authorizer's name and check the authorization box. The file is bound to the exact comparison, codebook, assignment and sources. Finish with:

```bash
python3 review-evidence-workflow/scripts/review_workflow.py finalize /path/project \
  --comparison /path/comparison-v1.json --decisions /path/exported-decisions.json \
  --out /path/ledger-v1.json
```

`finalize` rechecks the comparison and every decision. A saved choice or exported file does not authenticate a person or establish scientific validity. A partial decision set can produce an unresolved ledger; it is not a completed release. The adjudication package contains returned reviewer data and source PDFs, so handle it as coordinator material.
