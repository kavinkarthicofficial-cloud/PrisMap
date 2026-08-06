# Docker instructions for PrisMap

This repository includes a production-grade Dockerfile and a docker-compose.yml to run PrisMap in a container.

Files added in branch `polish/readme-deploy`:
- Dockerfile — multi-stage build (build + runtime)
- docker-compose.yml — convenience for running with an env file
- .dockerignore — files to exclude from the image
- .env.docker.example — example env file (do NOT commit secret values)

Quick start (production image)
1) Copy the example env file and fill values:
   cp .env.docker.example .env.docker
   # edit .env.docker and add your Firebase NEXT_PUBLIC_* keys

2) Build the Docker image:
   docker build -t prismap:latest .

3) Run the container:
   docker run --rm -p 3000:3000 --env-file .env.docker prismap:latest

4) Open http://localhost:3000 and sign in with Google

Quick start (docker-compose)
1) Copy env file as above:
   cp .env.docker.example .env.docker

2) Start using docker-compose:
   docker-compose up --build

3) The app will be available at http://localhost:3000

Notes
- The docker image runs `npm start` (Next.js production server). The repository already has a `start` script defined in package.json.
- Do not commit `.env.docker` (it contains API keys). Use `.env.docker.example` as the template.
- For development with hot-reload, use the normal `npm run dev` workflow locally or create a separate `Dockerfile.dev` if you want a containerized dev environment.

Security
- The NEXT_PUBLIC_* Firebase keys are intended to be public for client usage; do not include private service account keys inside the container or repository.

Vercel vs Docker
- Vercel is recommended for a public live demo (automatic builds + TLS + CDN). Docker is recommended for local reproducible runs or reviewers who want to run the app locally without installing Node.
