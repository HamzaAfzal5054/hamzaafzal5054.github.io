# How I will add the next case study

## Where it goes

The next case will be added to the **Evidence** section of `index.html` in this portfolio repository. Its supporting notebook and reproducible code will remain in the public [`Fly-Rank-internship`](https://github.com/HamzaAfzal5054/Fly-Rank-internship) repository. The portfolio card will link to that evidence.

## The repeatable three-beat process

1. **Problem:** Write two or three plain-language sentences naming the decision, the person who acts, the available data, and the cost of a wrong answer.
2. **What I did:** Summarize the method, baseline, validation split, metric, leakage controls, and one important trade-off. Link to the executed notebook rather than copying all technical detail into the website.
3. **What came of it:** Report the measured result against the frozen baseline, one weak or failed result, the practical recommendation, and what the evidence cannot claim.
4. Add the case card to `index.html`, update the portfolio agent answers in `app.js`, check the page on desktop and mobile, and push to `main`. GitHub Pages publishes the update automatically.

## Named next piece

**Client-holdout model comparison:** compare logistic regression, decision tree, and random forest rankings against the frozen Week 4 baseline using the same content slice and precision@50. The case will emphasize grouped client holdout, leakage exclusions, and whether the learned ranking creates real lift over the transparent rule.

## Reminder evidence

A recurring reminder named **Portfolio case-study reminder** is active in Codex for the **first day of every month at 9:00 AM local time**. Its instruction is to add the client-holdout model comparison using the three-beat structure above.

## Preserved build context

This repository is the durable project context. It preserves the copy, visual identity, layout, portfolio-agent behavior, social card, and deployment configuration in `index.html`, `styles.css`, `app.js`, and `assets/og.png`. The next case is an edit to an existing system, not a rebuild.
