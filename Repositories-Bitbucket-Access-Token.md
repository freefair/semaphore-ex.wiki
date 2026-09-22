<a id="bitbucket-access-token"></a>

Use a **Bitbucket Cloud repository access token** to clone one repository over HTTPS.
This guide concerns repository tokens; Atlassian user API tokens and Bitbucket Data Center credentials have different setup requirements.

## Create the repository token

A repository administrator creates the token in Bitbucket Cloud:

1. Open the repository, choose **… → Settings** beside its name, then **Security → Access tokens**.
2. Choose **Create access token**, enter a purpose-specific name, and select an expiry permitted by the workspace policy.
3. Grant **Repositories: Read** for Semaphore's repository checkout, then create the token and copy the value shown once.

Atlassian documents the current [creation steps](https://support.atlassian.com/bitbucket-cloud/docs/create-a-repository-access-token/) and [repository-token permission scopes](https://support.atlassian.com/bitbucket-cloud/docs/repository-access-token-permissions/).
The read scope grants access to source code; grant additional permissions only when a separate task needs them.

## Configure Semaphore

1. Open the project's **Key Store** and choose **New Key**.
2. Select **Login with password**.
3. Set **Login** to `x-token-auth` and **Password** to the repository access token, then save.
4. Open **Repositories → New Repository**.
5. Enter `https://bitbucket.org/<workspace>/<repository>.git`, the repository's actual branch, and the key created above.
6. Save the repository and run a template that uses it to verify checkout.

`x-token-auth` is the username in Atlassian's documented [Git authentication contract for repository tokens](https://support.atlassian.com/bitbucket-cloud/docs/using-access-tokens/).
Keep the token in the Key Store password field; the repository URL contains no token.
When replacing an expired or revoked token, update the existing key's password before the next checkout.
