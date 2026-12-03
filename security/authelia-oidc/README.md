# Authelia as an OIDC provider for Immich (two-factor login)

Notes from a real deployment in my DevLab. Immich has no built-in 2FA, so sign-in is delegated to Authelia, which requires a one-time code (TOTP) on every login.

## How it works

    Browser --> reverse proxy (TLS) --> Authelia (OIDC provider + TOTP)
                                              ^
    Immich --(OIDC, back channel)-------------+

1. The user clicks "Login with OAuth" in Immich.
2. Immich redirects the browser to Authelia.
3. The user enters the password and the TOTP code at Authelia only.
4. Authelia sends the browser back to Immich with an authorization code.
5. Immich exchanges the code for tokens and signs the user in.

Immich never sees the password or the TOTP code.

## What is in this repository

- `authelia/configuration.example.yml` - Authelia configuration with placeholders.
- `authelia/users_database.example.yml` - file-based user store with placeholders.
- `docs/troubleshooting.md` - problems met during setup and their fixes.

Real configuration, secrets, keys and hashes are never committed.

## Setup outline

1. Create a dedicated Docker network for Authelia and attach the reverse proxy to it.
2. Generate the secrets on the server with the Authelia CLI (`authelia crypto rand`, `authelia crypto pair rsa generate`, `authelia crypto hash generate`) and keep them in files with mode 600.
3. Copy the example files, replace the placeholders, validate with `authelia validate-config`.
4. Start the container with a memory limit, no published ports and a restart policy.
5. Add a TLS proxy host that forwards to the container by name.
6. Sign in once and register a TOTP device.
7. Configure OAuth in Immich: issuer URL, client ID and the plain client secret.
8. Test sign-in from a private browser window and from the mobile app.

## Security notes

- Authelia stores only the digest of the client secret; the plain secret is given to Immich only.
- Keep the signing key, the storage encryption key and the database in an encrypted backup.
- Immich's password login switch is instance-wide. There is no per-user option, so an admin who should use only OAuth gets a long random password kept in a password manager.
- Sensitive Authelia actions require a second factor (`require_second_factor`), and failed logins are rate-limited (`regulation`).
- This repository is scanned for secrets before every commit.
