The portal components can be logically divided into two categories: *code* and *data*.

*Code* is maintained in this repository and includes:

- Widgets - which represent visual elements and combine HTML, JavaScript, styling ability, settings, and data mapping. Examples are an image, a text paragraph, a form, a list of APIs etc.
- Styling definitions - which specify how widgets can be styled.
- Engine - which generates static webpages from portal data and is written in JavaScript.
- Visual editor - which allows for in-browser customization and authoring experience.

*Data* is divided into two subcategories: *portal data* and *API Management data*.

*Portal data* is specific to the portal and includes:

- Pages - for example, landing page, API tutorials, blog posts.
- Media - images, animations and other file-based content.
- Layouts - templates, which are matched against a URL and define how pages are displayed.
- Styles - values for styling definitions, e.g. fonts, colors, borders.
- Settings - configuration, e.g. favicon, website metadata.

*Portal data*, except for media, is expressed as JSON documents.

*API Management data* includes entities such as APIs, Operations, Products, Subscriptions.

The portal is based on our own fork of the [Paperbits framework](http://paperbits.io/). We extended the original Paperbits functionality to provide API Management-specific widgets (e.g., a list of APIs, a list of Products). We also implemented a connector to an API Management instance for saving and retrieving content (e.g., pages, configuration, styling).

## Next steps

Learn about [[Self-hosting the portal]].
