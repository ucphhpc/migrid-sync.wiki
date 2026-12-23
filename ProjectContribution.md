# Project Contribution

We're working on a [[coding style guide|CodingStyleGuide]] and an introduction to our [[automated testing|AutomatedTesting]] approach to help existing and future code contributors in getting their work integrated or adopted. Please also carefully read about [[coding security|CodingSecurity]] if you want to contribute with code.

We rely on pull requests with review for all such contributions, so please make your own clone of the code and work from there in order to contribute. 
* New and experimental features generally **must** be implemented in a way to reduce security risks and avoid interference with existing components. New services and experimental functions should be disabled by default and only explicitly enabled e.g. through configuration settings with a clear description.
* All changes to code paths used in production **must** be carefully tested including in dev/test deployment as explained in the [code testing guide](CodeTestingGuide) before merge. This is particularly important for core code modules and services. Only pure unit tests, client-side scripts, etc. that are _not_ intended to run on production sites are excluded from this requirement.
* All errors from the automatic continuous integration and code sanity checks should similarly be addressed before merge. Lint errors from _existing_ code but triggered by a PR changing the same module are acceptable and should then be registered in an issue or placeholder PR for later fixing.

We recommend using draft PRs for work-in-progress and only toggle draft status once ready for review.

We fundamentally do not care if you have written the code completely alone or e.g. with assistance from generative AI (LLMs) or similar tools; as long as you fully understand, tested and commit to every line of it. In other words it remains your sole responsibility what the code does, that it's secure and that it doesn't infringe on copyrights. In contrast we most certainly do **not** want random AI generated "drive-by" patches that don't adhere to all of the above.

## Testing of contributed changes

We place emphasis on validating the changes we make before they reach end users. Please see the [Testing](Testing/TestingIndex.md) area of the wiki for more information.

## Contributing as a non-developer

If you are not a developer but have suggestions or requests you may still be able to help by [[requesting features or reporting bugs|UsingIssues]]. We cannot guarantee that they will be implemented or in what time frame but will evaluate all inquiries.