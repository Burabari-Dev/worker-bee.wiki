# Authentication
### Authentication Type
- Initial development would use Email & Password (Spring Boot DaoAuthenticationProvider).
- Final implementation would use OAuth2 along with the Email & Password authentication.
- Only providers that conform to the OpenID spec. would be used. Microsoft and Google are both in conformance, but for simplicity, only Google would be used. In case of technical difficulties, Microsoft would be held as a backup.

- Authenticated COMPANY employees would be re-directed to the dashboard UI.
- Authenticated REMOTE WORKERS would be re-directed to their own profile page.
- First time authentication of users (and users with incomplete profiles) would re-direct to user profile setup page.
- First time running the software should re-direct to Super-Admin setup page.

# Authorization
- Authorization would be strictly enforced by ONLY permissions.
- Roles would only be used to group together related permissions, or permissions that a specific type of user should have.