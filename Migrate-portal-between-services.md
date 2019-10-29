The developer portal supports programmatic access to content. It allows you to extract the data from or upload it to your API Management service through [the content management REST API](Content-management-REST-API).

To simplify automation of this process, we've prepared [the `scripts/migrate.bat` script](https://github.com/Azure/api-management-developer-portal/blob/master/scripts/migrate.bat). It exports the content of the portal from one API Management service and imports it into another API Management service - for example, exports from a test environment and imports into the production environment.

The subsections below describe how to setup the script, what actions it performs, and what to do after it's executed.

## Pre-execution - configure

You need to provide the required parameters to run the script: management API endpoints, SAS tokens, and Storage Account connection strings for both source and target API Management services.

If a portal is self-hosted, provide the connection string of the Storage Account specified in the `config.design.json` file. If a portal is managed, refer to [this article](Retrieve-managed-portal-storage-account) for instructions on retrieving the connection string.

**WARNING**: you may want to consider performing a backup of the target portal before running the script.

## Execution - run

The script performs the following steps:

1. Capture the content of the source portal (excl. media)
1. Remove all the content of the target portal (incl. media) 
1. Upload the content of the source portal to the target portal (excl. media)
1. Download the media files from the source portal
1. Upload the media files to the target portal

## Post-execution - publish

After the script is successfully executed, the target API Management service should contain the same portal content as the source service. Although you'll be able to see it as an administrator, the script doesn't publish the portal of the target service to external visitors.

If the portal of the target service is managed, you need to publish the portal through its administrative user interface. You can find the instructions in the [Azure documentation - Access and customize the managed developer portal in Azure API Management](https://aka.ms/apimdocs/customizeportal) tutorial.

If the portal of the target service is self-hosted, you need to follow the publishing and hosting instructions from [the general self-hosted portal tutorial](Self-hosting-the-portal). If it is managed, you need to publish the portal through its administrative user interface.
