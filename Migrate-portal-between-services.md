The new portal supports programmatic access to content - pages, layouts, configuration, media etc. You can export the content items and import them using [content management REST API](Content-management-REST-API).

To simplify automation of this process, we've prepared [the *migrate.bat* script](https://github.com/Azure/api-management-developer-portal/blob/master/scripts/migrate.bat). The script exports the content of the portal from one API Management service and imports it into another API Management service - for example, exports from a test environment and imports into the production environment.

## Configuration in migrate.bat

You need to provide the required parameters to run the script: management API endpoints, SAS tokens, and Storage Account connection strings for both source and target API Management services.

If a portal is self-hosted, provide the connection string of the Storage Account specified in the `config.design.json` file. If a portal is managed, refer to [this article](Retrieve-managed-portal-storage-account) for instructions on retrieving the connection string.

## Post-execution

After the script is successfully executed, the target API Management service should contain the same portal content as the source service. Although you'll be able to see it as an administrator, the script doesn't publish the portal of the target service to external visitors.

If the portal of the target service is self-hosted, you need to follow the publishing and hosting instructions from [the general self-hosted portal tutorial](Self-hosting-the-portal). If it is managed, you need to publish the portal through its administrative user interface.
