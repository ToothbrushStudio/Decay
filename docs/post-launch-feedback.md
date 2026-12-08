# Decay: post-launch feedback and tier rebalance

*Written Dec 2026, after the v1.0.0.0 launch. Status: planning; nothing here
is decided.*

## What happened

- v1.0.0.0 published on itch.io (Windows zip and console edition).
- 14 views, 4 downloads (all friends and family), no sales.
- Two self-promotion posts on Reddit got views but no interaction; most
  subreddits remove self-promotion.
- Likely causes: no existing audience, and a utility on a storefront where
  people are looking for games. The sample is too small to judge the app.

## Feedback plan

Ask a handful of friends and family to use Decay and report back. Keep the
questions concrete:

1. What did you try first?
2. Where did you get stuck or confused?
3. Did the Help tab and the send guide make sense? Did the image survive the
   way you sent it?
4. Would you send a Decay image to someone? Who, and why?
5. Which features did you use? Which did you ignore?
6. What, if anything, would you pay for?

Record the answers here (or in a dated file next to this one) and use them to
decide the tier rebalance below and what, if anything, v2 should do.

## Proposed tier rebalance (not decided)

Idea: move the three procedural carrier categories and Rot mode into **Free**,
leaving **Pro** as **custom carrier images** (and possibly no watermark).
Reasoning: custom images are the only feature anyone would plausibly pay for;
the generated carriers and Rot are unlikely to move a purchase.

Notes:

- It only loosens limits, so existing Pro keys (500 generated for itch) keep
  working unchanged. It can ship as a 1.x update and does not depend on the v2
  resilient-mode gate (100 Pro sales).
- With the generated carriers free, Pro would be thin. Decide whether the
  watermark stays a Pro-only removal, and whether intensity control belongs in
  Free.
- The planned Studio tier (see roadmap-v2-v3.md) is defined as "Pro plus
  extras", so it needs re-checking against the new Pro contents.
- Gating lives in `Decay.Licensing` and the tier checks in the app; the
  `WatermarkAndTierTests` style of test should cover whatever changes. The
  frozen payload format and render pipelines are not affected.
- Update the store copy (`launch-copy.md`), the itch.io page and the website
  Decay page to match if this ships.

## Audience

Decay's best asset is its reveal animation. A short clip, and a public
"decode this image" puzzle with a passphrase hint, will do more than store
copy. Decrypting is free forever, so recipients of an image can always open
it. See the studio plan's Audience & Marketing section for the overall
routine.
