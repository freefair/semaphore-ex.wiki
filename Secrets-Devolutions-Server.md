<a id="devolutions-server-secret-storage"></a>

Devolutions Server is not implemented in Semaphore EX. The product does not expose
a connection form, runtime resolver, or secret-sync provider for it.

Use [HashiCorp Vault](Secrets-Hashicorp-Vault) or
[OpenBao](Secrets-OpenBao) when a project needs an external secret
store. Their configuration and runtime resolution remain subject to the project's
authorization and server-side provider configuration.
