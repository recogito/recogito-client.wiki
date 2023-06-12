### Changes since June 05 2023

* Addressed comments from last week
  * __Presence avatars now include your own user.__ Which means there is always at least one avatar (myself) in the presence stack.
  * __Presence now properly picks up user nicknames__ or first/last names (with nickname preferred)
  * The annotation popup now properly displays authorship
    * __Avatar + name of the author__, if available
    * __'Anonymous'__ as the name label, if no nickname/first/last name set
    * __Anonymous avatar__ if the anonymous author is currently present 
    * __No avatar__ if the anonymous author is not currently present 
* Schema/DB updates
  * Layers now support n-to-m relations to contexts
  * Access permissions (beta!) are now deployed (?)
* Framework/architecture
  * __Privacy enhancement__: body content (comments!) is no longer broadcast through the realtime ephemeral channel (which cannot be covered through Supabase auth). Instead, body content is __only__ broadcast through CDC change events, which are covered by our access policies.
* Features
  * __Private Annotations__ (beta!)
* UI Design 
  * __Annotation Popup design__ - see below.

<img width="493" alt="popup-v3" src="https://github.com/recogito/unnamed-frontend/assets/470971/4202c4d3-f9e3-4cbc-bc2b-728cd9530cfb">

<img width="493" alt="popup-private-v1" src="https://github.com/recogito/unnamed-frontend/assets/470971/baf89065-71c9-44df-b4ea-037856aa2eec">

### Next Steps

* Document upload
* Image annotation UI 
  * Localization
  * Popup
* Making UI sensitive to current user's permissions