**How it works**
This is what happens when a user visits a Nuxt.js app or navigates to one of its pages via `<nuxt-link>`:

    1.When the user initially visits the app, if the `nuxtServerInit` action is defined in the store,` Nuxt.js` will call it and update the store.
    2.Next, it executes any existing middleware for the page being visited. Nuxt checks the nuxt.config.js file first for global middleware, then checks the matching layout file (for the requested page), and finally checks the page and its children for middleware — middleware are prioritized in that order.
    3.If the route being visited is a dynamic route, and a `validate()` method exists for it, the route is validated.
    4.Then, Nuxt.js calls the `asyncData()` and `fetch()` methods to load data before rendering the page. The `asyncData()` method is used for fetching data and rendering it on the server-side, while the `fetch()` method is used to fill the store before rendering the page.
    5.At the final step, the page (containing all the proper data) is rendered.


The first thing to understand is the `pages`. A page in Nuxt is kind of a `route`. It's a Vue component that will be automatically added to the application routes. For instance, in the default files, you have this component: `pages/index.vue`. This component will be rendered when you hit your application root URL at `http://localhost:3000` (if you're running the dev server).

If you want to create a products page, you could add a component named `products.vue` in the `pages` folder and then you would get this URL working: https://localhost:3000/products.

Nuxt takes care of the routing automatically; you don't have to register routes or anything. The component will be mounted instantly, and you will even be able to render a statically generated site with it. We'll do this later in the tutorial.

There's also another important concept in Nuxt: `components`. You'll see this folder in the project created by the starter template. In it, you'll want to add child components to be used in your pages. We'll create one in the post.

Another thing we'll see are the `layouts`. Layouts are used to define the skeleton of your site, it's usually where you will add your navigation and footer for example.

Last thing we'll tackle is the `nuxt.config.js` file. It allows you to define which libraries or CSS you want to include globally.

You can also add your own configuration settings if needed. This is what we'll do first, with Cockpit settings. We'll use these when calling Cockpit CMS API to retrieve products data.

Configuring Nuxt.js

Open `nuxt.config.js` and add:
```sh
env: {
  cockpit: {
    apiUrl: 'https://<cockpit-url>/index.php/rest/api',
    apiToken: '<api-token>',
    baseUrl: 'https://<cockpit-url>'
  }
}
```

Nuxt provides a very awesome method for pages component: asyncData. It's important to know that this method can't be used in child components, only in pages components.

This method will allow us to fetch data remotely before rendering the page itself. It's especially useful when creating a static site!