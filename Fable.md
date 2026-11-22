Fable is synced through its **official API**, signed in with your email and password. Heliograph keeps the password so
it can sign in again when the session expires.

## What syncs
| Hardcover | Fable |
|---|---|
| Want to Read / Currently Reading / Read | Want to Read / Currently Reading / Finished |
| DNF (off by default) | Did Not Finish (Fable has no Paused list) |
| Progress | pages or % |
| Rating | as-is |

## Credentials
Enter your Fable **email** and **password** in Settings.

**Signed up with Google or Apple?** Set a password on your Fable account first. Heliograph can only sign in with an
email and password.

Changing the email or password in Settings clears the stored login tokens, which forces a fresh sign-in.

## Linking by hand
Use **Find edition…** and search. Pasting a Fable link isn't supported.

## Environment variables
`HELIOGRAPH__fable__enabled`, `__email`, `__password` (or `__password_FILE`), `__home_url`.
