# full-homework

## Keep the testimonial portrait anchored to its section

The portrait `.container3 .woman` in [main.css](practice-startkit/styles/main.css) is absolutely positioned at `top: 1630px`, while its `.container3` has no declared positioning context. Editing earlier sections can therefore displace the portrait from its quote. When adapting the design, establish the testimonial container as the positioning context or use a normal-flow two-column layout. Check placement after adding a line of copy above the testimonial.
