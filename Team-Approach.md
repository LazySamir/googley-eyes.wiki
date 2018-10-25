
## Approach

To start, we split into two teams, one to figure out and set up testing frameworks suitable for chrome extensions
and the other working out a suitable way to access browser details required for the extensions features.

#### Testing:

1. A node-based version of Jasmine was set up to manage unit tests. This allows us to run all tests from our node environment.

2. Travis(CI), Instanbul(Code Coverage) and Eslint(Linter) were set up and configured to ensure consistently high code quality.

3. We decided to use an automated web browser for feature testing (Selenium). Configuration of Selenium was difficult and took longer than expected to resolve. Most resources available for Selenium chrome driver were not applicable in Javascript. A third person was added to the testing team to resolve this blocker. We resolved the configuration issues first in Java (just to get it working). Later we used webdriver.io that had preconfigured the selenium server that allowed us to continue in Javascript.

#### The spike:

1. Initially we researched how to access the history stored on a chrome browser as we believed this would fit our needs.
After some investigation we realised that although this would allow us access to user sites visited, we would be
unable to accurately determine user time spent on each site. i.e. if a user did not click on a link once on a site, it would record the duration as 0.

2. To resolve this issue, we decided to use the chrome extension to record site visits and duration and store these via the google.storage API. This would then be retrieved from storage and presented on the extensions main page.
- We decided to store and present sites visited before attempting to record user site duration.
- We first added dummy text to the app homepage (accessed by clicking the extension icon) to ensure we had an chrome
extension skeleton to build upon.

3. All code for these spikes were deleted. All code was rebuilt using TDD processes.