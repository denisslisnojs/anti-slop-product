# Security

Most holes in generated apps are rules nobody wrote down, because the demo worked without them. Broken access control leads, then injection and authentication. Write the rules down for each route and table before calling it finished.

This is a minimum, not an audit. Say so when someone asks whether the product is safe.

## Who may do what

- The server checks identity and ownership on every request. Changing an id in the address must not show another person's data.
- Data is closed by default. With Supabase, Firebase and similar, turn on row rules and test them as a second user and as a visitor.
- When you add a route or an action, list the checks its neighbours have and apply the same ones.
- Hiding a button is not a permission.

## Input

- Validate on the server: type, length, range.
- Queries take parameters, never string joining. Escape what you put into HTML.
- Uploads: limit type and size, choose the file name yourself.
- Do not fetch any address a user sends without restricting where it may point.

## Accounts and secrets

- Use an established login library. Never write password hashing or session handling yourself.
- Keys live on the server, in environment settings. Secret files are ignored by git before the first commit. A key that reached git or a browser bundle must be replaced, not only deleted.
- Base64 is not encryption. Session tokens do not belong in localStorage when a cookie can hold them.
- Limit attempts on login, reset, and anything that costs money per call.

## Fixing errors

A CORS, permission or certificate error is information. Find the cause. Never open access to everyone to get past it; if the right fix needs a decision, ask.

A risk you noticed is not handled by a comment. Fix it, or tell the user plainly before they ship.

## Dependencies

- Models invent package names, and attackers can register them. Before adding one, confirm it exists, is the one you mean and is maintained.
- Confirm a method exists in the installed version before relying on it. A call that fails silently looks like it works.
- Prefer the platform or what is already installed.

## Check before shipping

Search the built files for keys. Open every private address while signed out, then as another user. Confirm error pages show no stack traces or queries.
