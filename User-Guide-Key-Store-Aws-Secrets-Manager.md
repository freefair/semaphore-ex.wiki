<a id="aws-secrets-manager-secret-storage"></a>

AWS Secrets Manager is not implemented in Semaphore EX. The product does not expose
an AWS credential form, runtime resolver, or secret-sync provider for it.

Use [HashiCorp Vault](User-Guide-Key-Store-Hashicorp-Vault) or
[OpenBao](User-Guide-Key-Store-Openbao) when a project needs an external secret
store. Their configuration and runtime resolution remain subject to the project's
authorization and server-side provider configuration.
