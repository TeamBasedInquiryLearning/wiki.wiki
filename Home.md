## Authoring

The project is set up to use [GitHub Codespaces](https://github.com/features/codespaces)
to supporting authoring within the web browser, or a locally installed VS Code application.

Our codespace is set up to allow the authoring of our web and print targets using
the PreTeXt authoring toolkit described
[in the PreTeXt Guide](https://pretextbook.org/doc/guide/html/tutorial-github.html).

- PreTeXt Cheatsheets:
    - [1](https://pretextbook.org/doc/quickref/quickref-pretext.pdf)
    - [2](https://rellek.net/ptx/cheatsheet/cheatsheet.html)

- Crash course video tutorial (recorded Oct 10): https://youtu.be/dPFCF8GL1aE

## General Workflow
1. **Create a new branch**. 
2. **Make your changes**. Be sure to preview the output.
3. **Commit and pushyour changes**. 

Note: if you receive the error message `Can't push refs to remote. Try running "Pull" first to integrate your changes.`, you forgot to create a new branch. See [below](https://github.com/TeamBasedInquiryLearning/wiki/wiki#how-to-fix-branch-issues) about fixing branch issues.

4. **Create a pull request**. 

See [here](https://github.com/TeamBasedInquiryLearning/wiki/wiki/Detailed-Authoring-Instructions-Using-Codespaces) for detailed instructions with screenshots of how to do this in Codespaces.

## Building exercise bank

Currently CheckIt is not set up to work with Codespaces, but the bank can still be
built.

```bash
python scripts/bank/build.py
```

## Deploying to the public

These steps should be followed from the `main` branch only to ensure
only the accepted changes to the book are deployed to the public
at <http://linear.tbil.org>.

1. `build web` target using PreTeXt
2. `build print` target using PreTeXt 
2. `build slides` target using PreTeXt 
4. Build bank using `python scripts/bank/build.py`
    - One liner: `pretext build web && pretext build print && pretext build slides && python scripts/bank/build.py`
5. `deploy` using PreTeXt
    - `pretext deploy --stage-only` can be used to stage what deployment will look like in `output/stage`
    - Then use `pretext view` and navigate to `/output/stage/` to see what that will look like

## How to fix branch issues

If you accidentally make updates to the `main` branch, after pushing you will get the error message
`Can't push refs to remote. Try running "Pull" first to integrate your changes.`

To fix this, open the Terminal and
enter this line, changing `my-new-branch` to something appropriate. 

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