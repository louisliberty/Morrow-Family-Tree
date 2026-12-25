# Morrow Family Tree

An interactive family tree. The page is `index.html`; the names are in `tree.json`.

## How edits work

1. A relative taps a person, types the change (name, spouse or a new child) and taps **Save**. Only they see it so far.
2. They choose **Send for approval** and text or email the link to the owner.
3. The owner opens the link, reviews the changes, copies the updated tree, and pastes it over `tree.json` on GitHub. The site updates about a minute after the commit.

Every past version is in the repository's commit history.

## Turning the site on

Settings › Pages › Deploy from a branch › `main` and `/ (root)` › Save.

## Privacy

The page asks search engines not to list it, but anyone who has the link can open it, and a public repository's files and history can be read by anyone. Avoid adding birth dates, addresses or other private details.
