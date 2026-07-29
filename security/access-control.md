# Access Control Model

## Identity roles

- Standard user for daily work
- Separate administrator identity for approved administration
- Service identities with no interactive sign-in
- Emergency-access identities with monitored use
- Guest identities with sponsor and expiry

## Control pattern

1. Access is requested for a business role.
2. An authorised owner approves it.
3. IT assigns a documented group or role.
4. The user and device satisfy sign-in controls.
5. Access is reviewed after role changes and on schedule.
6. Exceptions have owner, reason and expiry.

## High-risk rules

- No shared administrator passwords.
- Privileged access is time-limited where supported.
- Recovery methods are protected as security credentials.
- Direct user permissions are avoided when group-based access is possible.
- Audit evidence is retained according to policy.
