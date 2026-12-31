# Lab 6 — Answers

## Question 1
`compare` finds the salt inside the hash itself. A bcrypt hash such as `$2b$12$...` stores the algorithm, the cost (12), the salt and the hash together. `compare` reads the salt from `a`, hashes the password with it, and compares the results.

## Question 2
Without `await`, the status was `200`: a wrong password logged in as the admin. `bcrypt.compare` returns a Promise, so the value tested was the Promise and not `true` or `false`. A Promise is an object, and every object is truthy.

## Question 3
If the two answers were different, an attacker could discover which emails are registered (user enumeration) and then attack those accounts.

## Question 4
The attributes are `Path=/`, `Expires=...`, `HttpOnly` and `SameSite=Lax`.

- `HttpOnly` stops JavaScript from reading the cookie, so an XSS attack cannot steal the session ID.
- `SameSite=Lax` stops the cookie from being sent with POST or DELETE requests coming from another site, which blocks CSRF.

## Question 5
`/me` answers `401`. Saving the file restarts the server, and sessions are kept in the server's memory, so they are lost (the users array is reset too). In a real application, sessions and users are stored in a database or a store such as Redis, which survives restarts.

## Question 6
`ownerId` comes from `req.user.id`, which `requireAuth` found from the session. It must never come from `req.body`, because the client can write anything there and pretend to be someone else. The line `ownerId: req.user.id` makes the trick fail: the route never reads `body.ownerId`.

## Question 7
`requireAuth` must come first, then `requireRole("admin")`. `requireAuth` sets `req.user`. If they are swapped, `requireRole` reads `req.user.role` while `req.user` is undefined, and the server answers `500`.

## Question 8
`DELETE` must also allow a student to delete their own events. `requireRole` only knows the user's role, not who owns this particular event, so the ownership check has to be done in the route after finding the event.

## Question 9
With `origin: "*"` and credentials, any website could send requests with the user's cookie and read the private answers. The browser therefore requires one exact origin.

## Question 10
With the proxy, the browser only talks to `localhost:5173`, so the page and the API have the same origin. There is no CORS check, and `fetch` sends cookies to its own origin by default.

## Question 11
Both requests answer `403`. Hiding the button and the table in React protects nothing, because anyone can send the request from the Console or with `curl`. Without the ownership check or `requireRole` on the server, Fatou could delete `e1` and read every account.
