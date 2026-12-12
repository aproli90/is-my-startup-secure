# Firebase

The Firebase web config (API key, project id) is public by design. Security lives in the rules files and in the functions. Read the rules **as deployed**: the repo copy may be stale. If you can, compare `firestore.rules`, `storage.rules` and `database.rules.json` in the repo with the deployed rules in the console or with `firebase firestore:rules` tooling the user already has. If you cannot see the deployed copy, say so.

## Firestore rules

- `allow read, write: if true;` on any path is a door that needs nothing.
- `allow read, write: if request.auth != null;` means "anyone who can sign up". If email signup or anonymous auth is on, that is anyone. Rate by what the collection holds.
- A rule that trusts a field in the document the user can write (`resource.data.role == 'admin'`, `request.resource.data.ownerId`) without checking `request.auth.uid` or a custom claim is a self-promotion path.
- Look for collection-group rules (`match /{path=**}/...`) that open more than intended.
- Expired test-mode rules (`if request.time < timestamp.date(...)`) are a sign the rules were never written; read what replaced them.

## Realtime Database rules

- `".read": true` or `".write": true` at the root or on a data path is a door that needs nothing.
- `"auth != null"` has the same caveat as above.

## Storage rules

- `allow read, write: if true;` or `if request.auth != null` on paths holding private files is Critical.
- Check that writes limit file size and content type where the product serves those files to others.

## Cloud Functions

- HTTP functions (`onRequest`) have no built-in caller check. Read each one for a token check (`verifyIdToken`), a signature check, or a shared secret.
- Callable functions (`onCall`) receive `context.auth` / `request.auth` but do not require it. Read whether the function checks it.
- App Check reduces abuse; it is not an authorisation check. Do not count it as one.
- A function that spends money without a caller check is at least Medium.

## Auth

- Which sign-in methods are on? Is anonymous auth on?
- Are roles stored as custom claims (set only by the server) or in a document the user can write?
