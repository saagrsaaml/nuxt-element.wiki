1.Easier to create universal apps.

2.A universal app is used to describe JavaScript code that can execute both on the client and the server side.

3.SPA takes long load time, and google struggles with them because there's no content initially on the page to crawl for SEO purposes. All the content is generated with js after the fact.

4.But in nuxt, instead of having a blank index.html page, we're preloading the application on a web server and sending rendered HTML as the response to a browser request for every route in order to speed up load times and improve SEO by making it easier for Google to crawl the page.

5.To decide if you’re rendering something on the client or on the server, we can use access properties like **isServer** and **isCient** on our component.

6.**no-ssr** component is used to purposely prevent the component form rendering on the server side.

`  <no-ssr placeholder="Loading...">`
      `<!-- this component will only be rendered on client-side -->`
      `<comments />`
  `</no-ssr>`
