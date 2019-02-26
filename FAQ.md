## Why the interactive developer console doesn't work?

It is likely related to CORS. The interactive console makes a client-side API request from the browser. You can resolve the CORS problem by adding [a CORS policy](https://docs.microsoft.com/azure/api-management/api-management-cross-domain-policies#CORS) on your API(s). You can either specify all the parameters manually (e.g., origin as https://contoso.com) or use a wildcard `*` value.

## How can I clear the theme I provisioned to my API Management instance?

You can execute the cleaning script in a similar way you ran the `scripts\generate.bat` script:

```sh
cd scripts
.\cleanup.bat
cd ..
```

Don't forget to provide required parameters in the `cleanup.bat` file.