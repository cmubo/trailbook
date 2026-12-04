# Trailbook

A private hiking journal for a small group of friends. Invite-only; one Owner runs the group.

## Language

**Trailbook**:
The product: a private, invite-only hiking journal web app for one friend group.
_Avoid_: Trail Journal, the journal (as a product name)

**Owner**:
The single privileged member who creates and edits hikes, manages invitations and membership, and recovers admin access. Authenticated like everyone else; privilege comes from a trusted server-side role, not from knowing a URL.
_Avoid_: admin (as a role name), superuser

**Member**:
An invited, authenticated person in the group who can view hikes, upload photos, comment, and rate. Cannot create, edit, or delete hikes, or manage invitations.
_Avoid_: user (when you mean a group member), friend (as a role)

**Invite**:
An Owner-issued offer for a specific email to join as a Member. The Owner sets the Member's display name when sending the Invite; the Member may change that name later. Pending until accepted, cancelled, or otherwise closed; not a public signup link. The Owner can Resend a pending Invite or Resend email for a Member who never finished first login.
_Avoid_: invitation link (as a synonym for open registration), invite code

**Launch**:
The first private go-live for real friends: production hosting, working email auth, and the agreed launch-ready product bar. Not a public release.
_Avoid_: GA, public launch, v1 marketing launch

**New member**:
A person accepting their first Invite and signing in for the first time. Optimise first-run for them, not for anonymous visitors.
_Avoid_: new user (when you mean a group member), visitor, signup

**Display name**:
The name shown for a Member in the journal. Set by the Owner on Invite; editable later by that Member on their profile (1–80 characters after trim).
_Avoid_: username, handle, full legal name (unless they choose that)

**Filter sheet**:
The mobile-only bottom sheet on the hike list used to edit hike filters. It is dismissible (including swipe-down) and is not a centered modal dialog.
_Avoid_: Filters modal, drawer (except when naming the Vaul primitive), bottom dialog
