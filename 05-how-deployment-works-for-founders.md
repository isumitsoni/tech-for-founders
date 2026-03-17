# How Deployment Works for Founders

## Concept in plain language
A shipped prototype and a production system are not the same thing.

Founders should understand:
- `staging` is where things are tested before users see them
- `production` is the live environment
- `feature flags` make rollout safer
- `rollback` is how you recover quickly when something breaks

## Why this matters for founder work
- It keeps you from mistaking demo speed for launch readiness.
- It helps you evaluate whether a team has operational discipline.
- It reduces the chance of a bad launch that burns trust.

## Real example
Your contractor says the feature is finished because it works on their machine.

You now know to ask:
- has it been tested in staging?
- what happens if the third-party API fails?
- what monitoring exists in production?
- what is the rollback plan?

## One question you can now answer in a meeting
"If this goes wrong after launch, what is our recovery path in the first 30 minutes?"
