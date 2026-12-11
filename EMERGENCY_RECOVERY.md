# YouSound emergency maintenance and recovery

This is the supported owner-controlled emergency lock. It does not create a secret code, hidden route, or login bypass.

## Enable emergency maintenance

1. Open the YouSound web service in the Render dashboard.
2. Open Environment.
3. Add or change `EMERGENCY_MAINTENANCE_MODE` to `true`.
4. Save the environment changes and allow Render to restart the service.
5. Confirm the public maintenance page is displayed and the status page remains reachable.

While enabled, the server returns HTTP 503 for application API routes except read-only status/maintenance checks and logout. The UI displays the emergency page even to signed-out visitors. The ordinary Admin Access link is hidden so it does not imply that the lock can be bypassed inside the application.

## Restore service

1. Return to the same Render service's Environment page.
2. Change `EMERGENCY_MAINTENANCE_MODE` to `false`, or remove the variable.
3. Save the changes and wait for the service restart.
4. Confirm login, the library, and messaging work again.

The emergency lock is controlled by the hosting environment, not by a client-side code. Keep Render account access protected with multi-factor authentication and keep a separate recovery contact or owner account available.

## Egress controls included in this branch

- Full library synchronization no longer runs on signed-out page loads.
- Signed-in full synchronization runs every five minutes instead of every two minutes.
- Chat list/message refresh runs once per minute while the Chat area is visible.
- Chat notification previews poll once per minute and stop while Chat is open.
- Chat transcript reads default to the newest 60 messages (maximum 100); the admin master feed is capped at 100.
- The admin master feed is fetched only when its tab is open, not on every oversight subtab.
- The database query reads newest-first with a hard limit and returns messages to the UI in chronological order.

These changes reduce future traffic; they do not reverse egress already consumed. Verify the exact service responsible in Supabase Usage after deployment. This repository cannot inspect your live Supabase usage dashboard or confirm a new daily total by itself.
