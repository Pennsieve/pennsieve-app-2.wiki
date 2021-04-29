Welcome to the pennsieve-app wiki!

## Vue References

### Components Basics
https://vuejs.org/v2/guide/components.html

### Vue Docs
https://vuejs.org/

### Vue Style Guide
https://vuejs.org/v2/style-guide/

### Vue Cookbook
https://vuejs.org/v2/cookbook/

### Vue Discord
https://chat.vuejs.org/

### Awesome Vue.js
A curated list of awesome things related to Vue.js

https://github.com/vuejs/awesome-vue

## Adding an icon to the app
Using the [vue-svgicon](https://github.com/MMF-FE/vue-svgicon) system, icons are generated into components to be used throughout the app. View [vue-svgicon](https://github.com/MMF-FE/vue-svgicon) repo for component options.

- Add the svg file to `/static/icons`.
- Run `yarn generate-icons` to generate the icon components. These are put into `/src/assets/icons`.
- Add icon to the component: `<svg-icon name="settings" />`

Currently, all icons are being imported by `/src/main.js`.

### Icon resources
- https://poly-icon.appspot.com/
- https://materialdesignicons.com/