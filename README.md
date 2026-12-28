# Personal website

This repo contains all of the code used to set up my website.

## Deployment

The website runs on my k3s cluster ([homelab](https://github.com/dominik-matic/homelab)). The Kubernetes manifests are in `deploy/`; Flux applies them from this repo. The heimdallr rate limiter runs as a sidecar, with its policy in `deploy/heimdallr-policy.yml`. TLS and routing are handled by the cluster's Gateway.

## CI/CD

Every push that changes `app/` builds a multi-arch (amd64/arm64) image and pushes it to `ghcr.io/dominik-matic/my-website`, tagged `sha-<commit>`, `main-<sha>-<timestamp>` and `latest`. Flux image automation picks up each new `main-…` tag and commits it to `deploy/deployment.yaml`.

## The website

I'm not a front-end guy, so I try to keep it as simple as I can, but then again, I don't want it looking awful. The webpage is mostly basic HTML, some Bootstrap so it looks decent, and a little bit of javascript. All served to you by a simple node.js server.

This is all contained in the `app` folder which also contains the `Dockerfile` (and `.dockerignore`) used to build the docker image that runs the server.


## TODO

### Add more features to the web server

Maybe a page/section with my projects, my CV, etc.
