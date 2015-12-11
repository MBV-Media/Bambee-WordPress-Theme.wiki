The *Bambee-WordPress-Theme* comes with a SASS mixin for easy sprite usage.

# Create a sprite the Compass way
Compass has the power to create sprites for a collection of single images (`*.png`) grouped by directories.

For example, if you have multiple different social media icons, your `img` directory could look like this:
- img
  - sprites
    - socials
      - facebook.png
      - twitter.png
      - google-plus.png

To create a sprite with all images inside the `socials` directory, create a new `sprite-map` in the first line of the `css/partials/_base.scss` file.
```sass
$socials: sprite-map('sprites/socials/*.png');
```

# Use a sprite the Bambee way
Now that you have created a `sprite-map`, you can use the `bambee-sprite` mixin
```sass
.social {
  &.facebook {
    @include bambee-sprite($socials, facebook);
  }

  &.twitter {
    @include bambee-sprite($socials, twitter);
  }

  &.google-plus {
    @include bambee-sprite($socials, google-plus);
  }
}
```
This was it. The `bambee-sprite` mixin generates the `background-image`, `background-position`, `width` and `height` properties.