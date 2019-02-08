The portal components can be logically divided into two categories: *code* and *data*.

*Code* is maintained in this repository and includes:

- Widgets - represent visual elements and combine HTML, JavaScript, styling ability, settings, and data mapping. Examples are an image, a text paragraph, a form, a list of APIs etc.
- Styling definitions - specify how widgets can be styled.
- Engine - generates static webpages from portal data and is written in JavaScript.
- Visual editor - allows for in-browser customization and authoring experience.

*Data* is divided into two subcategories: *portal data* and *API Management data*.

*Portal data* is specific to the portal and includes:

- Pages - for example, landing page, API tutorials, blog posts.
- Media - images, animations and other file-based content.
- Layouts - structure of page, including placement of widgets.
- Styles - values for styling definitions, e.g. fonts, colors, borders.
- Settings - configuration, e.g. favicon, website metadata.

*Portal data*, except for media, is expressed as JSON documents.

*API Management data* includes entities such as APIs, Operations, Products, Subscriptions.

## Next steps

Learn about [[Local development]].