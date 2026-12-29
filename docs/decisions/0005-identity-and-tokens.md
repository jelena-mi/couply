# ADR 0005: Authentication and tokens

## Context

Users should stay signed in on their phone without entering their password every time. The app uses an access token to authenticate API requests and a refresh token to obtain new access tokens without requiring the user to sign in again. If either token is stolen, an attacker may use it to gain unauthorized access to the user's account.

## Decision

ASP.NET Core Identity manages users and passwords. The API issues its own tokens:

| | Access token | Refresh token |
|---|---|---|
| Format | JWT | Cryptographically secure random value |
| Lifetime | 15 minutes | Decided in Phase 2 |
| Stored on the device | In memory | In secure storage |
| Stored on the server | Not persisted | Hash and associated session metadata |

**Refresh token**: A long-lived token used to obtain new access tokens without requiring the user to sign in again. It is kept in secure storage to reduce the risk of theft.
- **Rotation.** A refresh token can be used only once. When used, it is invalidated and replaced with a new refresh token.
- **Reuse detection.** The server retains information about previously used refresh tokens. If one is presented again, the entire refresh token family is revoked, requiring the user to sign in again.
- **Sign-out.** Each sign-in creates an independent session. Signing out revokes the refresh token family associated with that session without affecting other sessions.
- **Access token expiration.** Revoking a refresh token family prevents further token refreshes. Previously issued access tokens remain valid until they expire.

The flows are shown in [Identity flows](../flows/identity.md).

## Alternatives considered

- **[Identity API endpoints](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity-api-authorization).** Quick to set up, but use proprietary bearer tokens and lack built-in per-session token revocation and refresh token reuse detection.
- **OpenIddict.** A standards-based OpenID Connect server. It reduces the need to implement token issuance and protocol logic ourselves, but introduces additional configuration and complexity.
- **Hosted identity provider.** Less security code to maintain, but adds an external dependency for a core function.

## Consequences

- Password handling relies on a well-tested framework.
- Token issuing is security-critical code and needs thorough tests, including concurrent refresh requests.

## Open questions (Phase 2)

- How long is a refresh token valid?
- How should the client handle concurrent refresh requests and lost refresh responses without weakening refresh token reuse detection?
- Are the sign-in account (email, password) and the user profile (name, time zone, language) one class or two?
