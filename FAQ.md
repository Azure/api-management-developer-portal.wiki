
## Local development of my portal is no longer working...

If your local version of the developer portal cannot save or retrieve information from the Storage Account or API Management instance, the SAS tokens may have expired. You can fix that by generating new tokens. For instructions, refer to **Step 2: Configure** from the [local development tutorial](Local-development.md).

## How can I select a layout when creating a new page?

A layout gets applied to a page by matching its URL template to the page's URL. For example, layout with a URL template of `/wiki/*` will be applied to every page with the `/wiki/` segment: `/wiki/getting-started`, `/wiki/styles`, etc.

## Why doesn't the interactive developer console work?

It is likely related to CORS. The interactive console makes a client-side API request from the browser. You can resolve the CORS problem by adding [a CORS policy](https://docs.microsoft.com/azure/api-management/api-management-cross-domain-policies#CORS) on your API(s). You can either specify all the parameters manually (e.g., origin as https://contoso.com) or use a wildcard `*` value.

## How can I clear the theme I provisioned to my API Management instance?

You can execute the cleaning script in a similar way you ran the `scripts\generate.bat` script:

```sh
cd scripts
.\cleanup.bat
cd ..
```

Don't forget to provide required parameters in the `cleanup.bat` file.