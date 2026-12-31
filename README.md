# full-homework

## Check image cropping on the image element rather than the card

The `.hero .cards` rule in [practice-startkit/styles/main.css](practice-startkit/styles/main.css) assigns `object-fit: cover` to a `div`. The platform images in [index.html](practice-startkit/index.html) are children of those cards. The property applies to replaced elements such as images, not to the container's descendant content. When normalizing logo dimensions, inspect each image and size that image explicitly before choosing `object-fit: contain` to preserve its artwork.
