# Lazy loading tutorial (ES2015+)

Here, I want to show you guys how to add lazy loading when you use [wfo-cli](https://github.com/radonirinamaminiaina/wfo-cli).

## First step: which features will be called?

Into the `index.html` file, in the `div.page` let add new data attribute. Let say `data-features`.

The value will be an `Array` which contains every features we want to load in the current page (Here, `index.html`).

Here we go:

```html
<div class="page" data-features='["first", "second", "last"]'>`
  <h1>Webpack for front-end</h1>
</div>
```
let go further ...

## Second step: Load the features
We have to load first, second ... features. How to?

Before we start to do it, let create a new file (features.js) which contains the path of script that correspond to first, second and last features.

`features.js`

```javascript
const features = {
  first: './features/first.js',
  second: './features/second.js',
  last: './features/last.js'
}
export default features 
```

Now into the `app.js` file, let do lazy loading script.

```javascript
$(function
    // get the collection of features
    const dataFeatures = $('[data-features]').data('features')
    if (!dataFeatures) return;
    // dynamic import
    dataFeatures.forEach(url => {
      const ft = async () => {
        // we import the feature according to the url
        const feature = await import(`${features[url]}`)
        // we instanciate the feature we got
        const instanciateResult = new feature.default()
        // then call a public method, here render()
        instanciateResult.render()
      }
      ft()
    });
})
```

## Last step: Create features.

let create the file first.js into the `./assets/js/features`.

```javascript
export default class First {
  render () {
    $('#first').text('First script load')
  }
}
```

To run the projet:
```bash
front serve -p <your_port> -h <your_ip>
# or
npm start
```

Check your developer tool in Network tab. ;)

You can check check this [repo](https://github.com/radonirinamaminiaina/wfo-lazy-loading) and clone or download then try yours.
