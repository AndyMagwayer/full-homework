# full-homework

## Do not confuse card hover cues with real actions

The social-media cards in [practice-startkit/index.html](practice-startkit/index.html) are plain `div` elements with logos, headings and paragraphs. [main.css](practice-startkit/styles/main.css) gives them `cursor: pointer`, but no interactive controls are present. When publishing a static preview, remove misleading click affordances; when implementing a genuine action, use a native link or button and verify it can receive keyboard focus and activation.
