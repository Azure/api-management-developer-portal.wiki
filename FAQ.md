The following article addresses frequently asked questions about the self-hosted version of the portal. For general FAQ, please refer to [the official Azure documentation](https://aka.ms/apimdocs/portal).

## Local development of my portal is no longer working...

If your local version of the developer portal cannot save or retrieve information from the Storage Account or API Management instance, the SAS tokens may have expired. You can fix that by generating new tokens. For instructions, refer to **Step 2: Configure** from the [self-hosted portal tutorial](Self-hosting-the-portal).

## How can I clear the theme I provisioned to my API Management instance?

You can execute the cleaning script in a similar way you ran the `scripts\generate.bat` script:

```sh
cd scripts
.\cleanup.bat
cd ..
```

Don't forget to provide the required parameters in the `cleanup.bat` file.