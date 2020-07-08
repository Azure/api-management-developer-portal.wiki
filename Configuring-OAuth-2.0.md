# Configuring OAuth 2.0

## Azure Active Directory example

**Authorization endpoint**

https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/authorize

**Token endpoint**

https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token

**Scope**

https://graph.microsoft.com/.default



## Callback URLs

**Authorization code grant flow**:

/signin-oauth/code/callback/{authServerName}

**Implicit grant flow**:

/signin-oauth/implicit/callback
