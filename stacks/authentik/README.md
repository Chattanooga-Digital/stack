# Authentik

IAM candidate. Evaluation criteria: [docs/needs/iam.md](../../docs/needs/iam.md).

## Forced password change

authentik has no per-user must-change flag. `blueprints/force-password-reset.yaml`
implements the vendor's substitute. Set the user attribute `reset_password` and the
person is prompted at next login; the flag clears once they have changed it.

```
PATCH /api/v3/core/users/<pk>/   {"attributes": {"reset_password": true}}
```

## Set-password links

The blueprint adds a recovery flow with two entry points:

| Route | Started by | Needs mail |
|---|---|---|
| `POST /api/v3/core/users/<pk>/recovery/` | an admin, returns the link | no |
| the login page's recovery link | the person | yes |

## Two-factor sign-in

`blueprints/mfa-gate.yaml` sets the stock authentication flow's validation stage to
`configure`, so a user with no authenticator is sent to TOTP setup after the password
instead of straight in. It applies the stock blueprints it depends on first, so it
holds from the first boot.

After a deploy, check that `akadmin` is asked to set up an authenticator.

## First admins

`ADMIN_EMAIL` and `ADMIN_PASSWORD` create `akadmin` on first boot only. Add people to
the `authentik Admins` group. Creating an account sends no mail; each person sets a
password from the login page's recovery link and then enrols an authenticator.

## Locked out, without mail

- One admin lost the phone: another admin deletes the old device and issues a
  recovery link.
- Every admin is locked out: in the `authentik-server` container run
  `ak create_recovery_key 10 akadmin` and open the one-time link it prints.

## Backup and restore

Users, flows, stages, groups, sessions and application settings are in the
`authentik` database. Uploaded files are in the `/data` volume. A restore also needs
the same `SECRET_KEY`.

```
pg_dump -U authentik authentik > authentik.sql        # in the authentik-db container
```

To restore, scale `authentik-server` and `worker` to 0, then in the `authentik-db` container:

```
dropdb -U authentik --force authentik
createdb -U authentik -O authentik authentik
psql -U authentik -d authentik -v ON_ERROR_STOP=1 < authentik.sql
```

and scale both back up.

## Service names

On `traefik_net` a service answers to its short name, and other stacks there already have a
`server`. The server is `authentik-server` (forward auth reaches it at
`http://authentik-server:9000`) and the database `authentik-db`.

## Removing

Removing the stack keeps the `authentik-db` and `authentik-data` volumes. Delete them
only to start over.
