This extension does not collect any user data. Any data that needs to be saved is stored using the storage sync API (synchronized with browser account features). No data makes it to the extension author.

Stored data is limited to custom gain configurations, which include the gain value itself and the hostname of the website into which it was applied (e.g. 2.5 and www.youtube.com).

No connection to remote servers is made and no remote code is used.

Data usage includes:
* Capturing tab audio using the tabCapture API, only to redirect it with a custom gain to the default audio output as a way of changing volume
* Aforementioned storage of user set gain values and website hostnames, which serve to make the ability to recall previously configured volume levels and set them again on user interaction work.