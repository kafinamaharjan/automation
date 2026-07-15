# Horizon Institute static website

A responsive static institution landing page served by Nginx.

## Run locally

```sh
docker build -t horizon-institute .
docker run --rm -p 8080:80 horizon-institute
```

Open `http://localhost:8080`.

## Jenkins

The included Jenkinsfile checks required files, builds the Docker image, and verifies the resulting container contains the site entry point.
