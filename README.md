# SeniorGuard

**Scam awareness for older adults · PHP · JavaScript · MariaDB · Tailwind CSS**

An urgent text says your account is locked and asks you to follow a link. What would help you decide whether to trust it? I built SeniorGuard to explore how a warning could explain the risk and give someone a way to ask a trusted person for help.

![SeniorGuard shows a possible scam, explains the pressure to click, then asks the user to confirm a simulated request for help.](seniorguard-demo.gif)

*Screens from the local prototype. The scan uses preset results, and the caregiver request sends no text message.*

[View individual screens on my portfolio](https://yammany-rollins.vercel.app/seniorguard.html#evidence)

## How I designed the warning

- **Make the risk easy to spot.** I paired a large X with the words “Possible scam” so the warning still makes sense without relying on color.
- **Explain the clues.** “What did the app see?” explains how the message pairs an unfamiliar link with pressure to act quickly. The explanation stays out of the way until the user asks for it.
- **Give the user a choice.** The help screen names the sample caregiver and lets the user confirm or cancel before the simulated request goes through.

## What I built and tested

PHP reads the latest sample message and its saved classification from MariaDB. JavaScript displays a short scan animation before showing the corresponding result. The history page lists saved messages with the newest first.

With help restoring the project in XAMPP, I imported the original SQL backup into a separate database. It contained two sample messages and one fictional caregiver. The latest message triggered the warning, so I temporarily selected the other record by ID to check the safe screen. I also checked the expandable explanation, caregiver confirmation, and message history.

The prototype demonstrates how someone might respond to a warning. It doesn't read incoming texts or detect scams automatically. A next step would be to ask older adults to try both examples and explain which clues influenced their decision.

I developed this academic prototype in April 2026 and revisited it in December 2026. This public repository contains the overview and demo only.

[Full case study](https://yammany-rollins.vercel.app/seniorguard.html) · [Yammany Rollins](https://github.com/yammanyrollins12712-eng)
