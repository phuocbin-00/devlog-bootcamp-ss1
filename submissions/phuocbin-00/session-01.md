# Session 01 - Deep diving in Cardanno

- Student: <full name> Nguyễn Hữu Trường Phước
- GitHub: (https://github.com/phuocbin-00)
- Submitted: 2026-12-17
- Commit: <URL>https://github.com/phuocbin-00/devlog-bootcamp-ss1/commit/a4df7d01bccc165b5aed3b1f5ecf27722e33411b

## 1. Summary

What did you learn in this session?
Overview about blockchain cardano. The construction of a block. Ouroboros Poros
## 2. Topic notes

Answer the session questions in your own words. Use links for external sources.

## 3. Work completed

List the commands, steps, code, or experiments you performed.

Steps I performed to prepare my submission:

1. Created a private repo `devlog-bootcamp-ss1` on GitHub.
2. Cloned the sample repo to my machine.
3. Changed the `origin` remote to my own repo.
4. Created the folder `submissions/phuocbin-00` and copied the template to `session-01.md`.
5. Filled in the devlog, committed, and pushed to GitHub.

```text
git clone https://github.com/vantuann205/dev-lock-bootcamp.git
cd dev-lock-bootcamp
git remote set-url origin https://github.com/phuocbin-00/devlog-bootcamp-ss1.git
git remote -v
mkdir submissions\phuocbin-00
copy templates\session-devlog.md submissions\phuocbin-00\session-01.md
git add submissions/phuocbin-00/session-01.md
git commit -m "[S01] add devlog - @phuocbin-00"
git push -u origin main
```
```text
Paste important commands or output here.
```

## 4. Evidence

| Task | Evidence URL | What it proves |
| --- | --- | --- |
| <task> | <URL> | <result> |

## 5. Blockers

- **`fatal: not a git repository` error:** I ran `git remote -v` while in `C:\Users\Admin` (outside the repo folder). Fix: cloned the sample repo and ran `cd dev-lock-bootcamp` before using any Git commands.
- **Mistyped the remote command:** I pasted the placeholder `<username>/<repo-cua-ban>` literally and typed `git remote -https://...` by mistake, so Git printed its usage help. Fix: replaced the placeholder with the real URL and ran a single `git remote set-url origin ...` command.
- **Remote not updated in the new folder:** after cloning again, `git remote -v` still showed the sample repo. Fix: re-ran `set-url` and verified with `git remote -v`.

Next step: confirm the file appears on GitHub and add the instructor as a collaborator.
What failed, what error appeared, and what will you try next?

## 6. Takeaway

One short paragraph connecting this session to the next one.
