You can install angular-star-rating in many ways. The main installing process is described below.  

As a precondition i consider you have an assets folder that is included in the bundled version. (by default if you use the angular-cli).

# Get angular-star-rating:

- clone & build this repository
- [download as .zip](https://github.com/BioPhoton/angular-star-rating/archive/master.zip)
- via [npm](https://www.npmjs.com/package/angular-star-rating): by running `$ npm install angular-star-rating --save` from your console
- via [yarn](https://yarnpkg.com/en/package/angular-star-rating): by running `$ npm install angular-star-rating --save` from your console

# Install the angular-star-rating package

Now you can import your library in your angular application by running:

`$ npm install angular-star-rating --save`

or to install a specific version mention it after the @ sign

`$ npm install angular-star-rating@3.0.8 --save`

Copy the images from your `./node_modules/angular-star-rating/assets/images` folder into `./src/assets/images` folder.

Also import the `star.rating.scss` file i.e. import it in your `styles.scss` file with @import `"~angular-star-rating/assets/scss/star-rating";`

In your `app.module.ts` import the `StarRatingModule` to your Angular `AppModule`: