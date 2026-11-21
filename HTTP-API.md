# HTTP API

The development server is `http://localhost:5259`. Register and login are public. Every other route requires `Authorization: Bearer <accessToken>`. Login issues an HMAC-SHA256 JWT. The token lifetime is 60 minutes. The subject is the user id. Account and ledger operations are limited to that user.

Domain errors use `{ "error": "<message>" }`. A missing or rejected bearer token is a `401` from the authentication middleware, before a controller runs.

| Method | Route | |
|---|---|---|
| `POST` | `/api/auth/register` | Create a user. `201` with the user and a `Location` header. |
| `POST` | `/api/auth/login` | Issue an access token. `200` with `accessToken` and `expiresAt`. |
| `GET` | `/api/banks` | List the bank catalog, ordered by short name. |
| `GET` | `/api/accounts` | List the caller's accounts, ordered by name. |
| `POST` | `/api/accounts` | Open an account at a known bank. `201`. |
| `DELETE` | `/api/accounts/{id}` | Delete an account the caller owns. `204`. Another user's account is `404`. |
| `POST` | `/api/ledger` | Record a movement. `201`. |
| `GET` | `/api/ledger` | Search the caller's entries. `200` with `entries` and `nextCursor`. |

## Register and login

```json
{ "username": "ada", "password": "correct-horse" }
```

A username is 3 to 32 characters: letters, digits, dots, underscores, or hyphens. It is unique without regard to case. A password is 8 to 128 characters. Passwords are stored as PBKDF2 hashes. A taken username is `409`. Unknown user or a wrong password is `401` with `Invalid username or password.`

## Accounts

```json
{ "bankId": "7c9e6679-7425-40de-944b-e07fc1f90ae7", "name": "Checking" }
```

`bankId` must be a bank already in the catalog. The name is 1 to 80 characters. Deleting an account deletes every ledger entry that debits or credits it. It does not delete the user.

## Ledger

```json
{
  "debitAccountId": "11111111-1111-1111-1111-111111111111",
  "creditAccountId": "22222222-2222-2222-2222-222222222222",
  "amount": 10.50,
  "occurredAt": "2026-03-15T22:30:00-03:00",
  "timeZone": "America/Sao_Paulo"
}
```

Both accounts must belong to the caller, and they must be different accounts. `amount` is greater than zero and has at most two decimal places. `occurredAt` is the instant. `timeZone` is an IANA id stored with that instant.

A search needs a debit account, a credit account, or a time window. Each value that is present narrows the result.

| Query | Role |
|---|---|
| `debitAccountId` | Account the money left |
| `creditAccountId` | Account the money entered |
| `from` | Local start, inclusive. A date means midnight. No offset. |
| `to` | Local end, exclusive. No offset. |
| `timeZone` | IANA id used to convert `from` and `to` to UTC |
| `limit` | Page size. Default 100. Minimum 1. Maximum 100. |
| `cursor` | Continue the same search |

`from` and `to` are compared with `occurredAt` after they are converted to UTC. Pages are ordered by `occurredAt` only. `nextCursor` is omitted on the last page. A cursor belongs to the filters that produced it. A different filter is a new search.

```http
GET /api/ledger?from=2026-03-01T00:00:00&to=2026-04-01T00:00:00&timeZone=America/Sao_Paulo&limit=50
```
