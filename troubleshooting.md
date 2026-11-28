# Activity 2: Why contact.html was missing

The file was changed locally, but it was never staged. `git status` showing `modified: contact.html` means Git sees edits to a tracked file; a push only sends commits, and those edits were not part of a commit.

```sh
git add contact.html
git commit -m "Add contact page"
git push
```

Staging records the intended change for the next commit. Then committing saves it in the branch history, and pushing sends that commit to GitHub. If the page is genuinely new and untracked, `git status` normally says `untracked`; `git add contact.html` stages it in that case too.
