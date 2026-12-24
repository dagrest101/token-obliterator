# token-obliterator
Archive of Token Obliterator project materials from ChatGPT and Grok Bot.

## Project overview

Token Obliterator is a satirical clicker/idle game about obliterating an AI budget. Players attack a purple token, accumulate simulated usage and Ash, buy upgrades and automatic burners, and watch the world deteriorate as cumulative tokens rise. The project has evolved through independently preserved prototypes; the archives are not a single merged release.

## Intended live experience

The requested direction is a short, skippable simulation tutorial followed by an opt-in connection to a supported AI account, ownership verification, a spending waiver and explicit arming. Authorized clicks would trigger bounded inference; spending limits, separate automatic-burn authorization, verified usage, estimated cost and an emergency shutdown are intended safeguards. This is a product goal, not evidence of a live service. Afterburn's tutorial and provider demo remain offline; its provider marks and waiver text do not constitute real login, signature or metered use.

## Afterburn offline baseline

The Afterburn handoff contains a self-contained offline HTML game and the earlier Grasslands rollback. A click, tap or Space burns one simulated token and earns one Ash; purchases lower the Ash balance but not the cumulative total. Automatic burners work during active play, with boosts, world progression, five starter avatars for Party/challenges, local save and a self-reported 10-second race. The separate older payment storyboard is reference material, not wired into Afterburn.

The handoff reports an exact rebuild, 41 model test groups and 256 decoded preview frames; the later browser rerun was incomplete, so those results should not be generalized to other branches. A known query-string path can reset a save: open the plain HTML without a query string and use isolated test data. Saves are local to the browser/profile and path; there is no account sync or export in that baseline.

Collection status: additional ChatGPT and Grok materials are still being inventoried; this README is not yet a complete record and does not cover inaccessible conversations. Branch status should not be inferred from a name.

## ChatGPT archives

Token-Obliterator-Afterburn-Claude-Handoff.zip: Afterburn handoff bundle with offline baseline, rollback, source, assets, tests and docs.

Token-Obliterator-Archive-update.zip: Earlier archive containing 11 previous versions that predate the Afterburn and Connected Works bundles.

Token-Obliterator-Connected-Works.zip: Connected Works 3.1 server, UI, worker and tests with a local simulated demo; no payment service or live AI account was activated.
