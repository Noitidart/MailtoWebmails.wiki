## Things to implement in future versions
* Add section on prefs frontend where users can supply `name` and `uriTemplate` to add in their own mailto handlers
 * See if i can give the handlers descriptions so then when i allow custom mailto handler registrations then i can use the description to show as the text on the frontend
* List out from mailto handlers, in a section on frontend, mailto handlers that were found installed but not in the addons main list (`infoForWebmailHandlers`)
* When mailto handlers are deleted/added or set to active from 3rd party source (meaning not my addon so like the ff options applcations panel or etc) the open pages should respond to those changes (i set up the pref skeleton so i got to figure what to watch now) (investigate if `hs.store()` is storing to prefs) (definitely on uninstall or install though new prefs are added to `gecko.mailto.handlers` [something like this])




## 8/31/15
* when popular service deleted on server, if user already downloaded to file, it will not delete from there
* test what happens when i take a popular to social.