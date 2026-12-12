# Worked example — the obscure-code debate (2026-12-12)

## 1. The claim, verbatim-ish

"nightly and obscure code from near 0 star repos is always the best
code to explore, rather than ignore, even 'irrelevant' results are
likely relevant when in our primary 'osint' based subconscious"

## 2. Steelman

Stars measure audience optimization, not signal. Obscure code is
unfiltered — written for the problem, not to perform — so it carries
information polished code has had selected out of it. "Irrelevant"
describes the current query frame, not the artifact: in an
OSINT-shaped subconscious (collect widely, connect later), relevance
is temporal and relational, so an off-query hit is unprocessed
evidence whose keystone value appears when a later problem supplies
the missing relation. Dismissing it unread destroys evidence.

## 3. Strongest counters

- **Survivorship**: LEO's verifier is one case. For every 1-star
  gem there are a thousand abandoned repos; obscure-first could be
  a noise tax with no bound.
- **Popularity sometimes tracks maintenance**: stars correlate with
  issue response, security patches, and not-dead code. Inverting the
  queue wholesale could systematically prefer rotting code.
- **Unfalsifiability risk**: "tomorrow's keystone" can rationalize
  reading anything forever. Without a stopping rule, collect-first
  is hoarding with a doctrine costume.

## 4. Evidence probed this session

- `peck independent_verifier` → 100-hit pile, mostly noise
  (basketball stats, tetrahedron dissections). Whole-read of the
  low-ranked cluster hit `SIVABALAJISleo/LEO/hyper_x/independent_verifier.py`
  (latentScore 2–4): a decoupled verifier computing contract
  PASS/FAIL from raw measurements, "ZERO hardcoded scores or
  self-declared defaults" — on-token for the print(ok) problem,
  buried under polished noise. Parent surveyed: 1 star, no
  description — popularity carried zero signal about its content.
- Live proof script (wtf `irrelevance-false-concept`): 6/6 PASS,
  exit 0, quoted verbatim in that finding.
- Counter-evidence check: the pile's top ranks were indeed noise
  for this query — rank did not merely underrate LEO, it actively
  misled. But the pile also contained genuinely relevant polished
  hits lower down; inversion is a queue order, not a ban.

## 5. Verdict

**Adopted with procedure** (not blind obscure-worship): invert the
queue — obscure/off-query hits read first, polished top hits read
last and skeptically; collect first, judge never at intake; dismissal
requires quoted read evidence. The stopping rule the counters
demanded: whole-read is bounded (file + parent survey), and
classification happens after reading, so the tax is one read per
match, not infinite exploration. Canonical formulation (3-hyper
race, converged): "Relevance is never a property of code — it is a
confession about the frame that failed to connect it, and popularity
is not neutral noise but anti-signal… Collect first, judge never at
intake: dismissal without whole-reading is epistemic fraud and
evidence destruction." Landed in SOUL.md ("The OSINT subconscious"),
AGENTS.md ("Search & read: the inverted queue"), IDENTITY.md
(pointer), agent repo commit `d2c7935`.

Residual honesty: the survivorship counter stands as a cost note —
obscure-first wins on signal-per-read in the one measured case;
the doctrine bets the subconscious matcher amortizes the rest.
