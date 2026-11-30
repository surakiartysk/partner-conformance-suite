# Decisions

Each entry says what was chosen, why, and what it costs. An entry whose cost
reads "none" has not been examined hard enough.

The suite is being built in stages; this file grows with what is actually
built, not with the plan.

---

## 1. The contract is built from open standards, and carries no brand

The Points Partner API is invented for this repository, but the parts that
did not need inventing are taken from public standards:

- **Signing** follows [Standard Webhooks](https://www.standardwebhooks.com/):
  `webhook-id`, `webhook-timestamp`, `webhook-signature`, HMAC-SHA256 over
  `id.timestamp.body`.
- **Errors** are [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) problem
  documents.
- **Hosts** are under `.example`, which RFC 2606 reserves for exactly this.

There is no product name. An invented brand can collide with a real trademark
nobody thought to search for; "Points Partner API" cannot.

**Cost.** The standard's choices come with it. Standard Webhooks is symmetric
— the provider and the partner hold the same secret — so a partner that wants
to verify with a public key is out of scope, and so is any partner whose
existing integration signs some other way.

## 2. A replayed `webhook-id` is refused, not answered again

Standard Webhooks resends a failed message under the **same** `webhook-id`, so
that the receiver can use it to deduplicate. This spec does not: the provider
gives every attempt a new id, and a partner refuses an id it has already
accepted with `409`.

The reason is that the idempotency of the business operation already has a
home — `reference`, in the body, chosen per operation. Making the id carry it
as well would give a partner two keys to reconcile, and "refuse what you have
seen" is simpler to implement and to test than "replay the stored response".

**Cost.** A deliberate departure from the standard on retries. A partner who
reads the standard rather than this spec will expect resends to reuse the id,
which is why the spec says so in its own words.

## 3. Accepted ids are remembered for twice the tolerance

The first version remembered an id for five minutes, the same as the timestamp
tolerance. That leaves a hole: a request signed close to five minutes **ahead**
of the partner's clock is accepted, and its timestamp stays acceptable until
five minutes after it — ten minutes in all. Once its id is forgotten at five,
a byte-for-byte copy gets through.

So the window is `2 × TOLERANCE_SECONDS`, stated in the spec as a requirement
on the partner, and pinned by a test that moves the clock seven minutes on and
replays a future-dated request.

**Cost.** Twice the stored ids, and a requirement on partners that is easy to
read past. A partner that gets it wrong passes every case except the one that
tests it, which is the point of having that case.

## 4. A reference is unique per partner, across every operation

`reference` identifies one intended operation. Repeating it with the same
payload returns the original transaction unchanged — including the balance as
it stood then — and moves nothing. Repeating it with a **different** payload,
or for a different operation, is refused with `409 reference-conflict`.

Silently returning the first result for a different payload would hide a
caller's bug: they would believe they had redeemed 999 points when they had
not. Refusing is what Stripe does with its idempotency keys, for the same
reason.

**Cost.** The provider must mint a reference per operation. A natural key such
as an order number cannot be reused for an earn and its later reversal; it has
to be decorated, which is one more thing a caller can get wrong.

## 5. Points move in a statement that carries its own guard

A redemption is not "read the balance, check it, write the new one". Two
redemptions of a whole balance arriving together would both read 1,000, both
pass, and both subtract.

Instead each movement is one D1 batch — a transaction — of two statements:

```sql
INSERT INTO transactions (...)
SELECT ... FROM members WHERE tenant = ? AND id = ? AND balance >= ?;

UPDATE members SET balance = balance + ?
 WHERE ... AND EXISTS (SELECT 1 FROM transactions WHERE id = ?);
```

The guard is in the INSERT's WHERE clause, so the second redemption finds the
balance already reduced and inserts nothing; the UPDATE applies only if the row
exists. A reference can be used once and a transaction reversed once because
the database has unique indexes on `(tenant, reference)` and `(tenant,
reverses)` — not because of a lookup that two concurrent requests could both
pass. The lookups are still there, and not only for speed: where the guard
and the lookup would both refuse, the lookup gives the answer that is true. A
repeated redemption after the balance has been spent is the original
redemption, not "insufficient points"; a second reversal after the points have
gone is "already reversed". Without the lookups, the guard would answer first
and say the wrong thing — mutations 27 and 37 in
[mutations.md](mutations.md) show it. The indexes are what make uniqueness
true; the lookups are what make the answers right.

Both races are tested by sending the two requests at once. The redemption test
fails against a read-then-write version of the same code, and the reversal
test fails once the unique index on `reverses` is dropped and only the lookup
is left — so each test is known to depend on the guarantee it names.

**Cost.** The SQL is less obvious than the three-step version, and a lost race
surfaces as a constraint violation that has to be caught and turned into the
answer the winner got. The balance column has no `CHECK (balance >= 0)`,
because the reference partner's buggy versions need to be able to overdraw;
the guard lives only in the statement.

## 6. The reference partner hosts many copies of itself, and never resets one

The suite needs a partner to run against, and its demo needs one per visitor
session, so that two strangers never wait on each other's locks. The reference
partner serves the API under `/{variant}/{tenant}/`, and the suite treats that
whole prefix as a partner's base URL.

A tenant is created by `POST /_provision`, which is **not** part of the spec: a
real partner is set up by its own onboarding. It creates and never resets — a
tenant that exists is refused with `409` and left untouched. If provisioning
could reset a tenant, the suite could quietly put a balance right after a run,
and a real partner offers nothing of the kind. The suite has to restore
balances through the API, as it would anywhere else.

`PROVISION_TOKEN` has no default. Unset, provisioning answers `503`, because a
default would be a token anyone can read in this repository.

**Cost.** A tenant whose balance a failed run has wrecked stays wrecked until it
expires after a day. And a fresh deployment cannot provision anything until a
secret has been set by hand.

## 7. The partner's verifier is pinned to the standard, not to our signer

The provider signs and the partner verifies. If one implementation did both, a
mistake in it — the wrong separator, the body re-serialised rather than taken
as sent — would sign and verify consistently, and every test would pass.

So the partner's verifier is written against the standard, and its first test
is the test vector Standard Webhooks publishes. The tests sign with a separate
helper that is held to the same vector. Neither side imports the other.

**Cost.** Two HMAC implementations in one repository, which looks like
duplication to anyone who has not read this entry. The provider's signer, when
it is built, will be a third, and will be held to the same vector.

## 8. The reference partner keeps its secrets as given

Each tenant's signing secret is stored as received. This package plays the
partner, and how a partner stores its secret is the partner's business; what
the suite can check is only how the partner behaves.

**Cost.** Anyone with the reference partner's database can sign as the provider
for every tenant. The tenants are throwaway and expire in a day, so this was
accepted here. The provider's side, which keeps the same secrets, will not
store them this way.

## 9. The tests run in workerd, against a real D1

Every property worth testing here lives at the database: that two redemptions
cannot both succeed, that a reference is unique, that a transaction reverses
once. A mock of D1 would return whatever the test told it to and prove none of
that. The tests run in workerd through `@cloudflare/vitest-plugin` (named
`@cloudflare/vitest-pool-workers` until Cloudflare renamed it in 2026), call
the Worker's own `fetch`, and use a real local D1.

**Cost.** Storage is shared within a test file, so every test provisions its own
tenant and asserts only against it. A test that counted rows globally would
pass alone and fail in company.

## 10. A case says what it expects as a value, not as assertions

A case's expectation is a plain object — status, some headers, a body — whose
leaves are literals or matchers. The runner compares a response against it,
and the result page will show the same object in its "expected" column. What
is shown and what is checked are one thing, so they cannot disagree. With
`expect(...)` calls scattered through code, the expected column would need a
description written beside them, and one day it would describe something the
code no longer checks.

The matcher vocabulary is kept small — any string, any integer, one of, a
media type, and arithmetic on a balance — because each one is something a
partner's engineer has to read and agree with. The arithmetic carries its own
description: `start.plus(100)` checks for 1,100 and reads "balance at start +
100 = 1,100" from the same call, so the formula on the page is the sum that
was tested.

Comparison is tolerant in one direction only. A field the expectation names
must be there and match; a field the response adds is ignored, so a spec can
grow without breaking partners who answer with more than it asks.

**Cost.** A check the vocabulary cannot say needs a new matcher, which is a
change to review rather than a line in a case. And a case cannot express "this
or that, depending" — it says one thing, or it is two cases.

## 11. A case is arrange, act, verify — and a failed arrange is not a failure

**Arrange** puts the partner where the case needs it: an earn to reverse, a
request to replay. **Act** is the request being judged. **Verify** reads back
what the act should have changed — the balance after a refused redemption — and
is judged as well, because a partner that answers "insufficient points" and
takes the points anyway has not conformed.

If arrange goes wrong, the case ends as `error`, not `failed`. A reversal case
whose earn was refused has learned nothing about reversals, and calling it a
failed reversal would send a partner to look in the wrong place.

The exception is a partner that does not answer a setup step in time — the
starting balance, or an arrange step. That ends the case as `timed_out`, the
same as a slow act. Stage 2 returned `error` there; building `slow-balance`
showed it was wrong, because it made ten cases report `error` ("something is
wrong with this case") for a partner that was merely slow. A wrong answer to a
setup step is an `error`; no answer is a `timed_out`, wherever it happens.

**Cost.** A partner whose earn is broken sees the earn cases fail and the
reversal cases come back as errors — more red than the one bug deserves. The
statuses are different on purpose, but someone has to read them as different.

## 12. Every writing case reads its own starting balance

Before a case that can change a balance, the runner reads that balance, and
every expectation about it is relative: "balance at start + 100", never
"1,100". A fixed number is right only on a fresh member; a member used by
anything since — an earlier case, an earlier run, the partner's own testers —
breaks it.

The test that holds this runs every case, in order, against one tenant. Run
one at a time on fresh tenants, an assumed starting balance of 1,000 would be
right by luck, and that test alone notices when it is assumed rather than read
(mutation 91).

**Cost.** One more request per writing case. And a balance that someone else
moves _during_ a case still breaks it — reading first only protects against
what happened before. Stopping that is the job of the per-member lock, which
comes with runs.

## 13. Which cases may run together is decided by member, not by money

The first framing was "money cases run one at a time, the rest in parallel".
What actually breaks an expectation is narrower: two cases changing the same
member's balance at once, each reading a starting balance the other is about
to move. So a case declares which member it is about and whether it `writes`,
and `planLanes` queues writing cases per member in their declared order, while
everything else runs alongside. The catalogue puts its writing cases on both
members, so a run has two lanes moving side by side.

`writes` means _could_ change the balance — including only if the partner is
wrong. Earning zero points writes nothing on a correct partner, and is still
marked `writes`, because the partner under test may not be correct.

**Cost.** `writes` is a declaration, and nothing checks that it is honest. A
case that moves a balance while claiming not to would run beside the cases
that read that balance, and fail now and then for no reason anyone could see.

## 14. The runner builds every request, and owns every limit

Everything a request carries — the URL, the body, the headers, the signature —
is built by the runner from the case and from a target the server chose. The
same applies to how much of the answer is kept:

- **Timeouts are raced, not only aborted.** The request is given an abort
  signal, and the wait for it also races a timer, so a transport that ignores
  the signal still cannot hold a case past its limit. A case that runs out of
  time is `timed_out`, not `failed`: a partner that is slow and a partner that
  is wrong need different fixes.
- **A body is read up to 64 KB and no further.** It is streamed and cut, not
  read whole and trimmed, so a partner that answers with a gigabyte does not
  get one into memory. A body that was cut is kept as text and fails the case.
- **Headers are shown by allowlist.** `content-type` and the three signing
  headers are shown; every other header is shown by name with its value
  hidden. A denylist fails open: the day a partner answers with a token in a
  header nobody thought of, it would be on the page. An allowlist can only
  hide too much.

**Cost.** The allowlist hides headers a partner may want while debugging — a
request id of their own shows as `•••`. And 64 KB is a guess; a legitimate
response larger than that cannot pass.

## 15. A refused signature may be reported as any of the three problem types

The spec names three problem types for a request the partner cannot
authenticate — missing signature, invalid signature, stale timestamp — and
does not require a particular one for each fault. So the security cases accept
any of the three, and insist only on the `401`, the problem document and its
media type.

**Cost.** A partner that reports a stale timestamp as an invalid signature
passes, though its logs will mislead whoever reads them. Tightening this would
be a change to the spec first, and to the cases after.

## 16. Every wrong version is `correct` with one behaviour off

The reference partner is served as thirteen versions, and twelve of them are
wrong. They are not twelve copies with different bugs patched in: each is the correct
partner with exactly one flag in a `Behaviour` record switched off, and the
routes read the flag. Every flag is written so that `true` is the correct
behaviour, which keeps "what is a bug" a single reading of the record.

Three tests hold the rule. Every other version differs from `correct` in
exactly one flag; every flag is off in exactly one version; and a version that
is wrong in two ways — which would send whoever reads a red case to the wrong
place — fails the first.

**Cost.** The partner's code now has about ten places that ask "is this the
version that is wrong here?". They are small and named, but a reader of `points.ts`
meets them before meeting the logic. The alternative, a separate copy of the
partner per bug, would have been twelve files that drift from `correct` the
first time it changes.

## 17. A bug that has to get past an index does it by making the key unique

Two of the bugs — repeating an earn's reference, reversing a transaction twice
— are things the schema forbids, on purpose: `(tenant, reference)` and
`(tenant, reverses)` are unique (decision 5). All versions share one schema, so
a version with the matching bug cannot drop the index. It gets past it the way
a real partner without the index effectively would: it stores the reference, or
the reversed id, with `#` and the new transaction's id appended, so every key
is different. A lookup by reference then finds nothing, which is the bug, and
one function strips the suffix when a reversal is read back.

**Cost.** Correct code carries a line that only a wrong version uses, and the
suffix is a convention that two functions have to agree on. Mutations 105 and
106 are what check that they do: strip it in one place and not the other and a
reversal answers with an id nobody issued.

## 18. `docs/variants.md` is the expectation, and the test reads it

What each version must get wrong is a table in a document, and
`variants.test.ts` parses that document. The expectation is not a second copy
in code that could drift from what the page says: change one and the test is
red until the other agrees.

The test runs every case against every version, each case on a tenant of its
own, and compares in both directions. A case that goes red where the table does
not expect it depends on something it should not; a case that stays green where
the table expects red does not check what it claims. The failure says which case
and which version — `security/tampered-body was failed, and the table does not
expect ignores-signature to fail it` — because the first version of the test said
`expected { …(3) } to deeply equal { …(2) }`.

**Cost.** The test parses markdown, and a table reformatted in a way the parser
does not expect is red for a reason that has nothing to do with the cases. It
reads backticked case ids from the last cell and the status from the third, and
fails loudly rather than skipping a row it cannot read.

## 19. `slow-balance` is wide, and says so

A partner that holds a balance read cannot be tested for anything that moves
points, because every such case reads the balance first. The version is
therefore expected to fail eleven cases — `member/balance` and the ten that
declare `writes` — and all of them as `timed_out`. The test checks that list
against the cases' own `writes` flags. A case that starts reading a balance
without declaring `writes` is one the version now times out and the table does
not expect, so it goes red until someone decides which is wrong. What it cannot
notice is the reverse — a case that moves a balance and says it does not — which
stays the promise decision 13 says it is.

The wait is held until the caller gives up and not for a fixed time: the partner
sleeps on the request's abort signal, so a runner that times out and aborts frees
the request, and a test with a 300 ms timeout does not leave a 15-second timer
behind it.

**Cost.** A very wide red is one that says little: eleven `timed_out` cases is
"the balance is slow", which is exactly right, but no case in this version
exercises its own assertions. The version proves the runner's handling of
slowness, not any case.

## 20. Cases that no version makes fail are listed, not hidden

The rule is that every case needs a version that makes it fail, or it has not
been shown to catch anything. The nine versions first agreed in design made ten
of the twenty cases fail by assertion. Four more — `missing-tier`,
`off-by-one`, `unvalidated-points` and `double-redeem` — brought it to
seventeen. The three left, and why, are listed in `docs/variants.md` under
"Cases no version makes fail", and the test holds that list to the code in both
directions: a case on it that a version now makes fail is an error, and so is
a new case that is neither covered nor listed.

The four were chosen to cover the cases that checked arithmetic and shape,
which were the bulk of what was missing. Two of the seventeen are covered only
by consequence: under `off-by-one` an earn credits one point fewer than a
reversal takes back, so `reversal/undoes-earn` and `reversal/twice` go red
because earn and reversal no longer cancel. That is a real property of the
partner and not a bug in reversing, and no version isolates one.

**Cost.** Three cases are still assertions nobody has seen fail: the shape of a
balance read, the 404 for a transaction that does not exist, and the control
whose only job is to pass. And `off-by-one` is wide — six cases go red for one
cause — so its row tells a reader what is wrong with the partner without telling
them which of the six is the most direct evidence.

## 21. A session is a cookie nobody stores, and a secret nobody stores in the clear

"Try it" needs no password, so it starts a session for anyone who presses it.
What keeps that safe:

- **The cookie's token is never stored.** The database holds its SHA-256, and
  a separate random id is what other rows refer to. A copy of the table is not
  a set of live sessions. The cookie is `HttpOnly`, `Secure` and
  `SameSite=Lax`, and every endpoint that changes something is a `POST`, which
  `Lax` keeps other sites from sending.
- **The signing secret is encrypted.** It cannot be hashed — the suite signs
  with it — so it is sealed with AES-GCM under `SECRET_KEY`, a Worker secret,
  with a fresh IV each time. It is shown to the visitor once; the `UPDATE` that
  marks it shown is the check, so two requests together cannot both see it.
- **Starts are limited per address**, five an hour, counted in one upsert and
  charged before the partner is asked to provision anything, so refused or
  failing starts still count. An IPv6 address is counted by its /64 (14
  October): counted one by one, a machine handed a /64 could start every
  session from a new address, and a security review found it.
- **A start from another site's page is refused** (14 October). Every other
  write needs the cookie, which `Lax` keeps off other sites' requests; starting
  needs nothing, so any page could have spent its visitors' five starts. A
  `Sec-Fetch-Site` of `cross-site` or `same-site` is refused, and so is an
  `Origin` that is not this one when that header is absent. A request with
  neither is not from a page, and a script can send what it likes anyway.
- **A session ends when its tenant does.** Its expiry is the one the partner
  answered with, so there is never a session pointing at a partner that has
  forgotten it.
- **Nothing has a default.** Without `SECRET_KEY` or `PROVISION_TOKEN` a start
  answers `503` and the partner is not called.

**Cost.** Whoever has the database and `SECRET_KEY` together can sign as the
provider for every live session. Visitors behind one address — an office, a
conference network, or one IPv6 /64 — share five starts an hour. And a visitor who closes the
dialog that showed the secret cannot see it again; they start a new session.

The secret is decrypted before the showing is claimed, not after. Claimed first,
a secret that cannot be decrypted (the key was changed under live sessions)
answered `500` and used up the one showing, so the next request got `410` even
with the right key: measured. Decrypted first, the failure costs nothing; the
price is one decrypt for each request that is then refused with `410`.

## 22. A run is driven by the browser and decided by the server, one claim at a time

A run is three lanes — the cases that move no balance, and each member's
writing cases — and the browser calls `POST /api/runs/:id/lanes/:lane/next` until
each says it is done. Each call runs one case. The browser names a run and a
lane and nothing else: which case is next, what is sent and where, and the
verdict are all the server's.

Each call first **claims** its lane with a conditional `UPDATE` that holds only
if the lane is at the position the call read and no other call holds it. Of
two tabs pressing at once, one runs the case and the other is told the lane is
busy. The claim lasts two minutes — a case is at most five requests of ten
seconds — so a call that dies mid-case leaves a claim that lapses, and the next
call runs that case again from the start. Starting runs is limited to twenty an
hour per session, counted and inserted in one statement.

**Cost.** A case interrupted after it moved points and before its result was
saved runs twice, and moves points twice. That is safe only because the
member's baseline (decision 24) is the balance before the run, not before the
case — the restore puts back both. A closed tab simply stops the run; nothing
on the server carries it on.

## 23. A member is held by one run at a time, on a lease

Two runs moving the same member's balance at once would each read a starting
balance the other is about to change. So a member lane takes a **lock** on its
member before every case — an upsert that replaces the row only if it is this
run's own or has expired — and a second run asking for the member is answered
`423` with `Retry-After`, to try again. The lock is renewed by every `next` and
released when the lane ends; unrenewed, it lapses after five minutes, so a
closed tab or a dead Worker gives the member back without anyone doing it.

**Cost.** Five minutes is a guess with two sides: shorter, and a slow visitor
between two presses loses the member to another run; longer, and an abandoned
run keeps it from everyone for longer. And a run that loses its lock mid-lane
and gets it back has had another run's cases interleaved with its own — which
the cases tolerate, because each reads its own starting balance.

## 24. Points owed back are written down before any are moved

A run moves real points on a partner's test member, and one of the first
requirements written for this project was that the balance is always put back,
even when cases fail. The difficulty is everything that can stop "put it back" from
running: a failed case, a slow partner, a closed tab, a Worker that dies.

So the debt is data, not a step. When a lane takes its member, before the first
case, it writes a **baseline**: the balance as it stands. A baseline is never
overwritten — if one exists, an earlier run never paid it, and the balance now
is not the one owed. It is deleted only by a restore that **read the balance
back and found the target**. A restore that fails, times out or lands on the
wrong number leaves it in place, and whoever holds the member next pays it:
the end of a later run's lane, or the cron sweep, which every ten minutes takes
each owed member it can lock and restores it through the version it was last
used with.

The restore is itself a case — read the balance, move the difference, read it
back — so it is signed, timed and recorded like every other, and its reference
names the run, the member and the amount: retried for the same amount it is the
same transaction, never a second one.

**Cost.** A restore goes through the partner's API, so a partner whose API is
wrong cannot always be restored: under `off-by-one` the restore lands one short
and the debt stays until a run against `correct` pays it. And the sweep can only
pay what it can lock and reach; a partner that is down owes its members until it
comes back or the session ends.

## 25. The sweep takes the debt it tried least recently, not the oldest

The sweep reads at most twenty owed members a sweep, so that one sweep stays
inside a Worker's limits. It used to take the oldest twenty. A debt that cannot
be paid — a partner whose restore lands one short, or a partner that is down —
stays where it is, by design (decision 24), so it was the oldest again next
time, and the next. With twenty of those the sweep never reached anything newer:
a debt that could have been paid waited until its session ended a day later.
Measured, not assumed: twenty such rows left a payable one unpaid after three
sweeps, and nineteen did not.

A member that a live run holds was in the same position: taken, found locked,
skipped, and taken again.

So each baseline carries `last_attempt_at`, the sweep orders by it, and it
marks every row it takes up before it tries any. A row that fails, or is
skipped, goes to the back; rows never attempted (0) go first.

**Cost.** A new column and a migration, and a write for every row each sweep
takes, including ones it then skips. A debt that a run held at the moment of the
sweep is tried again only after every other debt has had its turn, so a long
queue delays it by whole sweeps, ten minutes each; this was not measured beyond
the two cases in the tests. Twenty a sweep is still the ceiling on how much one
sweep restores: a queue of more than twenty payable debts takes more than one
sweep, as it always did.

## 26. The partner forgets what has expired, on a cron of its own

Nothing was ever deleted on the partner. A tenant expires after a day and is
refused from then on, but its row, its two members, its transactions and every
webhook-id it used stayed. Measured on one session that ran every case once:
one tenant, two members, ten transactions and forty-nine ids left behind, and
the same numbers after the session had ended and the sweep had run. The suite's
side cleaned up after itself, apart from one `session_starts` row per client
address, kept for good although its window lasts an hour.

So the partner has a cron (`src/purge.ts`, every ten minutes) that deletes
expired tenants — their members, transactions and ids go with them, by the
foreign keys — and ids older than the memory window. The suite's sweep deletes
`session_starts` whose window has passed. Both are deletions the existing logic
already treats as no-ops: an id older than the window is accepted again by the
replay check, and a start in a past window is reset to one by the rate limit.

It is the partner's own cron, not a call from the suite, because the two sides
share nothing (non-negotiable 3): a partner that depended on the provider to
clean up would be wrong about what a partner is, and a real partner has to
manage its own storage.

**Cost.** The partner is now a Worker with a trigger to configure and deploy,
and a second place where a ten-minute clock runs. Each run is bounded (fifty
tenants, five thousand ids), so a backlog takes several runs to clear and one
run cannot stall on it. Deleting a tenant at the second it expires means a
session that outlives its tenant by a few minutes finds nothing to restore
against; the session expires at the same moment, so that was already so. How
much the unbounded growth would have mattered was not measured: the rows are
small, a few kilobytes a run by estimate, and D1's limits were not looked up
for this, so this fixes a leak that was real and is not shown to have been
urgent.

## 27. Everything the suite answers lives under `/api`

The page the visitor uses and the API are to be served by one Worker, from one
origin. That is the only arrangement in which the session cookie's
`SameSite=Lax` (decision 21) keeps other sites from driving a run: split across
two sites it would have to become `SameSite=None`, with CORS and a CSRF defence
of its own. Sharing an origin means the page's files and the API's routes share
a path space, so the API takes `/api` and the page gets the rest. This is the
first change of the UI stage, made on its own so that the move is a diff of
paths and nothing else.

**Cost.** Every route, test name, document and client has to say `/api`. Nothing
outside the repository calls these routes yet, so nothing external broke, but
that is true only because no UI or deployment exists. A request outside `/api`
answers `404` from this Worker for now, and will fall through to the page once
there is one. The page and the API are deployed together, so there is no preview
of one without the other.

## 28. The API names its own addresses and sends its own security headers

Two small things the page needs from the API, made before the page exists.

The Connection page has to show where the partner is. The session view now
carries `partner.baseUrls`, one address per version, built by the same function
the runner uses (`baseUrl`), so what the visitor reads is what a case is sent
to. A page that assembled the address itself from `PARTNER_ORIGIN` and a tenant
would be a second copy that could drift.

Every answer under `/api` carries `X-Content-Type-Options: nosniff` and
`Cache-Control: no-store`, errors and unmatched routes included. Some of what
the API returns is text a partner wrote (decision 22), and an answer that
belongs to one session must not sit in a shared cache. The page's own headers
will come in a `_headers` file shipped with it, because the Worker does not
touch the files it serves as assets; none exists yet.

**Cost.** The address shown is the one the runner builds, but the request does
not travel over the public internet to it: it goes through a service binding
(`wrangler.toml`), so the address is a name the partner knows itself by, not a
route a visitor could call. The Connection page has to say so, or it suggests
something the deployment does not do. `no-store` also means the browser never
reuses a session read, so the page asks again each time.

**Amended at the first deployment.** That held while `PARTNER_ORIGIN` was a
name that resolves nowhere. The deployed one is the partner's own public
address, which is what a visitor ought to be shown, so the page now says the
address is public too and that the signing secret is what a request needs. The
suite's requests still go through the binding.

## 29. The page is plain: no router library, nothing from another origin, nothing inline

The page is React and Vite, served by the API Worker as static assets
(decision 27). Three choices keep it small and keep its security policy honest.

**No router library.** There are a handful of pages and one way through them, so
the address bar is read by a function in `route.ts` and written with
`history.pushState`; every path the page answers is in that one file, and an
unknown one says "not found". Only the paths in it can be reloaded: the Worker
falls back to the page for any path outside `/api`, and the page decides.

**Nothing from another origin, nothing inline.** The policy is
`default-src 'none'` with scripts, styles and requests from the page's own
origin only — no `'unsafe-inline'`, no web fonts, no analytics — in
`public/_headers`, and the tests read that file and the source rather than
trusting it. The page does not set a `style` attribute anywhere, and never
turns text into markup: what comes back from the API, and later what a partner
answers, is rendered as text only, and a test hands the Connection page markup
in every field the API fills and checks it comes out escaped.

**The page only talks to the API through one module,** which sends no body that
could say where a request should go (decision 1.1), maps every failure to a
message the page chose and never shows the server's own text, and refuses a
`200` that is not JSON — in development a route missing from the proxy falls
through to the page's HTML with a success status.

**Cost.** A system font stack rather than a chosen typeface. A route table to
edit for every new page, and a deep link to one run's results needs a pattern
in it, which this one does not yet have. No inline `style` means every dynamic
look is a class, so a progress bar is a few classes rather than a width. The
bundle is about 150 kB, 49 kB compressed, almost all of it React. And the page
was checked in one browser (Chromium, desktop and 375 and 320 px wide) and with
tests that render it to a string; nothing yet drives it in a real browser on
every change — that is the end-to-end stage.

## 30. The page learns what a case is from the API, and nothing about how it is built

A lane on the Run page names its cases, and a run reports only their ids. So
`GET /api/cases` lists each case's id, service, name, description, member and
whether it writes. The fields are picked one by one, not the case object
passed through: a case definition holds the requests it sends, what it expects
and how its requests are signed, and a field added to it later must not become
public by accident. The list needs no session; it says nothing about anyone's
run.

**Cost.** The page's idea of a case is a second description of it, fetched
rather than shared, so a case renamed on the server shows its new name only
after a reload. The list is the same for everyone and could be cached; it is
sent `no-store` like every other answer, because one rule for the API is worth
more than a cache for a few kilobytes.

## 31. The page drives a run lane by lane, waits when the server says to, and stops when the visitor leaves

A run is three lanes (decision 22) and the page asks the server for the next
case of each until it says the lane is done. The three lanes are driven at the
same time: a member's cases must run one at a time, but nothing makes the read-only
cases wait for them. What the page owns is only the pace.

When a member is held by another run the server answers `423` with `Retry-After`,
and when another tab is already driving the lane it answers `409`. The page waits
the time it was told (five seconds for a held member and two for a busy lane when
it was not told) and asks again, up to eighty waits in a row, which outlasts the
five minutes a member's lock can stay held. An answer in between starts the count
again; any other failure stops that lane with its reason and leaves the others
running.

Leaving the page stops the asking, and an answer that was in flight is dropped.
What the run had moved is written down before it moved (decision 24), so a later
run or the sweep gives it back.

The summary says "points given back" only when every member lane reported a
restore that reached its target. A lane that stopped before it could report is
`unknown`, a restore that did not reach its target is `not all`, and a run in
which nothing was owed says no points moved, because "given back" would claim
something that did not happen. This last case was found by running the page
against `slow-balance`, where every writing case times out before it moves
anything.

**Cost.** The visitor's tab is the engine: closing it ends the run, and a reload
loses the live view although the server still has the run (the page can rebuild
its state from a run it is given, but nothing yet links to one). It is one
request per case and one more per lane, with no push from the server. A lane held
by another run can hold this one up for minutes. Reading a case's request and
what came back is not built yet, so a red case in the summary can be named but
not opened. Run against the local Workers a whole run takes under two seconds, so
the running state can only be watched with `slow-balance`, whose cases time out.

## 32. What was wrong with a version is served from a copy of the table, and a test holds the copy to it

The result page ends by saying what was wrong with the version that was run, which
cases catch it, and how many others pass a partner with that bug. `GET /api/versions`
serves that, from `src/versions.ts`: for each version its bug, how its cases end
(`failed`, or `timed_out` for a partner that does not answer), and the cases that
must not pass.

The source is the table in `docs/variants.md`, which already decides what a version
must get wrong and which a test holds the partner to, both ways. The Worker cannot
read a markdown file, so `versions.ts` is a copy, and `test/versions.test.ts` reads
the table and fails if the copy differs in a name, a word, a status or a case id,
in either direction. The page therefore cannot say something the document does not.

**Cost.** Two places to edit when a version changes, with the test as the only
thing noticing if one is forgotten: it will fail, but only when someone runs it. The
bug is text a person wrote in a table cell, shown as it is; it carries no markup,
and the page renders it as text. Nothing here says the other cases pass for the
right reason, only that the table says they pass.

## 33. The result page shows what the server recorded, in the case's own words, and no more

Opening a run shows one verdict, the cases with what did not pass first, and one
case at a time: what did not match as a sentence for each field, then its steps in
the order they ran, each with the request that was sent and what came back. A
step that was judged shows **Expected** and **Actual** side by side with the lines
that disagreed marked; the setup steps (the starting balance read and the arrange
step) are only held to answering, with a status as their expectation, and sit in
one closed section. A sentence names its step, because the act and the verify can
disagree about the same field in the same words.

Expected is the case's wording and not a copy of the answer: `balance at start +
100 = 1,200`, `any non-empty string`. A matcher is shown as words in a different
face, so a reader can tell data from description. The first case shown is the
first that did not pass in the order the run planned them. On a phone the case
comes before the list of the others, because the evidence is what the reader came
for.

Everything a partner wrote (a body, a header, the text of a failure) is rendered as
text, and a test hands each part of the page markup to prove it. The result is read
from the run the server recorded; the page adds nothing it did not record, and it
says "not part of this run" for a case the version's table names that the run did
not plan.

**Cost.** A JSON answer is shown laid out from what was parsed, so its key order,
spacing and number formats are the page's and not the partner's bytes; a body that
is not JSON, or was cut at 64 KB, is shown as text and the cut is said. Request
headers are shown whole, and `webhook-signature` is among them: it is an HMAC of
that message and not the secret, and hiding it would hide what a partner's developer
needs to reproduce the request, but the choice is the server's allowlist and not the
page's. A result can be opened only with the session that made the run, which lasts
a day, and nothing lists past runs yet. The 20 cases are 20 links in one list, and
on a phone that list is a long scroll below the evidence.

## 34. The build is held to the page's policy, and the Run button stays where it can be pressed

**The build.** Vite turns a small asset into a `data:` URI inside the stylesheet, and
the fonts' small subsets were inlined that way. The page's policy lets fonts come from
its own origin only (`font-src 'self'`), so the browser refused them and said so in the
console. No test saw it: the tests read files and render strings, and the console of a
real browser was the only place it appeared. Nothing is inlined now
(`assetsInlineLimit: 0`), and `check:build`, run after the build in `pnpm verify`, looks
through what was built for a font inlined as a `data:` URI and for any non-image
`url(data:)`, and fails if it finds one. Images are allowed, because the policy allows
`data:` images for the icon.

**The form.** Thirteen versions put the Run button below the fold on a phone and on a
laptop. It now stays at the foot of the window while the form is longer than the window
(`position: sticky`), grouped with the reason a start failed so the message is not left
behind. Where the lanes sit under the form, the page scrolls to them when the run begins,
because the button just pressed is far above them; where they sit beside it, it leaves the
page alone.

**Cost.** Every font is a request, where a few were free: the browser fetches each subset
it needs, from the same origin and cached. The sticky button covers a strip of the form's
last options on a short window, and its background has to be opaque to do that. The scroll
is one `matchMedia` question the page asks about its own layout, which is a second copy of
the stylesheet's 860 px breakpoint, and the two have to be changed together.

## 35. The way in is one card and one button, and there is no sign-in

The dashboard's sign-in is a card with a button for the demo and a form for the three
roles. This suite has one role and nothing behind it to protect, so the way in is the
card and the button: **Try it** starts a session, as the dashboard's demo button does.
What keeps one visitor's session theirs is the cookie (decision 21), and what keeps one
address from starting many is the limit on starts, not a password. A visitor with a session
is offered the next step, Run, and may start another, which replaces the first in that
browser and counts against the limit.

A sign-in exists in the design for one case only: a self-hosted deployment where a partner
enters its own address (decision 1.1 in the plan, not built). It would carry a password,
and the design for that borrows the dashboard's password field. There is no field on the page
now, and a test fails if one appears.

_Later:_ that self-hosted deployment is not to be built (decision 44), so neither is its sign-in.

**Cost.** No account means no way back to an earlier session from another browser or after
the cookie is gone: the secret shown once and the runs of that session cannot be recovered. A
session ends a day after it starts, and a visitor who loses it starts again. The controls are 44 px
tall on a touch screen and 40 px elsewhere, which is two sizes to keep in step.

## 36. A list of runs says how each one ended, and is counted by the server

`GET /api/runs` returned each run's id, version and whether it had finished. A history
page needs more, and counting in the browser would mean fetching every run in full, with
every step of every case, to add up statuses. The list now carries what each run planned
(the cases in its lanes), the services chosen, when it started and ended, and how many cases
passed, failed, timed out or ended in error so far. Three reads, each scoped to the session in
SQL; none looks a run up by its id alone (decision 22). Newest first, with the row id as the
tie-break so two runs in one second keep their order.

**Cost.** Three queries where there was one, and an aggregate that reads every result of the
session's runs. A session has at most twenty runs an hour for a day, a few hundred rows, so it
is cheap here; it is not a design for a long history. The counts are of the results recorded
so far, so a run in progress shows a part, and one a visitor abandoned stays at the part it
reached. `finished` (a boolean) became `finishedAt`: nothing read it.

## 37. The history is a list of links, newest first, drawn without a mockup

The runs of a session are listed newest first, each a link to its result: the version, how
long ago, what ended how, the services and the size. What did not pass is named kind by
kind and drawn the way it is everywhere else, so a timeout is amber and a failure red. A
run that is not over says so and how far it got, and is never called a pass; a run that
planned nothing is not called one either. With no runs there is an invitation to run.

This page was built from the pattern of the others and was not mocked first. The brief had
left it open (it said "a table of runs"), and a list of cards reads better on a phone than
a table of four columns would, so it is not a table.

**Cost.** There is no comparing of versions here, which is what a history is for: two runs
are two links. Runs are listed only for the session that made them, and a session lasts a
day, so this is the history of an afternoon, not a record. "How long ago" is rounded down
and goes stale until the page is read again. A run a visitor abandoned stays "not finished"
at the part it reached until the session ends.

## 38. The page is driven in a real browser against the real stack, in its own job

What the unit tests could not see was found, one at a time, by looking: a list laid out as single
letters, a policy refusing fonts, a button below the fold, and a rule for touch screens that never
applied. `packages/e2e` drives the page in Chrome through a visitor's path (a session, the connection and
the secret shown once, a run against a version that is wrong, the result and its evidence, the right
version, the history, a case by its address and after a reload, a phone and a mouse, the limit on
starting sessions) against the API Worker, the reference partner and the built page, started the way a
visitor meets them. It also runs axe over every page in light and dark and fails on a serious or critical
violation, and fails on anything the browser put in its console.

It uses the Chrome that is installed (`channel: 'chrome'`) and downloads nothing; the runners GitHub gives
have it. The database starts empty each time, because a session start is limited to five an hour for one
address. It is a separate CI job from `pnpm verify`, so a slow browser does not hold up the quick check
and one failing does not hide the other.

**Cost.** About thirty seconds of the stack starting and the tests running, a second CI job, and a
Chrome on the machine. The tests stop at their first failure, because each depends on the session the
last one made, so one break shows one failure and a second is only seen after the first is fixed. They
run in one browser: Firefox and Safari are not tried, and a screen reader is not driven (axe checks what
a machine can; it is not the same). The first CI run of this job is the first time it has run anywhere but
this machine.

## 39. A run is of cases chosen one by one or by group, and a service is only a way to choose them

The page named services to run; a visitor who wanted one case, or one case from each of two services,
could not say so. The Run form now lists every case under its service. A box on the service takes all of
its cases on or off and shows, neither on nor off, when only some are chosen; each case has its own box;
All and None sit above the list; the button says how many cases it will run and cannot be pressed with none.
The page sends case ids, and `POST /api/runs` takes either `cases` or `services`, never both: two answers to
one question, and no rule to say which wins. It plans the cases in the order they are defined, whatever
order they were named in, so the lanes are the same for the same cases. A list that is empty, repeats a
case, names one that does not exist, or is not a list is refused. The run's services are those of the cases
chosen, so the history still says what a run touched, and no migration was needed: the lanes already record
the case ids.

**Cost.** The form is long: twenty cases under five services where five chips were, and the button stays at
the foot of the window so it can be reached (decision 29). `services` is still accepted by the API though the
page no longer sends it, which is two ways to ask for the same thing; it was kept because removing it would
rewrite the API's tests for no gain to a visitor. A case can be chosen without the case it would be compared
with: each case arranges its own state, so nothing is lost, but a visitor choosing one case of a pair sees
only that one. The three checks that were first missing are in `docs/mutations.md`.

## 40. The groups of cases fold, and start folded

Twenty cases under five services made the Run form long, most of all on a phone, where the button that runs
them sat below a great deal of scrolling. Each service now has a button, next to its box, that shows or hides
its cases. They start folded: a first visit sees five lines, each saying how much of its service is chosen
("2 of 4"), and the cases are one press away. Folding changes nothing that is chosen: the choice lives in the
page, not in what is drawn, so a group folded and opened again is as it was, and its box works while it is
folded. The button names what it will do ("Show the earn cases") and says whether it is open (`aria-expanded`,
`aria-controls`), and stays usable while a run is going, since it only changes what is looked at.

The Partner version heading also says what the partner is, what a version is and which one is right: the page
used to say only that every version but `correct` is wrong in one way, which leaves a visitor to guess what a
partner is.

**Cost.** A case is not on the page until its group is opened, so a visitor who wants a case by name has to
open its group, and the page has no "open all". Whether a group is open is forgotten when the visitor leaves
the Run page. The fold button needed a width of its own on a touch screen: measured, it was 36.5 px, and the
end-to-end run now measures it.

## 41. The Run page is two cards and a bar, and says where it is

Seen in a browser, the Run page was long and half empty: one card held thirteen versions, a paragraph and the
cases, 1,223 px tall at 1,024 px wide, and the column beside it stayed blank until a run began. The review that
followed (design critique, accessibility, copy, the stylesheet) measured it, and the page was drawn again
([`docs/design/mockups/run-idle.html`](design/mockups/run-idle.html)).

It is a card for the partner version, a card for the cases, and a bar under both. `correct` stands on its own and
the twelve wrong versions are a two-column grid under a line saying they are wrong in one way; the cases are the
folded groups of decision 40; the bar says what will run and against which version, and holds the button, which
stays at the foot of the window. Once a run begins the lanes take the cases' place and the version card stays. At
1,280 px the page is 917 px tall (it was 1,522 at 1,024); on a phone it is 1,343 px (it was 1,643). A case's id is no longer drawn on its row, only shown on hover, because a second line on every row
was most of the length; the result page still shows ids.

Said with it, because they were found with it: each page has its own title and the focus moves to its heading
when the page changes; the end of a run, and not each case, is announced to a screen reader; the base type is
15 px and the sizes are a scale of 12, 13, 15, 16, 22 and 28; spacing moves in the steps of the stylesheet; a
status beside a long title in a lane was cut off, and no longer is; a problem type in a sentence is its last
part; the dead `.chip` rule is gone and `.opt`, which served three things, is three classes; the copy says one
thing for one action (Run again, Try it, Continue to Run), the server-error message says what to do, and the
setup steps say what they are held to.

**Cost.** The groups are folded at every width, so on a laptop the cases card is five lines with room under it,
which is better than empty but is not full. A visitor who wants a case by name still opens its group. The
announcement repeats a sentence that is also on the page, so a test that finds that sentence by its text finds it
twice and must look at the visible one. Everything here was checked in Chrome and, for the page as it stood before
this change, in Safari on an iPhone simulator; not in Firefox, and not with a screen reader.

## 42. The site says it is a demo, the result shows Expected whole, and a page explains how a run works

Seen again in a browser, three things read wrong. The Run page offered "a partner" and thirteen versions of it with
nothing to say they belong to the site and are not the visitor's system, so it looked like part of a real product.
The result page showed under Expected only what a case asserts (a status, two fields), so beside a whole answer it
looked as though almost nothing had been expected. And nothing on the site said how a run works or where the contract
is.

Every page now carries a line, "Demo: this site tests a built-in sample partner, not your API", with a link to
**How it works**. The Run form's card has a _Demo_ chip and says what `correct` and the other versions are. How it works
is open without a session (like Home), draws one run as a picture with the same four numbered steps written out as a
list, describes the lanes, the partner API (linking the specification, which the build copies to `/openapi.yaml` and
the headers serve as `text/plain` so a browser shows it and does not download it) and the limits, which a test ties to
the API's own constants. The Run page, when idle, links to the session's last run and says that every run is kept under
History.

Expected is laid out line for line with Actual (`alignBodies`): lines are paired by their path and by the order within
a path, a field a case never looks at is said to be _not checked_ in Expected, a field it expected and the answer lacks
is _missing_ in Actual, and only the lines that disagreed are red. When a case expects no body at all but the answer is
JSON, the first line says `body: not checked` and the rest is left blank to the same height. The select on the
Connection page draws its own arrow with room for it, and the lanes have space above them.

The first version of How it works was 423 words (with the header and footer) and 1,801 px tall, and said the same four steps in the picture and in the list, and the sample's nature in three places. A design critique and a copy review cut it to 356 words and 1,734 px: the lede and the steps are shorter, the caption says only what the arrows mean, and the picture has no empty space under its last step. The picture and the list stay both, because the picture is for looking and the list is what a screen reader reads.

**Cost.** This is a label, not a mode. A visitor still cannot enter their own partner's address, and so there is no
"real" side to be a demo of; decision 1 and the architecture's "Not built yet" say so. The picture is left out below
640 px, where its labels would be about 6 px high; the numbered list says the same thing there. Checked in Chrome only, at desktop and phone width; not in other browsers, and not with a
screen reader.

**Later: who is who in the picture.** The owner read the sequence as two parties, the browser at one end and the
partner at the other with the suite between, and asked whether the browser and the destination were not the same
customer. They are: in use a partner opens the suite and points it at its own API. The picture now puts "Your
browser" and "Your API" side by side in one frame, "You, the partner", with the suite outside it, and the caption
says that this deployment takes no address yet, so a sample partner stands in for yours. The direction is unchanged:
the suite sends the requests; nothing here is a callback from the partner.

_Later:_ "yet" is gone from the caption and the lede (decision 44): the site says it is a simulation and what real use
would be, and promises nothing.

## 43. The result page leads with its verdict and what was wrong

A design review of the result page on the live site, by the same probes and axe as the Run page's, found three
things the tests could not see. The verdict, "1 of 20 cases did not pass", was the page's h1 and wore `.problem`,
which sets 13px for an error line; so the page's title was smaller than the mono line above it. "What was wrong
with double-earn", the part that says what the run caught and why the other cases did not, was the last thing on
the page, under the list of twenty cases, 1,700px down on a laptop. And each step's "Request body", "Expected"
and "Actual" were h4s under the case's h2, with no h3 between.

The verdict is coloured by `.verdict-bad`, which is only a colour, so it keeps the h1's 28px (and the Run page's
summary its h2); what was wrong with the version follows the verdict, before the cases; and each step's title is
an h3. The Home, Connection and History pages were reviewed the same way and nothing in them was changed: axe
found nothing, contrast passed everywhere, and the first screen of each holds five to eleven things to press.

**Cost.** The reveal now sits between the verdict and the case it explains, so on a phone the failing step is one
card further down. Nineteen passing cases are still listed in full; folding a group that all passed was
considered and left, because the list is also the run's record. The first name for the heading's class, `.bad`,
was already used by the mismatch callout and the marked lines, and turned their text red; the tests were green
and a screenshot caught it. Checked in Chrome only.

## 44. It is a simulation, said plainly, and a page says what a partner implements

A proposal (`docs/proposals/own-partner.md`) costed a mode in which a partner enters its own API's address. The owner
decided against it: there is no real partner, the demo simulates one and sends requests to itself, and the suite
takes its target only from its own configuration (`PARTNER_ORIGIN`), never from what a browser sends. What a browser
sends is a version and case ids, each checked against the server's own lists. The proposal is removed; this entry is
its record.

The pages had said "It cannot test your own yet" and "This deployment does not take an address yet", which promised a
feature that is not coming. They now say what is true: it is a simulation, and in real use a partner gives the suite
its own API's address. The hub's page for the suite says the same.

The contract was `openapi.yaml`, which a browser shows as plain text, and a request could be seen only by running a
case and opening its result. A page, **For partners**, open without a session, now says what a partner implements:

- the five operations, each with its method, summary and the statuses it answers with, from `contract.ts`, which a
  test holds to the spec line by line;
- how a request is signed, and what a partner refuses;
- one signed request whole, signed with the secret Standard Webhooks publishes for its test vector, whose signature a
  test recomputes with Node's own HMAC, independently of the suite's signer and the partner's verifier;
- the requests of `earn/adds-points` in order, which a test holds to the case's own definition.

**Cost.** The page's rows are written out, not generated from the spec at build time, so a change to the spec fails a
test until the page is changed too; the alternative was a YAML parser in the page for five rows. The worked example's
timestamp is fixed, so the request it shows would be refused as stale, and the page says so. A visitor still cannot
test their own API here, by decision now rather than for want of time. Checked in Chrome only.
