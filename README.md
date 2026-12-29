# Okta Identity Lab

Hands-on lab in an Okta developer org covering the core identity lifecycle, MFA, and role-based app access. Personal details are blacked out in the screenshots.

## 1. Users
Created two test users with admin-set temporary passwords and a forced reset on first login.
![Users](01-users.png)

## 2. Groups and joiner
Created role groups (Nurses, IT-Staff) to model departments, then added a new user to Nurses.
![Groups](02-groups.png)
![Joiner](03-joiner.png)

## 3. Mover
Moved the user from Nurses to IT-Staff, removing old access first to prevent privilege creep.
![Mover](04-mover.png)

## 4. Leaver
Deactivated a user instead of deleting, keeping the record for audits.
![Leaver](05-leaver.png)

## 5. Required MFA
Set Okta Verify as required in the enrollment policy, then enrolled a phone and signed in with a time-based code (TOTP).
![MFA required](06-mfa-required.png)
![MFA login](07-mfa-login.png)

## 6. Role-based app access (RBAC)
Assigned an app to the IT-Staff group, not to individuals. The app appeared for the user automatically because of group membership.
![App assignment](08-app-assignment.png)
![App on dashboard](09-app-on-dashboard.png)

## What I learned
- Joiner, mover, leaver is the core of identity work
- Deactivate rather than delete to keep audit history
- Group-based access is faster, more consistent, and removes access automatically when people move
- Exact naming matters: a typo in a group name can break access rules
