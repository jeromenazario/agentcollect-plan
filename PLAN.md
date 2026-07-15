# Detecting UX bugs from AgentCollect's session data

## Framing

I'm planning a system that detects broken UX from user behavior, not a fix for any specific bug. I've built something like this before. My clinic kiosk noticed when staff kept retrying the face scan and asked them if something was wrong. The difference here is that AgentCollect can't ask. A debtor who hits a broken payment button just leaves, so everything has to be inferred from behavior alone.

The common bugs are usually simple things, a missing loading indicator when something takes too long, or a button that isn't wired up at all.

So the detection question is, how do I see user frustration? For example, a user spamming a button, and not just one user but several. That's why "is it broken, or intended?" is the question everything comes back to.

## Surfaces

Payment flows are sequential, a click should advance you to the next step. Dashboards are exploratory, fast repeated clicks are normal there. The same signal means different things on each surface, so each needs different thresholds. For example, someone at a 9-to-5 job clicks search and filter buttons all day while a payment is a step-by-step process.

## Signals I'd start from

1. Repeated attempts: the signal my kiosk used, the same action retried over and over in a short window.
2. Expected next event never fired: the silent leaver. A click happens, but the next step it should trigger never does.

## Broken, or intended?

It's broken when several users have frustration attempts on the same thing and it doesn't advance to the second screen when it's supposed to after clicking the button (that wouldn't happen if the button were working), or when it's just slow and doesn't show the user a loading screen.

It's an innocent explanation if the user's connection isn't working properly.

It's intended if they leave the site entirely even after a "if you leave, you'll lose your progress" prompt, they chose to leave, and they hadn't filled out any required fields. A filled-out form shows intent. Someone who completed the required fields wanted to continue, so their leaving points at the product, not a change of mind.

When several users hit the same button in the same time window, the system should flag the element they're trying to click so the developers know exactly what to fix.

## Why this generalises

At the clinic, I built a PIN fallback because I knew face scan would fail. Even Apple's and Android's do. I just couldn't know when or how. Same logic here: instead of a list of known bugs, the detector watches for failure categories (frustration, silent stalls), so when a brand-new bug appears next month, it still produces one of those categories, frustrated users and stalled flows, and the detector still catches it.

## Privacy

Mask card fields. The payment page has card numbers, names, and amounts owed on it. The detector doesn't need any of that to spot frustration, it only needs clicks and timing. So sensitive fields get masked before the data ever reaches the system.

No raw replays to an external LLM. The system doesn't pipe recordings of real people paying real debts into ChatGPT or any outside AI to "analyze" them. That's someone's financial life leaving the building.

Retention limits. The system doesn't hoard session data forever. Keep it as long as needed to detect, then it goes.

## What I don't know / questions for you

**Does your PostHog capture the "expected next events", like the redirect or confirmation after a Pay click?**
Why: my silent-leaver signal depends on knowing the click happened but the next step never fired. Without those events, I can only detect the loud failures, not the quiet ones.
My default: I'd assume basic click and pageview events exist, and infer "payment succeeded" from reaching a confirmation page.
What changes: if you capture richer events, my detection gets much more precise. If you don't, adding those events becomes my first recommendation.

**Do you tag payment success?**
Why: a tagged success is the cleanest proof a flow worked, versus guessing from page navigation.
My default: if a user reaches the final/confirmation page, I'd treat the flow as done, but that's inference, and it leaves open questions like "did the payment really push through?".
What changes: a tagged success verifies the system did its job as well as the user, so I can separate "user finished" from "payment actually succeeded", and detect the case where users complete the flow but payments silently fail.

**What's normal click-rate on the dashboard?**
Why: so fast clicking by regular users doesn't get flagged as frustration.
My default: the 9-to-5 worker hammering filters and search is regular behavior, so I'd treat repeated
