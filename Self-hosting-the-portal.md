In this section, we describe how to setup your local development environment, carry out changes in the developer portal, and publish them. We discuss alternatives for the recommended workflow in the next section.

**You can also watch a [video version of this tutorial](https://aka.ms/apimportalvideotutorial).**

The above video doesn't show the latest capabilities of the visual editor of the new portal. [This video tutorial](https://aka.ms/apimdevportal/tutorial) for the portal's managed version contains more up-to-date references to the visual editor.

## Requirements

To set up a local development environment, you need to have:

- API Management instance. If you don't have one, [follow this tutorial](https://docs.microsoft.com/azure/api-management/get-started-create-service-instance).
- Storage Account. Storage Account needs to have [the static websites feature](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website) enabled. You can [create a new Storage Account in Azure](https://docs.microsoft.com/azure/storage/common/storage-quickstart-create-account?tabs=azure-portal).
- Git on your machine. You can install it by following [this tutorial](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
- Node.js (LTS version, `v10.15.0` or later) and npm on your machine. You can install them by following [this tutorial](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).
- [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows?view=azure-cli-latest).

## Step 1: Setup local environment

From your console window, clone apim-dev-portal repository from GitHub and install npm packages:

```sh
git clone https://github.com/Azure/api-management-developer-portal.git
cd api-management-developer-portal
npm install
```

Note: If you wish to have the best experience with the developer portal, you should **always use the latest [GitHub release](https://github.com/Azure/api-management-developer-portal/releases) and keep updating your fork**. The `master` branch of this repository is used for daily development purposes and may contain unstable version of the software.

## Step 2: Configure

The developer portal requires API Management's REST API to manage the content and a blob storage to host uploaded files (e.g., images).

### File `./src/config.design.json`

```json
{
   "managementApiUrl": "https://<service-name>.management.azure-api.net/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/xxxxx/providers/Microsoft.ApiManagement/service/<service-name>",
   "managementApiVersion": "2018-06-01-preview",
   "managementApiAccessToken": "SharedAccessSignature ...",
   "blobStorageContainer": "content",
   "blobStorageUrl": "https://<account>.blob.core.windows.net?st=...",
   "environment": "development"
}
```

1. Replace `<service-name>` in `"managementApiUrl": "https://<service-name>.management.azure-api.net/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/xxxxx/providers/Microsoft.ApiManagement/service/<service-name>"` with the name of your API Management instance. For example: `https://contoso-api.management.azure-api.net/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/xxxxx/providers/Microsoft.ApiManagement/service/contoso-api`. You don't need to replace the `xxx...x` strings.
1. [Enable the direct REST API access](https://docs.microsoft.com/en-us/rest/api/apimanagement/apimanagementrest/azure-api-management-rest-api-authentication#ManuallyCreateToken) to your API Management instance. Copy the generated token and place it in the `"managementApiAccessToken": "SharedAccessSignature ..."` parameter.
1. `"blobStorageContainer"` specifies the container your media files will be uploaded to during local development. You can keep the default value, or adjust it.
1. Navigate to your Storage Account in the Azure portal. Choose the *Shared access signature* section and generate a blob service SAS URL. Paste this URL in `"blobStorageUrl": "https://<account>.blob.core.windows.net?st=..."`.

### File `./src/config.publish.json`

```json
{
   "managementApiUrl": "https://<service-name>.management.azure-api.net/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/xxxxx/providers/Microsoft.ApiManagement/service/<service-name>",
   "managementApiVersion": "2018-06-01-preview",
   "managementApiAccessToken": "SharedAccessSignature ...",
   "blobStorageContainer": "content",
   "blobStorageConnectionString": "DefaultEndpointsProtocol=https;AccountName=...",
   "environment": "publishing"
}
```

1. Replace `<service-name>` in `"managementApiUrl": "https://<service-name>.management.azure-api.net/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/xxxxx/providers/Microsoft.ApiManagement/service/<service-name>"` with the name of your API Management instance. For example: `https://contoso-api.management.azure-api.net/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/xxxxx/providers/Microsoft.ApiManagement/service/contoso-api`. You don't need to replace the `xxx...x` strings.
1. Copy the `"managementApiAccessToken": "SharedAccessSignature ..."` parameter from the previous configuration file.
1. Provide the connection string to your Storage Account in the `"blobStorageConnectionString": "DefaultEndpointsProtocol=https;AccountName=..."` parameter. You can find it the *Access keys* section of your Storage Account in the Azure portal. This storage account will host your portal.
1. `"blobStorageContainer"` should have the same value as in the `./src/config.design.json` file.

### File `./src/config.runtime.json`

```json
{
   "managementApiUrl": "https://<service-name>.management.azure-api.net/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/xxxxx/providers/Microsoft.ApiManagement/service/<service-name>",
   "managementApiVersion": "2018-06-01-preview",
   "environment": "runtime",
   "devPortalUrl": "https://<service-name>.developer.azure-api.net"
}
```

1. Replace `<service-name>` in `"managementApiUrl": "https://<service-name>.management.azure-api.net/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/xxxxx/providers/Microsoft.ApiManagement/service/<service-name>"` with the name of your API Management instance. For example: `https://contoso-api.management.azure-api.net/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/xxxxx/providers/Microsoft.ApiManagement/service/contoso-api`. You don't need to replace the `xxx...x` strings.
1. Replace `<service-name>` in `"devPortalUrl": "https://<service-name>.developer.azure-api.net"` with the name of your API Management instance. This setting is used for configuring the captcha handler.

### Storage Account

Configure the *Static website* feature in your Storage Account by providing routes to the index and error pages:

1. Navigate to your Storage Account in the Azure portal and click on *Static website* from the menu on the left.
1. In the field *Index document name* type *index.html*.
1. In the field *Error document path* type *404/index.html*.
1. Click *Save*.

Enable CORS:

1. Navigate to your Storage Account in the Azure portal and click on *CORS* from the menu on the left.
1. Set:
    - *Allowed origins* to **\***
    - *Allowed headers* to **\***
    - *Exposed headers* to **\***
    - *Max age* to **0**
1. Select all the HTTP verbs in the *Allowed methods* column.
1. Click *Save*.

Create the media container:

1. Navigate to your Storage Account in the Azure portal and click on *Storage Explorer* from the menu on the left.
1. Right click on *Blob containers* and select *Create blob container*.
1. Type in the name you specified in the `config.publish.json` in the `blobStorageContainer` field (default: `content`).
1. Leave the access level as *Private*.
1. Click *OK*.

## Step 3: Provision the default template

API Management instances do not have any data specific to the new developer portal, so you need to provision it manually.

First, specify the following parameters in the `scripts\generate.bat` file:

```sh
set service_name="service name"
set access_token="SharedAccessSignature ..."
set connection_string="DefaultEndpointsProtocol=..."
```

| Parameter name in `generate.bat` | Parameter description                | Notes                                                                                                                                                                                                               |
|----------------------------------|--------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `service_name`                   | API Management service name          |                                                                                                                                                                                                                     |
| `access_token`                   | API Management REST API access token | It's the same access token you used for the `./src/config.design.json` and `./src/config.publish.json` files.                                                                                                       |
| `connection_string`              | Storage Account connection string    | Connection string to the Storage Account, which will host media files. You can get it from the *Access keys* section of your Storage Account, similarly to how you did it for the `./src/config.publish.json` file. |

Then, execute the data generation script, which will upload content through [cURL]( https://curl.haxx.se/download.html) to the Management REST API:

```sh
cd scripts
.\generate.bat
cd ..
```

If you're having troubles running the script, make sure the file is an executable and that you have permissions to run it.

## Step 4: Run the portal

Now you can build and run a local portal instance in the development mode (with all the optimizations turned off and source maps turned on).

Execute the command:

```sh
npm start
```

It will automatically open the default browser with your local developer portal instance. The default address is `http://localhost:8080`, but the port can change if `8080` is already occupied.

**The portal has been tested only in the Google Chrome browser. Full cross-browser compatibility [is planned for general availability release](https://github.com/Azure/api-management-developer-portal/issues/89).**

Any changes to the codebase of the project will trigger a rebuild, and refresh your browser window.

## Step 5: Edit through the visual editor

You can customize your portal, author content, organize the structure of the website, and style its appearance through the built-in visual editor. If you have troubles figuring out the visual editor, check out the [video version of this tutorial](https://aka.ms/apimportalvideotutorial?t=449), where we explain its functionality.

Every change will be automatically saved in your API Management instance in real-time. The next versions of the portal will feature *undo* functionality to allow you to revert accidental changes.

![API Management developer portal development - save content](media/readme-dev-save.png)

## Step 6: Publish locally

The portal data is described in form of strong-typed objects. The following command will translate them into static files and place the output in the `./dist/website` directory:

```sh
npm run publish
```

![API Management developer portal development - generate static files](media/readme-dev-generate.png)

## Step 7: Upload

Use Azure CLI to upload the locally generated static files to a blob, and make them accessible to your visitors:

```sh
az storage blob upload-batch --source dist/website --destination $web --connection-string <account connection string>
```

Replace `<account connection string>` with the connection string of your Storage Account. You can get it from the *Access keys* section of your Storage Account, similarly to how you did it for the `./src/config.publish.json` file.

![API Management developer portal development - publish portal](media/readme-dev-upload.png)

## Step 8: Visit your website

Your website is now live under the hostname specified in your Azure Storage properties (*Primary endpoint* in *Static websites*).

![API Management developer portal development - visit portal](media/readme-dev-visit.png)

## Next steps

Learn about [[Alternative processes for self-hosted portal]].
