New developer portal is a static web application that heavily relies on Content management API, which is just another endpoint in the Azure API Management REST API. If you’re not familiar with it yet, please refer to the [documentation](https://docs.microsoft.com/rest/api/apimanagement/apimanagementrest/api-management-rest).

The content of the portal (pages, blog posts, etc.) is managed primarily by two endpoints: “content types” and “content items”. These and other endpoints are accessible directly and through ARM API. See details below in subsequent sections.

Unlike classic CMSes that store the content in form of HTML, the developer portal outputs structured JSON where every element from page layout to a hyperlink has its strictly-defined contract. This helps to fully abstract data from its presentation, ensure content consistency, avoid mixing different types of data, build JSON-based ARM templates and enable many other features.


## Authentication

Authentication for content management endpoints works exactly the same way as the rest of them. Therefore, in order to make a call, it requires you to have Shared Access Signature. The process of obtaining and using it is described [here](https://docs.microsoft.com/en-us/rest/api/apimanagement/apimanagementrest/azure-api-management-rest-api-authentication).

## Content types

A content type is an entity describing how a particular content item should look like: what is it, what fields does it have, their validation rules and constraints.

By default, there are several pre-created content types like: *Pages*, *Layouts*, *Blog posts*, *Blobs*, *URLs*, *Design blocks*, *Styles*, *Documents*.

### Get

Retrieve all content types:

```
GET /contentTypes
```

Response example:

```
{
    "value": [{ ... }, { ... }, { ... }],
    "count": 8,
    "nextLink": null
}
```

### Create or update

Manage a specific content type:

```
GET,PUT,PATCH,DELETE /contentTypes/{contentTypeId}
```

Note:

- You can't perform operations other than GET on the built-in content types
- Custom content types ids need to start with the `c-` prefix

Response example:

```json
{
    "id": "/contentTypes/page",
    "type": "Microsoft.ApiManagement/service/contentTypes",
    "name": "page",
    "properties": {
        "title": "Page",
        "description": "A regular page",
        "version": "1.0.0",
        "schema": {
            "properties": {
                "en_us": {
                    "$ref": "#/definitions/metadata"
                }
            },
            "additionalProperties": false,
            "definitions": {
                "metadata": {
                    "type": "object",
                    "properties": {
                        "title": {
                            "title": "Title",
                            "description": "Page title. This property gets included in SEO attributes.",
                            "type": "string",
                            "indexed": true
                        },
                        "description": {
                            "title": "Description",
                            "description": "Page description. This property gets included in SEO attributes.",
                            "type": "string",
                            "indexed": true
                        },
                        "keywords": {
                            "title": "Keywords",
                            "description": "Page keywords. This property gets included in SEO attributes.",
                            "type": "string",
                            "indexed": true
                        },
                        "permalink": {
                            "title": "Permalink",
                            "description": "Page permalink, e.g. '/about'.",
                            "type": "string",
                            "indexed": true
                        },
                        "documentId": {
                            "title": "Document ID",
                            "description": "Reference to page content document.",
                            "type": "string"
                        }
                    },
                    "additionalProperties": false,
                    "required": [
                        "title",
                        "permalink",
                        "documentId"
                    ]
                }
            }
        }
    }
}
```

## Content items

A content item is actual data described by a content type.

### Get

Pull all content items of specific content type:

```
GET /contentTypes/{contentTypeId}/contentItems
```

Response example:

```
{
    "value": [{ ... }, { ... }, { ... }],
    "count": 100,
    "nextLink": "/contentTypes/page/contentItems?$skip=15&api-version=2018-06-01-preview"
}
```

Filtering and ordering:

```
GET /contentTypes/page/contentItems/about?$filter=contains(title,'about')&$orderby=title
```

To learn more read [OData support](#odata-support)

### Create or update

Manage a specific content item:

```
GET,PUT,PATCH,DELETE /contentTypes/{contentTypeId}/contentItems/{contentItemId}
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
           "permalink": "/en_us/about",
           "documentId": ".../contentTypes/document/contentItems/{documentId}"
       },
       "ru_ru": {
           "title": "О нас",
           "description": "Наша история.",
           "keywords": "компания, о нас",
           "permalink": "/ru_ru/about",
           "documentId": ".../contentTypes/document/contentItems/{documentId}"
       }
   }
}
```

## OData support

Content management API supports a number of OData operations like filtering, ordering, selecting, expanding.

### Filtering

Allows to filter queried collection by one or more entity properties.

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

Allows ordering requested collection by a specific property of an entity.

Example:

```
GET /contentTypes/page/contentItems?$orderby=en_us/title desc
```

### Selecting (coming soon)

Allows to pick which properties of an entity to return in response.

Example:

```
GET /contentTypes/page/contentItems?$select=en_us/title,en_us/keywords
```

### Expanding (coming soon)

Allows to include an object referenced by a property.

Example:

```
GET /contentTypes/page/contentItems/about?$expand=document
```
