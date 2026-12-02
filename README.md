# RunIt app: shipped, measured and recovered 

A small Python web app, containerised with Docker, deployed by a GitHub Actions pipeline, and run with the basics of reliability engineering.

## Architecture
GitHub push → GitHub Actions (build image, push to GitHub Container Registry, deploy) → Azure Container Apps (or Render) → users.

# 1. Build and measure it locally
A small app with a health check and a way to check it meets its target.

## Write the app, Dockerfile and SLO check

    cat > app.py <<'EOF'
    import os
    from http.server import BaseHTTPRequestHandler, HTTPServer

    MESSAGE = "Hello from RunIt Weekend!"


    def home_page():
        return f"<h1>{MESSAGE}</h1><p>Now with a health check, an SLO and a rollback plan.</p>"


    class Handler(BaseHTTPRequestHandler):
        def send(self, status, body, content_type="text/html; charset=utf-8"):
            data = body.encode()
            self.send_response(status)
            self.send_header("Content-Type", content_type)
            self.send_header("Content-Length", str(len(data)))
            self.end_headers()
            self.wfile.write(data)

        def do_GET(self):
            if self.path == "/health":
                return self.send(200, '{"status": "ok"}', "application/json")
            try:
                self.send(200, home_page())
            except Exception as error:
                print(f"ERROR serving {self.path}: {error!r}", flush=True)
                self.send(500, "<h1>Something went wrong</h1>")


    HTTPServer(("0.0.0.0", int(os.environ.get("PORT", "8080"))), Handler).serve_forever()
    EOF
<img width="823" height="459" alt="2026-12-01_13h33_56" src="https://github.com/user-attachments/assets/a3444aa2-7dfd-4b51-ae27-2ba750277652" />

    cat > Dockerfile <<'EOF'
    FROM python:3.12-slim
    WORKDIR /app
    COPY app.py .
    ENV PORT=8080
    EXPOSE 8080
    USER nobody
    HEALTHCHECK --interval=10s --timeout=3s CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/health')"
    CMD ["python", "app.py"]
    EOF
<img width="829" height="193" alt="2026-12-01_13h35_37" src="https://github.com/user-attachments/assets/43a60db0-c7ad-4458-82fa-3726c081b29d" />

    cat > check.sh <<'EOF'
    #!/usr/bin/env bash
    # Sends 20 requests and reports how many succeeded, like an SLO check.
    URL="${1:-http://localhost:8080}"
    ok=0
    for i in $(seq 1 20); do
      code=$(curl -s -o /dev/null -w "%{http_code}" "$URL/")
      [ "$code" = "200" ] && ok=$((ok + 1))
    done
    echo "$ok/20 requests succeeded ($((ok * 5))%) at $URL"
    [ "$ok" -ge 19 ] && echo "SLO met (95% or more)" || echo "SLO BROKEN: page someone!"
    EOF
<img width="822" height="206" alt="2026-12-01_13h37_26" src="https://github.com/user-attachments/assets/dd56715e-5e4a-43f6-84d4-1f44691d93b3" />

<img width="825" height="73" alt="2026-12-01_13h38_57" src="https://github.com/user-attachments/assets/c8d78cee-1776-49ce-9377-27d97c988b4d" />

## Create a Docker Hub token and sign in

    # hub.docker.com -> sign up or sign in (free) -> Account settings -> Personal access tokens -> Generate new token
    # Description: runit · Expiration: 30 days · Access permissions: Read-only -> Generate, then copy it
    docker login -u your-docker-hub-username

    # Authenticates to a Docker registry so you can push/pull private images.

    # Password: paste the token (nothing shows as you paste; that is normal), then press Enter
    docker pull python:3.12-slim

    # Downloads a Docker image from a registry (like Docker Hub) to your machine.

<img width="824" height="356" alt="2026-12-01_13h48_57" src="https://github.com/user-attachments/assets/472c22f1-9c3d-4919-8fa5-7c23ed106bad" />


## Build the image, Start the app, check healthy status and measure it against your SLO

    # Builds a Docker image from the Dockerfile in the current directory. The -t flag tags it with a name.
    docker build -t runit-app:good .

