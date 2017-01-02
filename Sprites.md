The *Bambee-WordPress-Theme* makes use of the gulp plugin [`spritesmith-multi`](https://www.npmjs.com/package/gulp.spritesmith-multi).

# Create a sprite
Spritesmith has the power to create sprites for a collection of single images (`*.png`) grouped by directories.

For example, if you have multiple different social media icons, your `img` directory could look like this:
- img
  - sprites
    - socials
      - facebook.png
      - twitter.png
      - google-plus.png

Once you run `gulp` one sprite will be created out of each subdirectory of the sprites directory along with additional CSS. The above example would create the following CSS:
```
.sp-socials {
  background-image: url(../img/socials.png);
}

.sp-socials__facebook {
  background-position: 0px 0px;
  width: 43px;
  height: 43px;
}
.sp-socials__google-plus {
  background-position: -43px 0px;
  width: 43px;
  height: 43px;
}
.sp-socials__twitter {
  background-position: 0px -43px;
  width: 43px;
  height: 43px;
}
```

*Attantion* the `sprites` directory is not watched by the `watch` task