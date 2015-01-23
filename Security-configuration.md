By default, hook has minimal security checks to allow very fast development. As you need to secure your application, some configurations will be necessary.

Anatomy of a `security.yaml` file:

- [allowed_origins](#allowed_origins): list of domains that are allowed to use JavaScript client as referrer.
- [roles](#roles): list of available auth roles for the application.
- [collections](#collections): which auth role can do `read`, `create`, `update` and `delete` operations

### allowed_origins

```yaml
# hook-ext/security.yaml
allowed_origins:
  - 'mydomain.com'
  - 'another.domain.com'
```

### roles

There is two built-in roles are `all` and `owner`.

```yaml
# hook-ext/security.yaml
roles:
  - admin
```

### collections

The allowed arguments for each operations are `all`, `owner` and any roles you've defined in the previous section.

```yaml
# hook-ext/security.yaml
collections:
  events:
    read: all     # everyone can read
    create: owner # only the owner can create
    update: owner # only the owner can update
    delete: none  # nobody can delete it.
```

When a collection operation has the `all` argument, there is no restriction to perform it. 

When a collection operation has the `owner` argument, it needs to have an `auth_id` attribute equals to the current authenticated user.

By default, every collection have the following configuration:

```yaml
collections:
  default:
    create: 'all'
    read: 'all'
    update: 'owner'
    delete: 'owner'
```