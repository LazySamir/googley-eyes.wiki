**Problem with using JS embedded in a web page directly:**

Yet the attraction of the Web is that you can browse it without necessarily trusting all the pages you visit. This is why browsers severely limit the things a JavaScript program may do: it can’t look at the files on your computer or modify anything not related to the web page it was embedded in.

Isolating a programming environment in this way is called sandboxing, the idea being that the program is harmlessly playing in a sandbox. But you should imagine this particular kind of sandbox as having a cage of thick steel bars over it so that the programs playing in it can’t actually get out.

The hard part of sandboxing is allowing the programs enough room to be useful yet at the same time restricting them from doing anything dangerous. Lots of useful functionality, such as communicating with other servers or reading the content of the copy-paste clipboard, can also be used to do problematic, privacy-invading things.

**Potential solution: **
_Use browser event APIs_
For example in Firefox: 
Use the webNavigation API to monitor browsing navigation events
Use an UrlFilter to only receive the webNavigation events of tracked sites
Use the storage API to persist data over browser reboots
Therefore, create a Firefox addon/Chrome extension to track browsing data

References: 
https://eloquentjavascript.net/13_browser.html