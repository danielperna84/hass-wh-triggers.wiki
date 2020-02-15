# Banlist

This section of the webapp provides you with an overview of currently banned IP addresses. IP addresses that show up here and exceed the configured banlimit within the configured ban time will get a [401](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401) response to __every__ request to the webapp. For those clients to regain access you either have to remove the IP address from the banlist, or the client has to wait for the ban time to expire.

## Who get's added to the banlist?

- Clients that don't use the correct hostname in their request (e.g. they browse directly to your servers IP instead of what you have configured as `ORIGIN`)
- Requests to `/register/none` (only after the first user (admin) has been created)
- Attempts to register with an invalid token
- Login-attempts with invalid / non-existent usernames
- Login-attempts with invalid passwords
- Neither TOTP nor OTP token provided during login
- Invalid TOTP or OTP token provided during login