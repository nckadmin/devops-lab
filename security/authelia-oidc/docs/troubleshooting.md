# Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Authelia container keeps restarting; log says `password hash ... invalid format` | `users_database.yml` still contains the placeholder instead of a real argon2id digest | Generate a digest with `authelia crypto hash generate argon2` and put it in the user entry |
| `validate-config`: `default_policy 'deny' is invalid` | `deny` is only allowed when access control rules exist | Use `two_factor` (or add rules) |
| `validate-config`: `jwks: option 'key' must be provided` | The signing key is not loaded | Load the private key with the `{{ secret "<path>" }}` template and start with `X_AUTHELIA_CONFIG_FILTERS=template` |
| Immich: `Failed to finish oauth`; Authelia log: `invalid_client` ... `client_secret_post` vs `client_secret_basic` | Immich sends the secret in the request body, the client was registered for basic auth only | Set `token_endpoint_auth_method: 'client_secret_post'` for the client |
| `client_secret is plaintext` warning | A plain secret was put in the config instead of its digest | Store the pbkdf2 digest in Authelia; give the plain secret only to Immich |
| TOTP registration asks for an emailed code, but no mail server exists | Authelia must verify identity before registering a device | Use the filesystem notifier and read the code from the notification file on the server |
| Sensitive actions (add/remove devices, change password) need only a password | Default elevated-session settings | Set `identity_validation.elevated_session.require_second_factor: true` |
