## Authoring

The project is set up to use [GitHub Codespaces](https://github.com/features/codespaces)
to supporting authoring within the web browser, or a locally installed VS Code application.

Our codespace is set up to allow the authoring of our web and print targets using
the PreTeXt authoring toolkit described
[in the PreTeXt Guide](https://pretextbook.org/doc/guide/html/tutorial-github.html).

## General Workflow
1. **Create a new branch**. 
2. **Make your changes**. Be sure to preview the output.
3. **Commit and pushyour changes**. 

Note: if you receive the error message `Can't push refs to remote. Try running "Pull" first to integrate your changes.`, you forgot to create a new branch. See [below](https://github.com/TeamBasedInquiryLearning/wiki/wiki#how-to-fix-branch-issues) about fixing branch issues.

4. **Create a pull request**. 

See [here](https://github.com/TeamBasedInquiryLearning/wiki/wiki/Detailed-authoring-instructions) for detailed instructions with screenshots of how to do this in Codespaces.

## Building slides (linear algebra only)

Slides can be built using the Terminal tab in your Codespace.

```bash
/workspaces/linear-algebra# python scripts/slides.py
```

## Building exercise bank

Currently CheckIt is not set up to work with Codespaces, but the bank can still be
built.

```bash
/workspaces/linear-algebra# python scripts/bank.py
```

## Deploying to the public

These steps should be followed from the `main` branch only to ensure
only the accepted changes to the book are deployed to the public
at <http://linear.tbil.org>.

1. `build web` target using PreTeXt
2. `build print` target using PreTeXt 
3. Build slides using `python scripts/slides.py` (linear algebra only)
4. Build bank using `python scripts/bank.py`
    - One liner (LA): `pretext build web && pretext build print && python scripts/slides.py && python scripts/bank.py`
    - One liner (calc): `pretext build web && pretext build print && python scripts/bank.py`
5. `deploy` using PreTeXt
    - `pretext deploy --stage-only` can be used to stage what deployment will look like in `output/stage`

## How to fix branch issues

If you accidentally make updates to the `main` branch, after pushing you will get the error message
`Can't push refs to remote. Try running "Pull" first to integrate your changes.`

To fix this, open the Terminal and
enter this line, changing `my-new-branch` to something approriate. 

```bash
BRANCH=my-new-branch
```

Then copy-paste the following lines into the Terminal to fix your Git history:

```bash
git stash
git branch $BRANCH
git reset --hard origin/main
git checkout $BRANCH
git stash pop
```