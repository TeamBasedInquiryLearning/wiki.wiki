## General CheckIt Wiki

If you need to learn or share any general CheckIt information (not specific to
TBIL projects), please use the CheckIt wiki:

https://github.com/StevenClontz/checkit/wiki/

## Workflow to edit/preview a specific outcome

*Clontz note 2023-09-12: the below instructions are what I plan to set up for us,
but I may not get it all done today (and may edit things slightly when I actually
set them up)*

Since several of the authoring tools for CheckIt don't work great outside of
CoCalc, here is how you can author/edit/preview CheckIt content using a GitHub
Codespace.

Open a terminal and run this script to create a "preview" CheckIt bank that
just includes the single existing learning outcome `AB1`. (If you want to create
a new outcome, set it up in the main bank first, then run this command.)

```bash
python scripts/edit_bank_outcome.py AB1
```

This will create a folder `/exercise-preview/outcomes/preview` that contains
the `template.xml` and `generator.sage` files for outcome `AB1`.

You can then edit `template.xml` and `generator.sage` to make changes.
To see the result of these changes, running this command

```bash
python scripts/preview_bank_outcome.py
```

will provide a link where you can see the latest version of the changes
(or will spit out an error if one exists).

Finally, to update the bank, this command will copy your updated changes
to the main bank where they can be committed/pushed (don't forget to do this
on a non-`main` branch!).

```bash
python scripts/update_bank_outcome.py
```