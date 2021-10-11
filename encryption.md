# Encryption of sensitive data

> **_NOTE:_** This is just a personal study on Keycloak code base, not an implementation plan of any kind.


## Types of secrets

- Secrets as part of configuration data for LDAP, OIDC, SAML federation, social logins
- OIDC client secrets
- Realm keys
- Shared secrets for two-factor authentication 
- SMTP server credentials needed for email notifications

## Data encryption 

Following chapters explore code paths where encryption and decryption could happen for various data that contain secrets.

### Model: Components

Many functions in Keycloak are represented as components. 
To see what, see implementations of interface `ComponentFactory`.
One such function is LDAP provider for federation with an LDAP server. 
LDAP provider is represented by component with provider id `ldap` and provider type `org.keycloak.storage.UserStorageProvider`. 

> **_TODO:_** Full list of components and sensitive data in their configuration?

The implementation of the REST endpoint to create or update components are implemented in [`ComponentResource`](https://github.com/keycloak/keycloak/blob/master/services/src/main/java/org/keycloak/services/resources/admin/ComponentResource.java)
When POSTing a new component or PUTting an update, it is added or updated on persistent storage via `RealmAdapter`.
There are two `RealmAdapters`, first one is for Infinispan [`addComponentModel`](
https://github.com/keycloak/keycloak/blob/00feef4dbe9c465cc9c4ddd0fd999959038f3219/model/infinispan/src/main/java/org/keycloak/models/cache/infinispan/RealmAdapter.java#L1551-L1556)
to cache the data in-memory.
Second is for JPA [`addComponentModel`]( https://github.com/keycloak/keycloak/blob/00feef4dbe9c465cc9c4ddd0fd999959038f3219/model/jpa/src/main/java/org/keycloak/models/jpa/RealmAdapter.java#L1998-L2004)
to store the component to database.
The actual storage to database happens in JPA `RealmAdapters` [`importComponentModel`](https://github.com/keycloak/keycloak/blob/00feef4dbe9c465cc9c4ddd0fd999959038f3219/model/jpa/src/main/java/org/keycloak/models/jpa/RealmAdapter.java#L2012-L2050).

Generally, the path from POST call to SQL is not aware of the actual data.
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




### Model: bar

## Tips and tricks

Create component

```console
TOKEN=$(http --form POST http://localhost:8081/auth/realms/master/protocol/openid-connect/token username=admin password=admin grant_type=password client_id=admin-cli | jq -r .access_token)
http https://gist.githubusercontent.com/tsaarni/c01b83aa43380a068b08359eb96d4943/raw/create-ldap-provider.json | http -v --timeout 99999 POST http://localhost:8081/auth/admin/realms/master/components Authorization:"bearer $TOKEN" 
```
