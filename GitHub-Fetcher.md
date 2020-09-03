The GitHub fetcher (```GitHubController.java```) is a classic Spring ```@RestController``` with one ```@RequestMapping``` that handles POST requests from the GitHub API. The API sends request of the ```application/json``` type every time a new commit is pushed in the directory.

This component requires additional setup from the GitHub API side -- GitHub Webhooks must be enabled for the app url. The url that should be provided for setting up the GitHub Webhooks should be ```base_url/github-info```.

See ```GitHubController.java``` to learn more.