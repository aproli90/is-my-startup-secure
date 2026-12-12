# Closing a door

Only do this after the user asks for a specific fix. A review never closes anything on its own.

The risk in fixing security holes at a startup is not the hole; it is breaking the product while closing it. A screen, bot or job that used the open door stops working, and nobody notices until a customer does. So every fix follows the same order, and one caller at a time.

## The order

1. **Call the real product path and save a successful result.** Use the screen, bot or job that uses this door, the way it is used today.
2. **Change that caller so it can pass the new check.** The new check has to be one that caller can already send, or can send after a small change.
3. **Call it again.** Ship only if it still returns the same kind of result.
4. **Then close the old door.** A call with no check should now fail. Try it once and record that it fails.
5. **Leave the next caller alone until this one is proven.**

## Picking the check each caller can send

| Caller | A check it can already send |
|---|---|
| A browser screen with a signed-in user | The session token it already has |
| A bot or integration that already sends a token on the URL or in a header | That token, now required and verified |
| A server, job or another backend function | A server key or shared secret stored as a secret it already reads |
| A hosted function that cannot sign cloud requests (for example a Supabase edge function calling AWS) | A dedicated credential that may invoke only that one function, stored as a secret the function already reads. Do not widen an existing credential used for something else |
| A webhook from a provider | The provider's signature, verified with its library |

## Things not to do

- Do not require a cloud login on a URL while a caller still uses a plain web request to reach it. Move that caller to the signed SDK call first.
- Do not make a file store private until the screens that load its files use a signed link.
- Do not revoke a database grant until the job or server path that still needs it is found, including jobs that run as the database owner.
- Do not lock every public URL at once. Name the screens first.
- Do not rotate a leaked secret before the code that needs the new one is ready to receive it; plan rotation as its own step with the user.

## After the fix

Update only **Effort to fix** and **Status** in the report row. What an attacker needs and the impact stay as the original hole, so the history stays honest. Mark it 🟢 Fixed only after you have read the closed door yourself.
