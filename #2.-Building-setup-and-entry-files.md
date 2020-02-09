# Webpack config

1. Specifies environment (i.e. production or development)

2. Define entry file (index.js) where JS imports are specified. This includes compilation JS modules and call it as a function for render.

3. Define output file (main.js) containing output configuration.

4. Define loaders for css, files and media.

```javascript
./webpack.config.js

const path = require('path');

module.exports = {
  mode: 'production',
  entry: './src/index.js',
  output: {
    filename: 'main.js',
    path: path.resolve(__dirname, 'dist'),
  },
  module: {
    rules: [
      {
        test: /\.css$/,
        use: [
          'style-loader',
          'css-loader',
        ],
      },
      {
        test: /\.(png|svg|jpg|gif|jpeg)$/,
        use: [
          'file-loader',
        ],
      },
      {
        test: /\.(png|jpg)$/,
        include: path.join(__dirname, 'dist/media'),
        loader: 'file-loader',
      },
    ],
  },
};
```

# Entry file (index.js)

Set up importation of JS modules

```javascript
.src/index.js

import jumbotron from './modules/jumbotron';
import menu from './modules/menu';
import gallery from './modules/gallery';
import contact from './modules/contact';
import socialMedia from './modules/socialMedia';

```

Initial page loader

```javascript
.src/index.js

const filling = document.getElementById('content');

const start = () => {
  filling.innerHTML = '';
  filling.appendChild(jumbotron());
};

start();
``

Setup eventlistener for users than toggle between JS modules on HTML page

# Entry file (index.js)

Set up importation of JS modules

```javascript
.src/index.js

const homePage = document.getElementById('#home');
const menuPage = document.getElementById('#menu');
const galleryPage = document.getElementById('#gallery');
const contactPage = document.getElementById('#contact');

const togglePage = (event) => {
  if (event.target === homePage) {
    start();
  } else if (event.target === menuPage) {
    filling.innerHTML = '';
    filling.appendChild(menu());
  } else if (event.target === galleryPage) {
    filling.innerHTML = '';
    filling.appendChild(gallery());
  } else {
    filling.innerHTML = '';
    filling.appendChild(contact());
    filling.appendChild(socialMedia());
  }
};

homePage.addEventListener('click', togglePage);
menuPage.addEventListener('click', togglePage);
galleryPage.addEventListener('click', togglePage);
contactPage.addEventListener('click', togglePage);
```