<img width="853" height="258" alt="2026-12-01_14h04_17" src="https://github.com/user-attachments/assets/73da7158-1042-4c4d-91bd-6c5c4fc2a548" />

    # Creates and starts a new container in the background, with port mapping, with a custom name from the specified image.
    docker run -d -p 8080:8080 --name runit runit-app:good
    # Lists currently running containers.
    docker ps
<img width="858" height="139" alt="2026-12-01_14h06_12" src="https://github.com/user-attachments/assets/96f6cb75-8588-496a-8dc9-bc04578a8308" />

    # Transfers data from or to a server — commonly used to test APIs or download files.
    curl localhost:8080/health
    bash check.sh

<img width="851" height="109" alt="2026-12-01_14h09_24" src="https://github.com/user-attachments/assets/b07dcf00-e39d-4665-bba1-0df2363ef8fb" />
<img width="855" height="86" alt="2026-12-01_14h12_01" src="https://github.com/user-attachments/assets/77510d3a-387c-45f5-89a8-c8b08b92ea4e" />

## Stop the app and Commit

    # Removes a stopped container. Use -f to force-remove a running one.
    docker rm -f runit
<img width="855" height="76" alt="2026-12-01_14h13_22" src="https://github.com/user-attachments/assets/2196416b-d27c-4cd3-a785-ccac0a701995" />

    # Stages the specified file(s) for the next commit.
    git add app.py Dockerfile check.sh

    # Saves the staged changes as a new commit, with the message after -m.
    git commit -m "feat: app with health endpoint and SLO check"

    # Shows the commit history. --oneline condenses each commit to one line, --graph shows branches visually.
    git log --oneline -1
<img width="858" height="231" alt="2026-12-01_14h16_42" src="https://github.com/user-attachments/assets/47efa160-df56-4f3a-976a-df9e41b3ea2d" />


# 2. Go live with a pipeline
Put the app on the internet and make every push deploy it.

## Set your GitHub username

    # Replace YOUR-USERNAME with your real GitHub username, in lowercase (e.g. export GH_USER=adaobi-dev)

    # Exports GH_USER as an environment variable so child processes can access it.
    export GH_USER=YOUR-USERNAME

    # Prints text to the terminal — also used to write to files with > or >>.
    echo $GH_USER
<img width="852" height="112" alt="2026-12-01_14h20_20" src="https://github.com/user-attachments/assets/ddb912e7-935e-47e6-8199-639bf3565d5b" />

## Create one GitHub token and sign Docker in with it

    # GitHub -> Settings -> Developer settings -> Personal access tokens -> Tokens (classic) -> Generate new token (classic)
    # Note: runit · Expiration: 30 days · Scopes: repo, workflow, write:packages -> Generate token, then copy it
    
    # Exports GH_TOKEN as an environment variable so child processes can access it.
    export GH_TOKEN=PASTE-YOUR-TOKEN-HERE

    # Prints text to the terminal — also used to write to files with > or >>.
    echo $GH_TOKEN | docker login ghcr.io -u $GH_USER --password-stdin

    # Sets Git configuration (user name, email, aliases, etc.).
    git config --global credential.helper store

<img width="857" height="233" alt="2026-12-01_14h40_07" src="https://github.com/user-attachments/assets/5d3fdb13-2a94-4cd9-a33c-01adc2a1829a" />

## Create the GitHub repository and push

    # On github.com: New repository -> name: runit-app -> Public -> Create (no README).
    # Prints text to the terminal — also used to write to files with > or >>.

    echo "LABEL org.opencontainers.image.source=https://github.com/$GH_USER/runit-app" >> Dockerfile

    # Saves the staged changes as a new commit, with the message after -m.
    git commit -am "chore: link image to repository"

    # Stages the specified file(s) for the next commit.
    git remote add origin https://github.com/$GH_USER/runit-app.git

    # Uploads your local commits to the remote repository.
    git push -u origin main

<img width="857" height="346" alt="2026-12-01_14h48_11" src="https://github.com/user-attachments/assets/b6dc3389-970d-4ad6-9ec8-7f9ee3e17e41" />

## Publish the first image and Deploy to Azure Container Apps

    # Prints text to the terminal — also used to write to files with > or >>.
    echo $GH_USER

    # Builds a Docker image from the Dockerfile in the current directory. The -t flag tags it with a name.
    docker build -t ghcr.io/$GH_USER/runit-app:v1 .
