# Your MCP Server Is a Backend Service

**Deploy, authenticate, and audit an MCP server on Cloud Run.**
Workshop material for DevFest Cloud Jakarta 2026.

Every tool you hand to an AI agent is a new endpoint into your systems. In this lab you build a Model Context Protocol (MCP) server with FastMCP, deploy it to Cloud Run as a **private** service, call it from Antigravity CLI with an ID token, and confirm in the logs that the tool calls really happened.

Everything runs in **Cloud Shell**, so you don't need to install anything on your laptop.

![What we're building](images/00-architecture.png)

## What's in this repo

| File | Use it for |
| --- | --- |
| `server.py` | The zoo MCP server with two tools (Steps 3–6) |
| `server_with_prompt.py` | The same server plus the `/find` MCP prompt (Step 7) |
| `Dockerfile` | Container definition for Cloud Run (Step 4) |
| `images/` | Screenshots of the expected result at each step |

## Before you start

- A **personal Gmail account**. Work and school accounts often block enabling the APIs this lab needs.
- A Google Cloud project with **billing enabled**. If you received workshop credits, redeem them at the start of the session: they expire 12 hours after redemption.
- A browser. Chrome works best.

> **Short on time?** You can clone this repo in Cloud Shell instead of creating the files by hand:
>
> ```bash
> git clone https://github.com/arasopraza/mcp-on-cloudrun.git mcp-on-cloudrun
> cd mcp-on-cloudrun
> ```
>
> Then skip to Step 4.

---

## Step 1: Open Cloud Shell and set your project

1. Open [Cloud Shell Editor](https://ide.cloud.google.com/). If the terminal doesn't appear, click **View → Terminal**. Click **Authorize** if prompted.
2. Set your project:

```bash
gcloud config set project [PROJECT_ID]
```

You should see `Updated property [core/project].`

Forgot your project ID? Run `gcloud projects list | awk '/PROJECT_ID/{print $2}'`.

If you see a `WARNING` asking `Do you want to continue (Y/n)?`, the ID is wrong. Press `n` and try again.

![Project set in Cloud Shell](images/01-set-project.png)

> Use the **same terminal tab** for the whole lab. A new tab loses the environment variables you set along the way.

## Step 2: Enable the APIs

```bash
export GOOGLE_CLOUD_PROJECT=$(gcloud config get-value project)

gcloud services enable \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com
```

This can take a few minutes. Wait for `Operation "operations/..." finished successfully.`

![APIs enabled](images/02-enable-apis.png)

## Step 3: Create the MCP server

```bash
mkdir mcp-on-cloudrun && cd mcp-on-cloudrun

uv init --description "Example of deploying an MCP server on Cloud Run" --bare --python 3.13

uv add fastmcp==2.12.4 --no-sync
```

Open a new file in the editor:

```bash
cloudshell edit ~/mcp-on-cloudrun/server.py
```

Paste the contents of [`server.py`](server.py) from this repo. Two parts matter most:

- The **docstring** of each tool is what the model reads to decide when to call it.
- The **`logger.info`** line in each tool is your audit trail in Step 6.

![server.py in the editor](images/03-server-py.png)

## Step 4: Deploy as a private service

Open the Dockerfile in the editor and paste the contents of [`Dockerfile`](Dockerfile):

```bash
cloudshell edit ~/mcp-on-cloudrun/Dockerfile
```

Create a dedicated service account for the server. This is the server's own identity, and it starts with no permissions.

```bash
gcloud iam service-accounts create mcp-server-sa --display-name="MCP Server Service Account"
```

Deploy with authentication required:

```bash
cd ~/mcp-on-cloudrun
gcloud run deploy zoo-mcp-server \
    --service-account=mcp-server-sa@$GOOGLE_CLOUD_PROJECT.iam.gserviceaccount.com \
    --no-allow-unauthenticated \
    --region=us-west1 \
    --source=. \
    --labels=dev-tutorial=codelab-mcp
```

When asked to create the `cloud-run-source-deploy` repository, type `Y` and press Enter. After a few minutes you should see `Service [zoo-mcp-server] revision [...] has been deployed and is serving 100 percent of traffic.`

![Deploy finished](images/04-deploy.png)

Now open the service URL in your browser. **`Error: Forbidden` means it worked**: the service rejects requests without a valid token.

![403 Forbidden in the browser](images/05-forbidden.png)

## Step 5: Connect from Antigravity CLI

Allow your account to invoke the service:

```bash
gcloud projects add-iam-policy-binding $GOOGLE_CLOUD_PROJECT \
    --member=user:$(gcloud config get-value account) \
    --role='roles/run.invoker'
```

> In production, bind `roles/run.invoker` on the service instead of the whole project:
> `gcloud run services add-iam-policy-binding zoo-mcp-server --region=us-west1 --member=user:you@example.com --role=roles/run.invoker`

Get your project number and an ID token. **The token expires after about 1 hour.**

```bash
export PROJECT_NUMBER=$(gcloud projects describe $GOOGLE_CLOUD_PROJECT --format="value(projectNumber)")
export ID_TOKEN=$(gcloud auth print-identity-token)
```

Register the server with Antigravity CLI:

```bash
mkdir -p ~/.gemini/antigravity-cli

cat > ~/.gemini/antigravity-cli/mcp_config.json << EOF
{
    "mcpServers": {
        "zoo-remote": {
            "serverUrl": "https://zoo-mcp-server-${PROJECT_NUMBER}.us-west1.run.app/mcp",
            "headers": {
                "Authorization": "Bearer ${ID_TOKEN}"
            }
        }
    }
}
EOF
```

Start Antigravity CLI from your home folder. It comes pre-installed in Cloud Shell.

```bash
cd ~
agy
```

> **Why `cd ~`?** If you start `agy` inside `~/mcp-on-cloudrun`, the agent can see `server.py` and may answer by reading the file directly instead of calling your server. You would get the right answer without testing anything.

1. Choose **OAuth** (press Enter).
2. Open the link that appears. If it isn't clickable, select the URL, copy it, and paste it into your browser.
3. Sign in with your Google account, copy the code, paste it into the terminal, and press Enter.
4. Press Enter to accept the default settings.
5. Type `/mcp`. You should see `zoo-remote` in the list. Press **ESC** to return to the prompt.
6. Ask: `Where can I find penguins?`
7. When asked for permission, press the down arrow and Enter to choose `Yes, always allow all tools from server "zoo-remote"`.

![zoo-remote listed by /mcp](images/06-mcp-list.png)

![Penguin answer with the tool call](images/07-penguins.png)

Type `/exit` and press Enter to leave Antigravity CLI.

## Step 6: Verify in the logs

The model saying it called a tool is not proof. The log is.

```bash
gcloud run services logs read zoo-mcp-server --region us-west1 --limit=5
```

Look for three lines like these:

```text
INFO:     169.254.169.126:39444 - "POST /mcp HTTP/1.1" 200 OK
[INFO]: Processing request of type CallToolRequest
[INFO]: >>> 🛠️ Tool: 'get_animals_by_species' called for 'penguin'
```

1. The request passed IAM and reached your container.
2. FastMCP received it as a tool call.
3. Your own log line names the tool and its argument.

![Tool call in the service logs](images/08-logs.png)

## Step 7: Add an MCP prompt and compare models

Add this code to `server.py`, **above** the line `if __name__ == "__main__":`. Or replace the file with [`server_with_prompt.py`](server_with_prompt.py).

```python
@mcp.prompt()
def find(animal: str) -> str:
    """
    Find which exhibit and trail a specific animal might be located.
    """

    return (
        f"Please find the exhibit and trail information for {animal} in the zoo. "
        f"Respond with '[animal] can be found in the [exhibit] on the [trail].'"
        f"Example: Penguins can be found in The Arctic Exhibit on the Polar Path."
    )
```

Redeploy. The service account and authentication settings carry over to the new revision.

```bash
gcloud run deploy zoo-mcp-server \
    --region=us-west1 \
    --source=. \
    --labels=dev-tutorial=codelab-mcp
```

Refresh your token and rewrite the config:

```bash
export ID_TOKEN=$(gcloud auth print-identity-token)
export PROJECT_NUMBER=$(gcloud projects describe $GOOGLE_CLOUD_PROJECT --format="value(projectNumber)")

cat > ~/.gemini/antigravity-cli/mcp_config.json << EOF
{
    "mcpServers": {
        "zoo-remote": {
            "serverUrl": "https://zoo-mcp-server-${PROJECT_NUMBER}.us-west1.run.app/mcp",
            "headers": {
                "Authorization": "Bearer ${ID_TOKEN}"
            }
        }
    }
}
EOF
```

Go back to your home folder (`cd ~`), start `agy`, and type `/find lions`. Antigravity CLI turns each MCP prompt into a slash command. Expected answer:

```text
Lions can be found in The Big Cat Plains on the Savannah Heights.
```

![/find lions with the default model](images/09-find-default.png)

Now exit and try a faster model with low effort:

```bash
agy --model=gemini-3.5-flash --effort=low
```

Run `/find lions` again and compare how long each answer takes. A request that only calls one tool and formats the result doesn't need deep reasoning.

![/find lions with gemini-3.5-flash](images/10-find-flash.png)

---

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `'zoo-remote' requires authentication but no OAuth configuration found` | The ID token expired | `/exit`, set your project again, then rerun the `export` and `cat > mcp_config.json` commands from Step 7 |
| `/mcp` shows `zoo-remote - Disconnected` | Permission or token problem | Rerun the `run.invoker` binding from Step 5, refresh the token, rewrite the config. Redeploy if it still fails |
| `Unknown command: /find lions` | The prompt wasn't picked up | Run `/mcp`. If it shows Disconnected, follow the row above |
| `403 Forbidden` with a fresh token | Your account is missing `roles/run.invoker` | Rerun the binding from Step 5 |
| `WARNING` after `gcloud config set project` | Wrong project ID | Press `n`, check with `gcloud projects list`, try again |
| Variables like `$PROJECT_NUMBER` are empty | You opened a new terminal tab | Rerun the `export` lines from Steps 2 and 5 |

## Before you go to production

- Bind `roles/run.invoker` on the service, not the whole project.
- Let agents call your server as service accounts. Personal ID tokens expire in about an hour.
- Grant `mcp-server-sa` only what your tools actually need.
- Keep database passwords and API keys in Secret Manager.
- Write structured logs and alert on tool errors.
- Deploy in a region close to your users.

## Clean up

Cloud Run doesn't charge while idle, but the container image in Artifact Registry still costs storage. Delete the project when you're done:

```bash
gcloud projects delete $GOOGLE_CLOUD_PROJECT
rm -rf ~/mcp-on-cloudrun
```

## Keep going

Next lab in the series: [Use an MCP Server on Cloud Run with an ADK Agent](https://codelabs.developers.google.com/codelabs/cloud-run/use-mcp-server-on-cloud-run-with-an-adk-agent).

## Credits

Based on the Google Codelab [How to deploy a secure MCP server on Cloud Run](https://codelabs.developers.google.com/codelabs/cloud-run/how-to-deploy-a-secure-mcp-server-on-cloud-run). Code samples are licensed under the Apache License 2.0.

Workshop by [@arasopraza](https://github.com/arasopraza), DevFest Cloud Jakarta 2026.
