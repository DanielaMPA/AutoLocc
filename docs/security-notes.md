
# AutoLoc — Spring Security Notes

## Authentication and Authorization

Authentication verifies the identity of a user.

Authorization determines which resources an
authenticated user is allowed to access.

## Route Security Rules

| Route | Access |
|---|---|
| /api/public/** | Public |
| /api/admin/** | ADMIN only |
| /api/** | USER or ADMIN |
| Other routes | Authenticated users |

The ADMIN-specific rule must be declared before
the broader /api/** rule because Spring Security
evaluates authorization rules in order.

## HTTP Status Codes

- 200 OK: The request was successful.
- 401 Unauthorized: Authentication is missing
  or invalid.
- 403 Forbidden: Access is denied because the
  user does not have the required permissions.

## Password Encoding

BCryptPasswordEncoder is used to generate salted,
one-way password hashes.

Passwords should never be stored in plain text
in a production application.

## In-Memory Users

InMemoryUserDetailsManager provides two classroom
test accounts with USER and ADMIN roles.

This approach is suitable for development and
learning, but not for production because users
are configured directly in the source code.

## Production Improvements

To load users and roles from MySQL, the application
would require:

- Persistent user and role entities.
- Spring Data JPA repositories.
- A database-backed UserDetailsService.
- Securely hashed passwords.
- Secure credential management.

## Manual Testing

Postman is used to verify public, authenticated
and administrator-only endpoints through
HTTP Basic Authentication.