<img width="854" height="353" alt="2026-12-01_15h00_26" src="https://github.com/user-attachments/assets/5eaca9b3-0c54-40e8-9499-d47173d1c7a6" />

    # Lists all Docker images stored on your machine.
    docker images
 
    # Uploads a local Docker image to a registry so others (or your servers) can pull it.
    docker push ghcr.io/$GH_USER/runit-app:v1
<img width="857" height="327" alt="2026-12-01_15h00_51" src="https://github.com/user-attachments/assets/3223d220-6e7c-474d-a535-c79f06435e99" />

    # Find your package: run echo $GH_USER to see your GitHub username, then open https://github.com/users/YOUR-USERNAME/packages/container/package/runit-app with YOUR-USERNAME replaced by it
    # Or: github.com -> your profile picture (top right) -> Your profile -> Packages tab -> click runit-app
    # Not listed? The push did not finish: run docker push again. Also on the repo page under Packages, right-hand side.
    # Then on the package page: Package settings (right-hand side, bottom):
    # 1. Change visibility -> Public
    # 2. Manage Actions access -> Add Repository -> runit-app -> Role: Write
<img width="892" height="329" alt="2026-12-01_15h05_50" src="https://github.com/user-attachments/assets/54c8ffc8-e1b4-4413-ba60-39fe48811767" />

    # Signs you in to your Azure account so you can run commands against your subscription.
    az login --use-device-code

    # Runs the Azure CLI command "az extension add" — see "az extension add --help" for details. 
    az extension add --name containerapp --upgrade

    # Switches on an Azure service (resource provider) for your subscription.
    az provider register --namespace Microsoft.App --wait

    #  Switches on an Azure service (resource provider) for your subscription.
    az provider register --namespace Microsoft.OperationalInsights --wait

    # Creates a resource group called "runit-rg" — a logical container for all the Azure resources in this lab.
    az group create --name runit-rg --location northeurope


    # Before you deploy: your package must be Public, or Azure cannot pull it. Check: https://github.com/users/YOUR-USERNAME/packages/container/package/runit-app shows Public

    # Runs the Azure CLI command "az containerapp up" — see "az containerapp up --help" for details.
    az containerapp up --name runit-app --resource-group runit-rg --location northeurope --image ghcr.io/$GH_USER/runit-app:v1 --ingress external --target-port 8080

    # Runs the Azure CLI command "az containerapp show" — see "az containerapp show --help" for details.
    az containerapp show --name runit-app --resource-group runit-rg --query properties.configuration.ingress.fqdn -o tsv

    # Exports APP_URL as an environment variable so child processes can access it.
    export APP_URL=https://PASTE-THE-ADDRESS-FROM-THE-LINE-ABOVE

    # Transfers data from or to a server — commonly used to test APIs or download files.
    curl $APP_URL/health
    
    bash check.sh $APP_URL


## Add the pipeline

    # Displays the current Azure subscription and tenant you are logged into.
    az account show --query id -o tsv

    # Exports SUB_ID as an environment variable so child processes can access it.
    export SUB_ID=PASTE-THE-ID-FROM-THE-LINE-ABOVE

    # Runs the Azure CLI command "az ad sp" — see "az ad sp --help" for details.
    az ad sp create-for-rbac --name runit-github --role contributor --scopes /subscriptions/$SUB_ID/resourceGroups/runit-rg --json-auth


    # Copy the whole JSON. github.com -> runit-app -> Settings -> Secrets and variables -> Actions -> New repository secret
    # Name: AZURE_CREDENTIALS Value: the JSON you copied
    # github.com -> runit-app -> Settings -> Actions -> General -> Workflow permissions:
    # choose Read and write permissions -> Save
    # Give the pipeline write access to your package (without this, Build and push fails with denied, even though deploy.yml has packages: write):
    # https://github.com/users/YOUR-USERNAME/packages/container/package/runit-app -> Package settings -> Manage Actions access
    # -> Add repository -> pick the repository you pushed to in step 3 (YOUR-USERNAME/runit-app) -> Role: Write. Skip if you did this in step 4.

    # Creates a new directory (folder).
     mkdir -p .github/workflows

     type > .github/workflows/deploy.yml <<'EOF'
     name: deploy

     on:
      push:
        branches: [main]
      workflow_dispatch:

    permissions:
      contents: read
      packages: write

    jobs:
      deploy:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v7

          - name: Log in to GitHub Container Registry
            uses: docker/login-action@v4
            with:
              registry: ghcr.io
              username: ${{ github.actor }}
              password: ${{ secrets.GITHUB_TOKEN }}

          - name: Build and push the image
            run: |
              IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/runit-app:${GITHUB_SHA::7}
              docker build -t "$IMAGE" .
              docker push "$IMAGE"
              echo "IMAGE=$IMAGE" >> "$GITHUB_ENV"

         - name: Log in to Azure
           uses: azure/login@v3
           with:
             creds: ${{ secrets.AZURE_CREDENTIALS }}

        - name: Deploy to Azure Container Apps
          run: az containerapp update --name runit-app --resource-group runit-rg --image "$IMAGE"
    EOF

