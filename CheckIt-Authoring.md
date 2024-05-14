## General CheckIt Wiki

If you need to learn or share any general CheckIt information (not specific to
TBIL projects), please use the CheckIt wiki:

https://github.com/StevenClontz/checkit/wiki/

## Workflows to edit CheckIt in Codespaces

### Option A

- PRO: spins up an actual CheckIt viewer
- CON: very slow when images are involved

When authoring a CheckIt outcome, run the following line in a Terminal
to spin up a fresh preivew or a specific outcome:

```
python scripts/bank/preview_outcome.py
```

(When prompted, enter the slug for the outcome you wish to preview.)

### Option B

- PRO: Reasonable-ish speed for authoring/previewing images
- CON: Lots of work and extra steps to get to that point

Set up JupyterLab to run the CheckIt Dashboard in your browser.

TODO