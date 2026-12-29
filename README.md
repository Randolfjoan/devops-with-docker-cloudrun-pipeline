# Cloud Run deployment pipeline (DevOps with Docker 2026, exercise 3.2)

Deployment pipeline for the containerized Go backend application (exercise 1.13),
deployed to Google Cloud Run.

**Deployed application:** https://dod-backend-example-577864534372.us-central1.run.app/ping

Every push to `main` triggers the GitHub Actions workflow
`.github/workflows/deploy-cloudrun.yml`, which:

1. Authenticates to Google Cloud with the `GCP_SA_KEY` service account secret.
2. Builds the Docker image from this repository and pushes it to Artifact Registry
   (`us-central1-docker.pkg.dev/proyecto-de-prueba-412015/fso/backend-example:<commit sha>`).
3. Deploys the new image to the Cloud Run service `dod-backend-example` (region `us-central1`)
   using `google-github-actions/deploy-cloudrun`.

The service responds `pong` on `/ping`.

## Application development

Install [golang](https://golang.org/doc/install) 1.16.

Build the project with `go build` (it generates a binary named "server").
Run tests with `go test ./...`.
Execute it with `./server`.

The server accepts the following environment variables:

- `PORT` to choose which port for the application. Default: 8080
- `REQUEST_ORIGIN` to pass an url through the cors check. Default: https://example.com
- `REDIS_HOST` The hostname for redis. (port will default to 6379)
- `POSTGRES_HOST` The hostname for postgres database. (port will default to 5432)
- `POSTGRES_USER` database user. Default: postgres
- `POSTGRES_PASSWORD` database password. Default: postgres
- `POSTGRES_DATABASE` database name. Default: postgres

Docker: `docker build -t backend-example .` and `docker run -p 8080:8080 backend-example`.
