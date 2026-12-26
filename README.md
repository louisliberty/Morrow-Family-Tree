# Morrow Family Tree

An interactive family tree at https://louisliberty.github.io/Morrow-Family-Tree/

## How changes work

- **Add a person** suggests someone new: their name, whether they are a child or a spouse, and of whom.
- Relatives tap a person, type a change and their own name, then tap **Send for approval**. No account is needed.
- The owner signs in with **Owner sign in**. People with a request get a red outline; tapping one shows the request with **Approve** and **Decline**.
- The owner's own edits go live right away. **Past changes** goes back to an earlier version.

## Where things are kept

- `index.html` is the whole page.
- The current tree, requests and past versions are in the Firebase project `morrow-family-tree` (Firestore).
- `tree.json` is the original tree. It is used until the first approved change, or if the database cannot be reached. Editing it later does not change the site.
- `firestore.rules` is a copy of the access rules. The working copy, with the owner's email, is in the Firebase console.

## Privacy

The page asks search engines not to list it, but anyone with the link can view the tree, and this repository is public. Avoid adding birth dates, addresses or other private details.
