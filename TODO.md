# TODO List for Symfony Security Configuration

- [x] Edit config/packages/security.yaml: Change access_control to use IS_AUTHENTICATED_FULLY for /dashboard path
- [x] Start the Symfony development server
- [x] Test access to /dashboard as admin user (should show Admin message) - Tested via curl, 200 OK
- [x] Test access to /dashboard as user user (should show User message) - Tested via curl, 200 OK
- [x] Test access to /dashboard without logging in (should prompt for credentials) - Tested via curl, 401 Unauthorized
