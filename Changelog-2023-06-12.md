### Changes since June 05 2023

* Presence avatars now include your own user. Which means there is always at least one avatar (myself) in the presence stack.
* Presence now properly picks up user nicknames or first/last names (with nickname preferred)
* The annotation popup now properly displays authorship
  * Avatar + name of the author, if available
  * 'Anonymous' as the name label, if no nickname/first/last name set
  * TODO: display proper avatar
* Privacy architecture: body content (comments!) is no longer broadcast through the realtime ephemeral channel (which cannot be covered through Supabase auth). Instead, body content is __only__ broadcast through CDC change events, which are covered by our access policies.