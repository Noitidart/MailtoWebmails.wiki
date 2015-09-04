## Development notes
###### Updated 8/31/15
* <del>Add section on prefs frontend where users can supply `name` and `uriTemplate` to add in their own mailto handlers</del> __DONE__
 * <del>See if i can give the handlers descriptions so then when i allow custom mailto handler registrations then i can use the description to show as the text on the frontend</del __DONE__ I can save it but I dont want to, it might be used somewhere, Im not sure where, but if I decide to I still can do it, but who knows how its stored in db and stuff, right now im storing with os.file i like it
* <del>List out from mailto handlers, in a section on frontend, mailto handlers that were found installed but not in the addons main list (`infoForWebmailHandlers`)</del> __DONE__
* <del>When mailto handlers are deleted/added or set to active from 3rd party source (meaning not my addon so like the ff options applcations panel or etc) the open pages should respond to those changes (i set up the pref skeleton so i got to figure what to watch now) (investigate if `hs.store()` is storing to prefs) (definitely on uninstall or install though new prefs are added to `gecko.mailto.handlers` [something like this])</del> __DONE__



## 8/31/15
* when popular service deleted on server, if user already downloaded to file, it will not delete from there
* test what happens when i take a popular to social.
* respond with rdfobserver to keep pages up to date, in case 3rd party change
* <del>if a handler is intalled in firefox and is updated on server, when the update comes in, it doesnt update the installed details (tested with name)</del>

## 9/1/15
* <del>issue is that i have comast in sever with url_template X and old_url_templates blank. i have comcast installed with url_template Z and in file url_template Z and old_url_templates Y X. on load of fetch, its not identifying that comcast was updated even though update_time on server was increased</del>

## pending todo
* on uninstall, send message to all open clients, it should replace the innerHTML with uninstalled message
* observer 3rd party (or duplicate about:mailto pages) changes to protocols and update page
* make server backend and addon case insensitive for url_template's

## 9/2/15 todo
* perf enahance, right now on every startup of addon its checking to ensure pop.json file is written, with noOverwrite:true. i should move this on load of client page. and only do on startup of addon, if it checks to see that perf for pending submit to server is present, and it is present, then check if pop.json is there aaaand if its not then cancel the pref for submit to server as no data exists.
* When add a url that already exists, server gets it as edit, this is correct, but interesting, something to think more about
* If user is in middle of edit, then uninstalls the thing they were editing, << test this, think about it, should probably make on uninstall check if editing_id is of it, if it is then clear the edit (not necessarily the form, think about it)

## 9/3/15 Thoughts
* Possible issue if focus about:mailto tab, delete pop.json then restart so focus comes back to this tab. Think more about it. Possible solution is to move the ensuring pop.json exists to page load, which is  to be done for perf anyways. Only time on startup it will need to ensure pop.json is when it finds that pref for pending submit, then it will check for file, if its not there, then cancels pending submit.