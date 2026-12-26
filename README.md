# DevOps Flask App

A lightweight Flask web application packaged with Docker and deployed continuously to Render via GitHub Actions.

## Live Application

- App URL: [https://devops-flask-app-latest-nxoh.onrender.com/](https://devops-flask-app-latest-nxoh.onrender.com/)
- Health check: [https://devops-flask-app-latest-nxoh.onrender.com/health](https://devops-flask-app-latest-nxoh.onrender.com/health)

## Deployment Pipeline

Every push to `main` triggers [deploy.yml](.github/workflows/deploy.yml):

1. Checks out the repository (`actions/checkout@v4`).
2. Builds the `linux/amd64` Docker image from `Dockerfile` and pushes `:latest` and `:<commit-sha>` tags to Docker Hub (`docker/login-action@v3` + `docker/build-push-action@v5`).
3. Triggers Render's Deploy Hook (`RENDER_DEPLOY_HOOK_URL`) so Render pulls the updated image and redeploys automatically.

## Run locally

```bash
docker run -p 5000:5000 clerck123/devops-flask-app
```

Then open [http://localhost:5000](http://localhost:5000) in your browser or check the health endpoint at [http://localhost:5000/health](http://localhost:5000/health).
