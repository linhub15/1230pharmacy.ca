# Dev

Install Hugo and [Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass). Make sure the `sass` executable is on your `PATH` so Hugo can compile the site's SCSS.

* `hugo` builds the site into `public/`.
* `hugo serve` starts the local preview with live reload.

## 3rd Party Dependencies
* Bootstrap v5.1.1
 


## Image Manipulation
* resize with named output `convert -resize 50% image.jpg out.jpg`
* resize with aspect ratio `mogrify -resize 50% *.jpg`
* resize to specific dimensions `mogrify -resize 500x200 *.png` 
* compress `jpegoptim *.jpg`
