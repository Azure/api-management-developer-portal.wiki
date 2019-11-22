In the previous tutorial ([[Self-hosting the portal]]), we recommended disabling CAPTCHA through the setting `"useHipCaptcha": false`. Communication with CAPTCHA happens through an endpoint, which allows CORS only on the managed developer portal hostname. If your portal is self-hosted, the communication will not be allowed.

To enable the CAPTCHA in your self-hosted portal you need to:

1. Assign a custom domain (for example, `api.contoso.com`) to the **Developer portal** endpoint of your API Management service. This domain applies to the managed version of your portal as well as the CAPTCHA endpoint. [The official Azure documentation article](https://docs.microsoft.com/azure/api-management/configure-custom-domain) describes how to set the custom domain.
1. Expose your self-hosted developer portal through the same domain (for example, `portal.contoso.com`).
1. Update the configuration of your self-hosted portal:

    | File | Setting and sample value |
    | -- | -- |
    | `./src/config.design.json`| `"backendUrl": https://api.contoso.com` |
    | `./src/config.design.json`| `"useHipCaptcha": true` |
    | `./src/config.publish.json` | `"useHipCaptcha": true` |
    | `./src/config.runtime.json` | `"backendUrl": "https://api.contoso.com"` |

1. Run the portal's publishing step.
1. Host the newly published portal.
