1.Easier to create universal apps.

2.A universal app is used to describe JavaScript code that can execute both on the client and the server side.

3.SPA takes long load time, and google struggles with them because there's no content initially on the page to crawl for SEO purposes. All the content is generated with js after the fact.

4.But in nuxt, instead of having a blank index.html page, we're preloading the application on a web server and sending rendered HTML as the response to a browser request for every route in order to speed up load times and improve SEO by making it easier for Google to crawl the page.

With a universal application, there will be content on the page like <title> tags and <meta> tags in the <head> and <h1> tags in the <body>before any JavaScript has loaded. Those tags help crawlers determine what’s on the page.

5.To decide if you’re rendering something on the client or on the server, we can use access properties like **isServer** and **isCient** on our component.

6.**no-ssr** component is used to purposely prevent the component form rendering on the server side.
```sh
<no-ssr placeholder="Loading...">
    <!-- this component will only be rendered on client-side -->
    <comments />
</no-ssr>
```
7.**asyncData** method inside components can be used to fetch data and render it on the server side.
```sh
export default {
  data () {
    return { project: 'default' }
  },
  asyncData (context) {
    return { project: 'nuxt' }
  }
}
```
asyncData is called every time before loading the component (only for page components). It can be called from the server-side or before navigating to the corresponding route. This method receives the context object as the first argument, you can use it to fetch some data and return the component data.

The result from asyncData will be merged with data.

8.Static Generated (Pre Rendering)
```sh
nuxt generate
```
This command generates a completely static version of your website. It will generate HTML for every one of your routes and put it inside of its own file.


9.Nuxt uses a library called vue-meta to handle the **<head>** element in each of your pages. A page is just Nuxt’s term for a route, and each one lives inside of a pages folder.
Nuxt gives you three ways to set up the <head> element within your application’s pages.


a) Setting up default meta tags for all pages by setting up the **head** property in the **nuxt.config.js** file.
```sh
module.exports = {
  head: {
    titleTemplate: '%s - Nuxt.js',
    meta: [ // Each object in this array is its own meta tag
      { charset: 'utf-8' },
      { name: 'viewport', content: 'width=device-width, initial scale=1' },
      { hid: 'description', name: 'description', content: 'Meta description' }
    ]
  }
};
```

b) Setting up meta tags for your pages individually
**Nuxt** will overwrite whatever you set as the default in the **nuxt.config.js** file.

```sh
<template>
  <h1>About Page</h1>
</template>

<script>
export default {
  head () {
    return {
      title: 'About Us - Nuxt.js',
      meta: [
        { hid: 'description', name: 'description', content: 'About our company Nuxt.js ' }
      ]
    }
  }
}
</script>
```

c) Setting up meta tags for your dynamic pages - pages where there’s one route that can be rendered differently.
Dynamic routes are defined by prefixing your .vue component or directory in the pages folder with an underscore.

And inside of the head method, you’d have access to your component data with this. You can use the data you have access to inside of the this property to customize how your meta tags are rendered with the data of your component.

example of how the meta tags for that user profile page could be rendered:


```sh
<script>
  head () {
    let user = this.user;
    
    return {
      title: `${user.fullName} @(${user.userName}) - Nuxt.js`,
      meta: [{
        hid: `iOSUrl`,
        property: 'al:ios:url',
        content: `myapp://user?screen_name=${user.userName}`
      },
      {
        hid: `description`,
        name: 'description',
        content: `${user.fullName}'s public profile at Nuxt.js`
      }]
    }
  }
</script>
```

10. **hid**
You might have noticed the hid property in the meta tag examples from above. That’s a property that’s being used to help mitigate default `vue-meta` behavior.

By default, when using `vue-meta`, it will create duplicate tags instead of replacing the original tag. But Google can penalize you for having duplicate tags when it crawls your website, so it’s best to always have a unique hid property on each of your meta tags to uniquely identify them. Having the hid property will signal to `vue-meta` to replace the tag instead of duplicating it.

To avoid any duplication when used in child component, please give an unique identifier with the `hid` key.

For the meta description, you need to add the unique identifier hid so vue-meta will know that it has to overwrite the default tag.

Your `nuxt.config.js`:
```sh
...head: {
    title: 'starter',
    meta: [
      { charset: 'utf-8' },
      { name: 'viewport', content: 'width=device-width, initial-scale=1' },
      { name: 'keywords', content: 'keyword 1, keyword 2'},
      { hid: 'description', name: 'description', content: 'This is the generic description.'}
    ],
  },
...
```

An then in your individual page:
```sh
export default {
  head () {
    return {
      title: `Page 1 (${this.name}-side)`,
      meta: [
        { hid: 'description', name: 'description', content: 'Page 1 description' }
      ]
    }
  }
}
```


