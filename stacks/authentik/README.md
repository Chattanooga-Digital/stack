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
instead of straight in.

## Backup

Users, flows, stages, groups, sessions and application settings are all in the
`authentik` database; `authentik-redis` holds only cache.

```
pg_dump -U authentik authentik
```

run inside the `db` container.
