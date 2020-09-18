The GitHub fetcher (```GitHubController.java```) is a classic Spring ```@RestController``` with one ```@RequestMapping``` that handles POST requests from the GitHub API. The API sends request of the ```application/json``` type every time a new commit is pushed in the directory.

This component requires additional setup from the GitHub API side -- GitHub Webhooks must be enabled for the app url.

To setup the right Webhook in your repository navigate to Settings > Webhooks > Add webhook. Disable _SSL verification_, choose _Just push events_. Provide the url, that should be of the following form ```base_url/github-info```. Enjoy!

This component passively receives data of the JSON format from the API, maps it into a ```GitHubData.java``` POJO and places it into the storage, using an instance of the ```StorageRepository```.

This part of the application was added in [this CL](https://github.com/googleinterns/step240-2020/pull/58)
