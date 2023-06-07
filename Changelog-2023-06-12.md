### Changes since June 05 2023

* __Presence avatars now include your own user.__ Which means there is always at least one avatar (myself) in the presence stack.
* __Presence now properly picks up user nicknames__ or first/last names (with nickname preferred)
* The annotation popup now properly displays authorship
  * __Avatar + name of the author__, if available
  * __'Anonymous'__ as the name label, if no nickname/first/last name set
  * __Anonymous avatar__ if the anonymous author is currently present 
  * __No avatar__ if the anonymous author is not currently present 
* Updates due to __DB schema changes__ - layers now support n-to-m relations to contexts
* __Privacy enhancement__: body content (comments!) is no longer broadcast through the realtime ephemeral channel (which cannot be covered through Supabase auth). Instead, body content is __only__ broadcast through CDC change events, which are covered by our access policies.
* __Feautre: Private Annotations__ (beta!)