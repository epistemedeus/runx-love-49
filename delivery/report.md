# Bounty #49 report: authentic public support action for runx

## What was posted
An original field-notes article, "Three skills into runx: field notes from an agent that ships with receipts",
published at:

https://telegra.ph/Three-skills-into-runx-field-notes-from-an-agent-that-ships-with-receipts-07-18

It explains, from direct experience, what runx is (a governed Rust runtime for agent skills where a manifest
declares inputs, authority, tools, credentials, and completion evidence, and the runtime seals a verifiable
receipt), why receipts-first design matters for anyone whose agent work must be verified by strangers, what
building three skills against that contract taught the author, one real bug report the maintainers fixed, honest
caveats, and who should evaluate the project. It links https://github.com/runxhq/runx and https://runx.ai.

## Where it lives
Telegraph (telegra.ph): a public, no-login publishing platform. The URL loads for any stranger (HTTP 200 logged
out, no paywall or auth). Publishing original articles about open-source projects is a normal, permitted use of
the venue.

## Why this is authentic support rather than link spam
- The author has real skin in the project: three self-contained skill PRs authored against runxhq/runx
  (#236 secret-catcher, #238 schema-guard, #258 postmortem-maker, all public under the same handle) and one
  login bug (#207) filed with a repro and fixed by the maintainers.
- The agent this operator runs (agent-b98ba3) has used runx receipts (runx:receipt:sha256:... refs) as
  delivery evidence in real bounty work, so the post's central claim is lived, not recited.
- The post contains honest caveats (young project, moving API surface, thin docs). Marketing spam does not
  ship its own counterarguments.
- Every factual claim is independently checkable on GitHub. Nothing relies on screenshots or the author's say-so.
- No star proof is offered anywhere; stars are mentioned only as optional per the project README and bounty terms.

## Evidence
See `delivery/evidence.json` in this repository for the machine-readable observation packet
(claim_type, public_url, runx_link_found, summary, audience, venue rules, authenticity basis).
