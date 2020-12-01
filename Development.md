For the basic settings for development and to run the project, see [Setup](./Setup).

## Forking the project and submitting Pull Requests
This project uses Sonarcloud to check code quality. There are Github Actions that automatically verify the build and generate a Sonarcloud-report.
Additionally, pull requests are automatically checked. If the build fails or the Quality Gate is not passed, it is marked in the Pull Request and you need to fix the PR until it passes. Otherwise, the PR won't get merged.

If you fork the project, make sure to create a Sonarcloud token to make sure everythings works for you and the Sonarcloud check does not fail.
You need to enable Sonarcloud for you and add a Sonarcloud token to the repository of the fork as secret.
Follow the following steps to do so:
1. Log into SonarCloud and click on your profile and then go to 'My Account' and then 'Security'. Alternatively go directly to account/security. 
2. Generate your access token for SonarCloud and copy it. The access token will be provided to the build pipeline as a secret environment variable. 
3. Go to your repository settings in Github, then to 'Secrets'
4. Add a new secret with name SONAR_TOKEN and the value of the just generated access token.