As your business requirements change, you can end up in a situation, when the managed version of the portal no longer satisfies your needs. For example, a new requirement may require you to build a custom widget, which integrates with a third party data provider. The self-hosted version of the portal offers you full flexibility and extensibility, as opposed to the managed version. 

You can transition from the managed version to a self-hosted version within the same API Management service instance, while preserving all the modifications that have been carried out through the managed version (for example, changes to pages and configuration, uploaded media files).

The process is almost identical to [setting up a generic self-hosted portal](Self-hosting-the-portal) with an exception in the configuration step: 

1. The Storage Account connection string in the `Config.design.json` file needs to be the same as the Storage Account connection string of the managed version of the portal. Refer to [this article](Retrieve-managed-portal-storage-account) for instructions on how to retrieve this connection string.

We recommend using a separate Storage Account in the `Config.publish.json` file. Thsi approach gives you more control and simplifies management of the hosting service of your portal. 