<img width="855" height="490" alt="2026-12-01_16h08_34" src="https://github.com/user-attachments/assets/589cbfff-3de0-4fd2-af60-bf7af8cb1e5b" />

    # Stages all changed files for the next commit.
    git add .github/workflows/deploy.yml

    # Saves the staged changes as a new commit, with the message after -m.
    git commit -m "ci: deploy on every push"

    # Uploads your local commits to the remote repository.
    git push

    # github.com -> runit-app -> Actions: wait for "deploy" to turn green (about 2 minutes)


# 3. Break it in production
Ship a realistic mistake and see how it shows up.

## Ship a "discount" feature with a hidden bug

    cat > app.py <<'EOF'
    import os
    from http.server import BaseHTTPRequestHandler, HTTPServer

    MESSAGE = "Hello from RunIt Weekend!"


    def home_page():
        discount = int(os.environ["DISCOUNT_PERCENT"])   # new feature: show a discount
        return f"<h1>{MESSAGE}</h1><p>Today only: {discount}% off all courses!</p>"


    class Handler(BaseHTTPRequestHandler):
        def send(self, status, body, content_type="text/html; charset=utf-8"):
            data = body.encode()
            self.send_response(status)
            self.send_header("Content-Type", content_type)
            self.send_header("Content-Length", str(len(data)))
            self.end_headers()
            self.wfile.write(data)

       def do_GET(self):
            if self.path == "/health":
                return self.send(200, '{"status": "ok"}', "application/json")
            try:
                self.send(200, home_page())
            except Exception as error:
                print(f"ERROR serving {self.path}: {error!r}", flush=True)
                self.send(500, "<h1>Something went wrong</h1>")


    HTTPServer(("0.0.0.0", int(os.environ.get("PORT", "8080"))), Handler).serve_forever()
    EOF

    #  Saves the staged changes as a new commit, with the message after -m.
    git commit -am "feat: show today's discount"

    # Shows the commit history. --oneline condenses each commit to one line, --graph shows branches visually.
    git log --oneline -1

    # Uploads your local commits to the remote repository.
    git push


    # Actions: wait for "deploy" to turn green. The pipeline is happy; your users will not be.

## See the SLO break

    # Transfers data from or to a server — commonly used to test APIs or download files.
    curl $APP_URL/health

    bash check.sh $APP_URL

## Find the cause in the logs

    # Runs the Azure CLI command "az containerapp logs" — see "az containerapp logs --help" for details.
    az containerapp logs show --name runit-app --resource-group runit-rg --tail 20

    # Look for the line that starts with ERROR
    # Render: your service -> Logs, and look for the ERROR line

# 4. Fix it 
Restore service fast, write it up, claim your credential.

## Roll back with git revert

    date -u +"rollback started %H:%M:%S UTC"

    # Creates a new commit that undoes a previous commit — safe way to undo in shared branches.
    git revert --no-edit HEAD

    # Shows the commit history. --oneline condenses each commit to one line, --graph shows branches visually.
    git log --oneline -3

    Uploads your local commits to the remote repository.
    git push

    
    # Actions: wait for "deploy" to turn green, then:
    bash check.sh $APP_URL

    date -u +"service restored %H:%M:%S UTC"

## Summary

The project demonstrates a complete workflow for creating, structuring, validating, and version-controlling a Kubernetes YAML manifest.

Starting with a minimal configuration, the manifest is progressively built into a Pod definition containing metadata and a container specification. The completed configuration is then committed to Git and pushed to GitHub, providing a structured, traceable, and maintainable representation of the Kubernetes infrastructure configuration.

