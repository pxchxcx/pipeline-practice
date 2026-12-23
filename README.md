# pipeline-practice

A tiny project for learning test → build → deploy. The repo and page are public: put nothing private or work-related here.

- `site/index.html`: the "app", one web page.
- `.github/workflows/deploy.yml`: the pipeline.

## 1. Put it on GitHub

Run these in this folder:

```bash
git init -b main
git config user.email "$(gh api user --jq '"\(.id)+\(.login)@users.noreply.github.com"')"
git add -A
git commit -m "First version"
gh repo create pipeline-practice --public --source=. --push
```

The `git config` line uses GitHub's private email address for this repo only, so your real one does not appear in public commits.

## 2. Turn on Pages

The first run shows a red `deploy`. That is expected: Pages is not on yet.

1. On GitHub: **Settings → Pages → Source → GitHub Actions**.
2. **Actions** tab → open the run → **Re-run jobs → Re-run failed jobs**.
3. When all three jobs are green, click the link in the `deploy` box.

## 3. Deploy a change

Edit the `<p>` text in `site/index.html`, then:

```bash
git commit -am "Change the text" && git push
```

Watch the Actions tab, then refresh the page.

## 4. Break it on purpose

Change `<h1>Hello</h1>` to `<h1>Goodbye</h1>`, commit and push. `test` goes red, `build` and `deploy` are skipped, and the old page stays live.

## 5. Undo it

```bash
git revert --no-edit HEAD && git push
```

All three go green again.

## Finished?

Delete the repo at the bottom of **Settings**, which also takes the page down.
