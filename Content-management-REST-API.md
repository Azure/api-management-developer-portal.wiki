
New developer portal is a static web application that relies on *content management API*. *Content management API* is just another endpoint in the [Azure Management REST API](https://docs.microsoft.com/en-us/rest/api/apimanagement/apimanagementrest/api-management-rest).

The content of the portal (pages, blog posts, etc.) is managed primarily by two endpoints: **content types** and **content items**. They are accessible directly as well as through the ARM API.

Unlike classic CMS'es, which store the content in HTML, the developer portal outputs structured JSON. Every element, from a page layout to a hyperlink, has a strictly-defined contract. This allows to:

- Fully abstract data from its presentation
- Ensure content consistency
- Avoid mixing different types of data
- Build JSON-based ARM templates
- ... and more.

## Authentication

Authentication for the content management endpoints is the same as for other API Management REST endpoints. You need to [acquire a Shared Access Signature](https://docs.microsoft.com/en-us/rest/api/apimanagement/apimanagementrest/azure-api-management-rest-api-authentication) to issue an API call.

## Content types

Content type is an entity describing a content item: its type, structure, validation rules, and constraints.

The following content types are pre-created: *Pages*, *Layouts*, *Blog posts*, *Blobs*, *URLs*, *Design blocks*, *Styles*, *Documents*.

### Get

Retrieve all content types:

```
GET /contentTypes
```

Response example:

```json
{
    "value": [{ ... }, { ... }, { ... }],
    "count": 8,
    "nextLink": null
}
```

### Create or update (coming soon)

Manage a content type:

```json
GET,PUT,PATCH,DELETE /contentTypes/{contentTypeId}

{
   "id": "/subscriptions/{subscriptionId}/.../contentTypes/page",
   "type": "Microsoft.ApiManagement/service/contentTypes",
   "name": "page",
   "properties": {
       "name": "page",
       "displayName": "Page",
       "description": "A regular page.",
       "version": 3,
       "created": "2018-11-09T19:30:59.871Z",
       "updated": "2018-11-09T19:30:59.871Z",
       "fields": [{
           "name": "title",
           "type": "text", /* text, number, dateTime, reference, boolean, object */
           "indexed": true,
           "validation": {
               "required": true,
               "unique": true,
               "pattern": "\\w",
               "maxLength": 100
           }
       }, ... ]
   }
}
```

## Content items

Content item contains data described by a content type.

### Get

Pull all content items of a content type:

```json
GET /contentTypes/{contentTypeId}/contentItems
```

Response example:

```json
{
    "value": [{ ... }, { ... }, { ... }],
    "count": 100,
    "nextLink": "/contentTypes/page/contentItems?$skip=15&api-version=2018-06-01-preview"
}
```

Filtering and ordering:

```url
GET /contentTypes/page/contentItems/about?$filter=contains(title,'about')&$orderby=title
```

[Learn more about OData support](#odata-support).

### Create or update

Manage a content item:

```
GET,PUT,DELETE /contentTypes/{contentTypeId}/contentItems/{contentItemId}
```

Response example:

```json
{
   "id": "/subscriptions/{subscriptionId}/.../contentItems/about",
   "type": "Microsoft.ApiManagement/service/contentItems",
   "name": "about",
   "properties": {
       "en_us": {
           "title": "About",
           "description": "Short story about the company.",
           "keywords": "company, about",
           "contentType": "../contentTypes/page",
           "contentTypeVersion": 3,
           "permalink": "/en-us/about",
           "documentId": ".../contentTypes/document/contentItems/{documentId}"
       },
       "ru_ru": {
           "title": "О нас",
           "description": "Наша история.",
           "keywords": "компания, о нас",
           "contentType": "../contentTypes/page",
           "contentTypeVersion": 3,
           "permalink": "/ru-ru/about",
           "documentId": ".../contentTypes/document/contentItems/{documentId}"
       }
   }
}
```

## OData support

Content management API supports OData operations: filtering, ordering, selecting, and expanding.

### Filtering

Allows to filter the queried collection by one or more entity properties:

Example:

```
GET /contentTypes/page/contentItems?$filter=title eq 'about'
```

A few other options:

```
$filter=contains(title,'ab')
```

```
$filter=startswith(title,'hom')
```

```
$filter=endswith(title,'me')
```

### Ordering

Allows ordering the requested collection by a property of an entity.

Example:

```
GET /contentTypes/page/contentItems?$orderby=en_us/title desc
```

### Selecting (coming soon)

Allows to pick properties of an entity to return in response:

Example:

```
GET /contentTypes/page/contentItems?$select=en_us/title,en_us/keywords
```

### Expanding (coming soon)

Allows to include an object referenced by a property:

Example:

```
GET /contentTypes/page/contentItems/about?$expand=document
```