# Kelos for my-home

Post either command on its own line from the `gjkim42` account.

| Command | Where | Result |
| --- | --- | --- |
| `/kelos pick-up` | Open issue | Starts a persistent Codex session on `my-home-task-<issue number>`. |
| `/kelos review` | Conversation on an open pull request | Runs a Claude Code review and creates or updates the reviewer's findings comment. |

## Setup

Use a Kelos installation serving `kelos.dev/v1alpha2` with the webhook gateway
server enabled and a storage class that can provision a 10 GiB ReadWriteOnce
volume. Provide these Secrets in the namespace where the spawners will run.

| Secret | Required keys and access |
| --- | --- |
| `my-home-github` | A repository-scoped `GITHUB_TOKEN`, or GitHub App `appID`, `installationID`, and `privateKey`. Both workers use this identity. Grant contents and pull requests read/write and issues read access on `gjkim42/my-home`. |
| `my-home-webhook` | `webhook-secret` containing the signing secret for the GitHub webhook. |
| `kelos-credentials` | `CODEX_AUTH_JSON` for sessions and `CLAUDE_CODE_OAUTH_TOKEN` for reviews. |

Apply the manifests from the repository root, using the same namespace for both commands.

```sh
kubectl apply -n "$KELOS_NAMESPACE" -f kelos/
kubectl get webhookgateway my-home -n "$KELOS_NAMESPACE" -o jsonpath='{.status.path}{"\n"}'
```

In the GitHub repository's webhook settings, append the returned path to the
public HTTPS address of the Kelos webhook server. Choose `application/json`,
enter the same signing secret, and subscribe to **Issue comments**. GitHub
sends both issue and PR conversation comments through this event.
