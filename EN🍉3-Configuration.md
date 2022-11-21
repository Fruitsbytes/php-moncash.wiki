# Configuration
[prerequisite]: https://github.com/Fruitsbytes/php-moncash/wiki/EN1-Prerequisite "Prerequisite page"  
[.env.example]: https://github.com/Fruitsbytes/php-moncash/blob/main/.env.example "Environment file example"

## Global environmental values

This library expects the configuration (secret, mode, client_id....) to be set in the environment value of the host.
Assign the proper value from the MonCash Business dashboard as indicated in the [prerequisite section][prerequisite].

Check the [.env.example][.env.example] file for a non-exhaustive list of variables.

On the test server, set the mode (`MONCASH_MODE`) to `sandbox`. It will only work with the sandbox credentials.

If you have permission, you can set the host environment depending on the server distribution and service running (
Windows, Ubuntu, Apache, Nginx,...).


### Environment file `.env`

This package is bundled with `vlucas/phpdotenv` and can read the .env file in the root of the application host. Add
these variables to the <a href="https://docs.docker.com/compose/env-file/" target="_blank"><b>.env</b>
file</a> in the root of your project.

```shell
# /root/.env

# Replace <your-client-id> accordingly
MONCASH_CLIENT_ID="<your-client-id>"
# Replace <your-client-secret> accordingly
MONCASH_CLIENT_SECRET="<your-client-secret>"
# Replace <yourbuisiness-key> accordingly
MONCASH_BUSINESS_KEY="<yourbuisiness-key>"
#[ExpectedValues(['sandbox', 'production'])] Default: 'sandbox'
MONCASH_MODE="sandbox"
# Enum: en, fr, ht. Default 'en' 
MONCASH_LANG="en"

```


##  Override the global environment

At any time you can override the default configuration that is set in `.env` file.

```php
use Fruitsbytes\PHP\MonCash\Configuration\Configuration;


/**
* @var string $client_id
 */
$client_id ='<your-client-id>';
/**
* @var string $client_secret
 */
$client_secret='<your-client-secret>';

// Switch credentials with the configuration DTO
$configuration = new Configuration(["lang"=>"ht", "clientId" => $client_id, "clientSecret" => $client_secret]);
$monCash = new Client($configuration);

// With configuration array
$monCash = new Client(["lang"=>"fr"]);

```

## Use third-party Secret manager (`Advanced`)

<table>
    <tr>
        <td>🧙</td>
        <td>
        <small> <u>This configuration is optional and requires a level of mastery of some external library/SDK, but can greatly
improve the Application security if implemented
correctly.</u></small>
        </td>
    </tr>
</table>


It is not recommended to keep application API keys, passwords, certificates, and other sensitive data in the repository.
For this reason, Many cloud providers offer secret managers to help mitigate secret exposition.

The general idea is to set the `host` environment variables via secure and authorized access to a `vault`. Based
on
the various implementations from the providers, we can use a uniform approach. Some strategy classes are available:

| Name                                                                           | Provider                                                                                                                        | Implementation Status |
|--------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|:---------------------:|
| [Default](./src/PHP/Moncash/Strategy/SecretManager/DefaultSecretManager.php)   | uses `.env` file                                                                                                                |           ✅           |
| [GCP](./src/PHP/Moncash/Strategy/SecretManager/GCPSecretManager.php)           | <a href="https://cloud.google.com/functions/docs/configuring/secrets" target="_blank" >Google Cloud Platform Secret Manager</a> |           ❌           |
| [AWS](./src/PHP/Moncash/Strategy/SecretManager/AWSSecretManager.php)           | <a href="https://aws.amazon.com/secrets-manager/" target="_blank">AWS Secret Manager</a>                                        |           ❌           |
| [Azure](./src/PHP/Moncash/Strategy/SecretManager/AzureSecretManager.php)       | <a href="https://azure.microsoft.com/en-us/products/key-vault/" target="_blank">Azure Key Vault</a>                             |           ❌           |
| [KeyCloak](./src/PHP/Moncash/Strategy/SecretManager/KeyCloakSecretManager.php) | <a href="https://www.keycloak.org/server/vault" target="_blank">Keycloak - Kubernetes/OpenShift secrets</a>                     |           ❌           |
| Vault                                                                          | <a href="https://www.vaultproject.io/" target="_blank">HashiCorp Vault</a>                                                      |           ❌           |

To add new strategies implement
the [SecretManager interface](./src/PHP/Moncash/Strategy/SecretManager/SecretManagerInterface.php) as explained in the
section [Manage secret](#manage-secret).

In the `environment variables you can specify a Strategy to retrieve the secret :

```shell
# /root/.env

# Name of implementation `Fruitsbytes\PHP\MonCash\Strategy\TokenMachine\TokenMachineInterface`. Default: `FileTokenMachine`
MONCASH_TOKEN_MACHINE="Fruitsbytes\\PHP\\MonCash\\Strategy\\TokenMachine\\MySQLTokenMachine"
# Name of `Fruitsbytes\PHP\MonCash\Strategy\SecretManager\SecretManagerInterface` implementation. Default Default: `DefaultSecretManager`
MONCASH_SECRET_MANAGER="Fruitsbytes\\PHP\\MonCash\\Strategy\\SecretManager\\GCPSecretManager"

```


<table  width="100%">
<thead>
    <tr>
      <th width="800px" align="left"><kbd>Previous</kbd></th>
      <th width="800px" align="right"><kbd>Next</kbd></th>
    </tr>
  </thead>
<tbody   width="100%">
<tr>
<td align="left">
<a href="../wiki/EN🍉2-Installation">◄ Installation</a>
</td>
<td align="right">
<a href="../wiki/EN🍉4-Create-a-payment">Create a payment ►</a>
</td>
</tr>
<tbody>
</table>

