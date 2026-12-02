# Delivering a container to Azure App Service

This GitHub Skills project takes a JavaScript tic-tac-toe application from source to a container running on Azure App Service. The interesting part is how three jobs agree on what to release. The first builds the static files, the second packages them into an image, and the third deploys the image identified by the Git commit.

~~~mermaid
flowchart LR
    SRC[Push to main] --> BUILD[Build with webpack]
    BUILD --> ART[Upload public directory]
    ART --> IMG[Build NGINX image]
    IMG --> GHCR[GitHub Container Registry]
    GHCR --> APP[Azure App Service]
~~~

The Actions artifact carries `public/` between runners. The registry then holds the deployable image under a full commit-SHA tag. The Dockerfile copies the checked-out project, including the downloaded build, into the NGINX web root. The application uses Azure App Service for Containers. [Production workflow](.github/workflows/deploy-prod.yml) · [Dockerfile](Dockerfile) · [Webpack output](src/webpack.config.js)

## Reproduce the build locally

Use Node.js and npm compatible with the lockfile. The recorded workflow specifies Node 16. Docker is optional for the application build. From the repository root in an isolated checkout:

~~~sh
npm ci
npm run build
~~~

The page references `public/main.js` and `public/index.css`. To inspect the built page locally with Python installed, run `python -m http.server 8080 --bind 127.0.0.1` from the root and open `http://localhost:8080`. Keep credentials outside the checkout. The Dockerfile currently copies the entire build context, so restrict the context to required site files before distributing images of your own.

## Release configuration

| Trigger | Jobs and required configuration |
| --- | --- |
| Push to main | Install and build with webpack, upload/download the build, push to GHCR and call `azure/webapps-deploy` with the commit-tagged image. The target App Service must already exist and be able to pull the package. |
| Pull request labeled `stage` | Runs the staging delivery chain. The checked-in staging image and web-app names still contain angle brackets. Set valid names and a dedicated target before using it. |
| Environment labels on a pull request | `spin up environment` configures a resource group, Linux App Service plan, web app and registry settings. `destroy environment` deletes the configured resource group. Use a disposable group dedicated to this exercise. |

The workflows reference Actions secrets named `AZURE_CREDENTIALS`, `CR_PAT` and, for resource setup, `AZURE_SUBSCRIPTION_ID`. Set the registry/package permissions and Azure identity scope to the target resources. Review the image name, registry URL, app name, subscription and resource-group settings across all three workflow files. The setup workflow also contains an angle-bracket placeholder in the app name. [Environment workflow](.github/workflows/spinup-destroy.yml) · [Staging workflow](.github/workflows/deploy-staging.yml)

## What the runs establish

In one run the webpack build and GHCR push succeeded, but the web-app deployment step failed. A later run completed all three jobs. This gives a useful troubleshooting sequence. First compare the published SHA tag with the image passed to App Service, then check the app name, Azure identity and the service's registry pull access. The run summaries establish the failing stage. They do not establish its root cause. [Earlier failure](https://github.com/Donaldodan/skills-deploy-to-azure/actions/runs/43641577139) · [Successful deployment](https://github.com/Donaldodan/skills-deploy-to-azure/actions/runs/43645217047)

Workflow status records delivery. A public HTTP smoke test, application metrics and alerts would add evidence of service health. Other improvements include limiting the Docker build context, testing a supported Node/NGINX upgrade and replacing long-lived release credentials with federated authentication.

This repository is a GitHub Skills exercise under its existing MIT license. Keep workflow changes small and include the affected run and job in a pull request. [Exercise steps](.github/steps) · [License](LICENSE)
