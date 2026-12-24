# full-homework

## Inspect the social card animation declaration

The `.hero .cards` rule in [practice-startkit/styles/main.css](practice-startkit/styles/main.css) declares `transition: 0.5px`. A transition duration requires a time unit, so that value is invalid. The same rule uses `top: 0` without positioning. If adapting the card for a hover effect, inspect the computed transition and then choose an explicit transform or positioned offset, together with a duration in seconds.
