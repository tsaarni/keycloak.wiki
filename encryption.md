# Encryption of secrets at rest

> **_NOTE:_** This is just a personal study on Keycloak code base, not an implementation plan of any kind.

Keycloak currently stores secrets as cleartext by default.
It supports Vault SPI for externalizing secret storage but its use is limited for couple of reasons:
* It implements read-only storage and writes must be handled out-of-band directly to the external secret store. 
Whatever that mechanism is, depending on the Vault SPI implementation.
* It changes the secrets configuration flow for the users, since they must be aware of Vault SPI: 
They must provision secrets directly to secret store and set the corresponding Keycloak secret to a reference identity, which the Vault SPI implementation uses to fetch the secret from external secret store.
* Vault SPI is not used to protect all secrets that Keycloak handles, nor is it possible to extend to that.

Alternative idea that has been presented, is to keep using the database backend as the storage for sensitive material, but encrypt/decrypt the data while at rest.
This approach has not been implemented so far.

* https://github.com/keycloak/keycloak-community/blob/master/design/secure-credentials-store.md

There is a long-running effort to re-design of the storage layer of Keycloak.
The re-design does not seem to address the encryption of secrets but it might to bring big impact on storage in general, even to the extent that all current persistence code is removed.

* https://github.com/keycloak/keycloak-community/blob/master/design/keycloak.x/storage.md
* https://github.com/keycloak/keycloak-community/blob/master/design/keycloak.x/storage-architecture.md
* https://github.com/keycloak/keycloak-community/blob/master/design/keycloak.x/storage-persistence.md

## Types of secrets

- Secrets as part of configuration data for LDAP, OIDC, SAML federation, social logins
- OIDC client secrets
- Realm keys
- Shared secrets for two-factor authentication 
- SMTP server credentials needed for email notifications

## Data storage

All persisted data is modeled as JPA `Entities` which describe the object-relational mapping between runtime objects and SQL database. 

* https://github.com/keycloak/keycloak/tree/master/model/jpa/src/main/java/org/keycloak/models/jpa/entities.

Following chapters explore code paths where encryption and decryption could potentially happen for various data that contain secrets.

### Model: Components

Many functions in Keycloak are represented as components. 
To see what, see implementations of interface `ComponentFactory`.
One such function is LDAP provider for federation with an LDAP server. 
LDAP provider is represented by component with provider id `ldap` and provider type `org.keycloak.storage.UserStorageProvider`. 

> **_TODO:_** Full list of components and sensitive data in their configuration?

The implementation of the REST endpoints to create or update components are implemented in [`ComponentResource`](https://github.com/keycloak/keycloak/blob/master/services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java)
When POSTing a new component or PUTting an update, it is added or updated on persistent storage via JPA `RealmAdapter`.
It contains method `RealmAdapter.setConfig()`, called either via `importComponentModel()` when creating new instances, or `updateComponent()` when updating an existing one. 
The component configuration, returned by `ComponentModel.getConfig()` call to the `RealmAdapter` is key/value pairs as `MultivaluedHashMap<String, String>`.
Entity `ComponentConfigEntity` will persists the key/value pairs in database.. 

Generally, the path from POST call to SQL is not aware of the context of the data- it does not know what is secret and what isn't.
Everything is transferred transparently as strings and therefore there is no mechanism as such to identify data that should be encrypted.
There are few places where the specific component is involved in the data path and brings in some context to the data:

1. Logging: when admin event is produced, [secrets are stripped](https://github.com/keycloak/keycloak/blob/af3b573d196af882dfb25cdccb98361746e85481/services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java#L135) to remove sensitive material from the event.
2. Validating: before writing to SQL database, the [configuration is validated](https://github.com/keycloak/keycloak/blob/00feef4dbe9c465cc9c4ddd0fd999959038f3219/model/jpa/src/main/java/org/keycloak/models/jpa/RealmAdapter.java#L2020).

Both of these operations involve data from the actual component implementation.

Here is example of the two above case for LDAP provider

1. LDAP returns a list of `ProviderConfigurationProperty` which includes `BIND_CREDENTIALS` [marked as secret]( https://github.com/keycloak/keycloak/blob/00feef4dbe9c465cc9c4ddd0fd999959038f3219/federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProviderFactory.java#L144-L147).
Curiously this seemed to be the only `ProviderConfigurationProperty` marked as secret in the whole code base.
2. LDAP [throws exceptions](https://github.com/keycloak/keycloak/blob/00feef4dbe9c465cc9c4ddd0fd999959038f3219/federation/ldap/src/main/java/org/keycloak/storage/ldap/LDAPStorageProviderFactory.java#L255-L299) if mandatory LDAP parameters are missing

When the object is persisted within JPA `RealmAdapter.importComponentModel()` it could ask the component factory, which knows about the specific model, to transform the sensitive fields of the model object into encrypted format before storage.

> **_TODO:_** What about code path for importing objects from the database?

### Model: Clients




### Model: foobar

## Tips and tricks

Create component

```console
TOKEN=$(http --form POST http://localhost:8081/auth/realms/master/protocol/openid-connect/token username=admin password=admin grant_type=password client_id=admin-cli | jq -r .access_token)
http https://gist.githubusercontent.com/tsaarni/c01b83aa43380a068b08359eb96d4943/raw/create-ldap-provider.json | http -v --timeout 99999 POST http://localhost:8081/auth/admin/realms/master/components Authorization:"bearer $TOKEN" 
```
