# Identity flows

See [ADR 0005](../decisions/0005-identity-and-tokens.md) for the token design.

## Registration

```mermaid
sequenceDiagram
    actor Jelena
    participant API
    participant Handler
    participant Identity as ASP.NET Core Identity
    participant Email as Email service
    Jelena->>API: POST /auth/register
    API->>Handler: Register(email, password, name)
    Handler->>Identity: create user
    Note right of Identity: checks password rules<br/>and stores a password hash
    alt user can't be created
        Identity-->>Handler: errors
        Handler-->>Jelena: registration refused
    else user created
        Identity-->>Handler: user and confirmation token
        Handler->>Email: send confirmation link
        Handler-->>Jelena: 201 Created
        Email--)Jelena: confirmation email
    end
    Note over Jelena: opens the link in the email
    Jelena->>API: confirm email with the token
    API->>Handler: ConfirmEmail(userId, token)
    Handler->>Identity: confirm email
    Identity-->>Handler: confirmed
    Handler-->>Jelena: email confirmed
```

## Sign-in

```mermaid
sequenceDiagram
    actor Jelena
    participant App as Mobile app
    participant API
    participant Handler as SignIn handler
    participant Identity as ASP.NET Core Identity
    participant DB as Database
    Jelena->>App: enter email and password
    App->>API: POST /auth/sign-in
    API->>Handler: SignIn(email, password)
    Handler->>Identity: check password
    Identity-->>Handler: result
    alt wrong email or password
        Handler-->>App: 401 Unauthorized
    else password correct
        Handler->>Handler: create access and refresh tokens
        Handler->>DB: store refresh token hash
        Handler-->>App: both tokens
        Note right of App: access token in memory,<br/>refresh token in secure storage
    end
```

The response doesn't reveal whether the email or the password was wrong.

## Token refresh

```mermaid
sequenceDiagram
    participant App as Mobile app
    participant API
    participant Handler as RefreshToken handler
    participant DB as Database
    App->>API: POST /auth/refresh
    API->>Handler: RefreshToken(token)
    Handler->>DB: get token by hash
    DB-->>Handler: token or nothing
    alt token is valid
        Handler->>DB: mark as used, store new token hash
        Handler-->>App: new access and refresh tokens
    else token was already used
        Handler->>DB: revoke all tokens from this sign-in
        Handler-->>App: 401, sign in again
    else token is unknown, expired or revoked
        Handler-->>App: 401, sign in again
    end
```

A used token that appears again may have been stolen, so the whole sign-in is revoked.
