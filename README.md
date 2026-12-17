# Deploy OpenClaw on Pergola

[Pergola](https://docs.pergola.cloud/docs/overview) is a deployment and runtime platform for web and server applications, a high-availability cluster with auto-scaling, failover handling, fully managed TLS certificates and much more.

[OpenClaw](https://github.com/openclaw/openclaw) is an open-source personal AI assistant. Its Gateway connects your models to chat channels like Telegram, Discord, Slack or WhatsApp. The Gateway runs agents with tools, memory and skills, and has a browser-based Control UI.

You can deploy your personal isolated OpenClaw instance on Pergola in a matter of minutes, just follow the steps below.

---
## Deployment Steps

If you do not have a Pergola account yet, signup here: https://console.pergola.cloud

You can use the [CLI](https://get.pergo.la/cli) as described below, or follow the same steps in the [web UI](https://console.pergola.cloud).

### 1. Create your Project

```sh
# Generate a unique project ID
PROJECT_ID="my-openclaw-$(openssl rand -hex 2)"

pergola create project $PROJECT_ID \
  --git-url https://github.com/datasophie/openclaw-pergola.git \
  --display-name "My OpenClaw"
```

---
### 2. Push Build
Push the build, it will run in the background:
```sh
pergola push build -p $PROJECT_ID
```
This may take a few minutes, but you can proceed with the next steps.

---
### 3. Create a Stage
This will be your personal OpenClaw environment:
```sh
pergola create stage dev -p $PROJECT_ID --type dev
```
You can create as many Stages as you wish.

---
### 4. Set environment variable `OPENCLAW_GATEWAY_TOKEN`
The Gateway is reachable via a public URL, so you need this token to authenticate with it when you access the Control UI or the API. Without the token, the Gateway does not start.

Generate a random secret and bind it to your Stage:
```sh
# Generate a random token
OPENCLAW_GATEWAY_TOKEN=$(openssl rand -hex 32)

# Bind the token to the stage
pergola add config-data default -p $PROJECT_ID -s dev \
  --env OPENCLAW_GATEWAY_TOKEN=$OPENCLAW_GATEWAY_TOKEN

# Show the token
echo "your OPENCLAW_GATEWAY_TOKEN: $OPENCLAW_GATEWAY_TOKEN"
# or retrieve it anytime from Pergola
pergola list config-data -p $PROJECT_ID -s dev default --with-values
```

---
### 5. Add your model provider keys
OpenClaw reads provider API keys from its `.env` file. Create a local file named `.env` with the keys of the providers you want to use:
```sh
ANTHROPIC_API_KEY=<your_api_key>
# OPENAI_API_KEY=<your_api_key>
# GEMINI_API_KEY=<your_api_key>
# OPENROUTER_API_KEY=<your_api_key>
```

and bind it to your Stage:
```sh
pergola add config-data default -p $PROJECT_ID -s dev --file .env
```

---
### 6. Push Release once Build is ready
```sh
# Check if your build is ready
pergola list builds -p $PROJECT_ID

# Once ready, push a new release with the latest build and your configuration
pergola push release -p $PROJECT_ID -s dev -b main_b1 -c default

# Get URL of the just deployed OpenClaw Gateway
pergola list components -p $PROJECT_ID -s dev
```

👍 The part on Pergola is done. Now you can finish the setup of OpenClaw itself.

---
### 7. Initialize OpenClaw
Set the Gateway's public URL, so the Control UI accepts requests from your browser, and trust Pergola's ingress proxies, so the Gateway accepts requests forwarded by them. Then restart the Gateway:
```sh
pergola exec openclaw -p $PROJECT_ID -s dev -- \
  openclaw config set gateway.mode local
pergola exec openclaw -p $PROJECT_ID -s dev -- \
  openclaw config set gateway.publicOrigin https://<your_openclaw_url>
pergola exec openclaw -p $PROJECT_ID -s dev -- \
  openclaw config set gateway.trustedProxies '["10.0.0.0/8","172.16.0.0/12","192.168.0.0/16"]'
pergola exec openclaw -p $PROJECT_ID -s dev -- \
  openclaw config set logging.file /tmp/openclaw/openclaw.log

pergola restart component openclaw -p $PROJECT_ID -s dev
```
Use the exact URL from step 6, with `https://` and the host, but no path and no trailing `/`.

Without `gateway.trustedProxies` the browser gets the error `proxy_attribution_required`.

OpenClaw refuses to write its log files below the storage mount, because the mount directory is group-writable. `logging.file` moves the log file to `/tmp`, otherwise every command prints `log directory unavailable`. The file is lost on restart. The Gateway output stays available in the Pergola stage logs.

Then run OpenClaw's onboarding to choose your model, agent and channels:
```sh
pergola exec openclaw -p $PROJECT_ID -s dev -- openclaw onboard
```
If onboarding reports that OpenClaw state is undergoing offline maintenance, the Gateway is still starting up. Wait a minute and run it again.

---
### 8. Pair your browser
Open the URL from step 6 and paste your `OPENCLAW_GATEWAY_TOKEN` into the Control UI. You have to approve every new browser once as a paired device:
```sh
# List pending pairing requests
pergola exec openclaw -p $PROJECT_ID -s dev -- openclaw devices list

# Approve your browser's request
pergola exec openclaw -p $PROJECT_ID -s dev -- openclaw devices approve <requestId>
```

🚀 **That's it! Your OpenClaw is live at the URL Pergola has provided above.**

---
## Operate

You can launch the OpenClaw CLI via:
```sh
pergola exec openclaw -p $PROJECT_ID -s dev -- openclaw
```

or `bash` into your environment then run the commands you need:
```sh
pergola exec openclaw -p $PROJECT_ID -s dev -- bash
```

For convenience, you can add this alias to your shell config:
```sh
alias openclaw="pergola exec openclaw -p $PROJECT_ID -s dev -- openclaw"
```

Then run commands like `openclaw status`, `openclaw channels add` or `openclaw doctor`.
See [OpenClaw documentation](https://github.com/openclaw/openclaw/tree/main/docs/cli) for further CLI options and details.

**Any command you run is executed seamlessly *inside* the Stage, not on your local machine.**

---

### Configuration options

`/home/node/.openclaw` is OpenClaw's state directory, where it stores its configuration `openclaw.json`, SQLite databases, credentials, agents and the workspace. The [pergola.yaml](pergola.yaml) maps this directory to a persistent storage, so the data survives a restart. After the first start, OpenClaw owns `openclaw.json`. Change it with OpenClaw CLI commands or through the Control UI.

You can manage the following configuration data on Pergola:

| Key | Description | Default |
|---|---|---|
| `OPENCLAW_GATEWAY_TOKEN` | Authenticates requests to the Gateway, Control UI and API | *(none)* must be set before first Release |
| `.env` file | Provider API keys and channel tokens, see [environment variables](https://github.com/openclaw/openclaw/blob/main/docs/help/environment.md) | empty, no keys |

Re-release (with same Build) after changing any of the configuration data keys above. See [Pergola Stage Configuration](https://docs.pergola.cloud/docs/reference/configurations) for further details.

Run a single instance only. The Gateway holds a lock on its state directory.

---
### Runtime dependencies

OpenClaw tools may shell out to system binaries. The container runs as the unprivileged user `node`. The container filesystem is ephemeral - every restart wipes changes outside `/home/node/.openclaw`. Docker-based sandboxing is not available on Pergola. For persistent dependencies or further customisations, fork this repository, add a Dockerfile based on the OpenClaw image and point your [Pergola Project](https://docs.pergola.cloud/docs/reference/projects) to your new repository.

## Contributing

Pull requests are always welcome! Thank you.
