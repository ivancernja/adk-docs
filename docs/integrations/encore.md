---
catalog_title: Encore
catalog_description: Run an ADK Go agent as an HTTP service locally and in your Google Cloud project
catalog_icon: /integrations/assets/encore.png
catalog_tags: ["data"]
---

# Encore integration for ADK

<div class="language-support-tag">
  <span class="lst-supported">Supported in ADK</span><span class="lst-go">Go</span>
</div>

Use the [Encore Cloud SDK v2](https://encore.dev/docs/go/primitives/services)
to serve an ADK Go agent with Go's `net/http` package. ADK runs the agent.
Encore starts the service locally, routes HTTP requests through a gateway,
and supplies the model API key at runtime.

![Encore provisions Google Cloud resources for the services and infrastructure your application declares](assets/encore-diagram.png)

## Use cases

- Add a chat route to a Go service while keeping its router and middleware.
- Run an agent on your machine and test it with HTTP requests before
  connecting a cloud account.
- Deploy the service alongside your existing infrastructure. For persistent
  conversations, you can use your existing session store or provision
  [PostgreSQL with Encore](https://encore.dev/docs/go/primitives/databases).

## Prerequisites

- Go 1.27.4 or later for the SDK versions in this example
- The [Encore CLI](https://encore.dev/docs/installation)
- A [Gemini API key](https://aistudio.google.com/app/apikey)
- Git, `curl` and `openssl`

The HTTP service runs locally. Each authorized chat request sends the
prompt to the Gemini API and may incur charges.

## Installation

Start a new Go module. If you have a Go application, start in its module
directory and skip this first block.

```bash
mkdir adk-encore && cd adk-encore
go mod init example.com/adk-encore
```

Install the two SDKs. Skip `encore app init` if your app already has an
`encore.app.json` file.

```bash
go get google.golang.org/adk/v2@v2.11.0 sdk.encore.dev/v2@v2.0.6
encore app init
```

## Use with agent

### 1. Route requests to the agent

Create these two files next to `go.mod`. The `api` gateway forwards only
`/chat` to the `assistant` service. If your app already has a gateway and
service, merge the route into the existing `expose` list and use your
gateway's name.

```json title="encore.gateway.json"
{
  "name": "api"
}
```

```json title="encore.service.json"
{
  "name": "assistant",
  "lang": "go",
  "api": {
    "specs": [{ "name": "assistant", "type": "http", "prefix": "/" }],
    "expose": [{ "gateway": "api", "path": "/chat" }]
  }
}
```

### 2. Serve one agent turn per request

Save the following code as `main.go`. The handler accepts plain text and
checks a bearer token before calling Gemini. `runner.NewInMemory` creates
a fresh session store for each request, so prompts from different requests
don't share history.

For an existing `http.Handler`, register the chat route on your router and
pass the router to `encore.Run` in place of `http.ListenAndServe`. You can
reuse your existing ADK agent in `runTurn`.

```go title="main.go"
package main

import (
	"context"
	"crypto/subtle"
	"errors"
	"io"
	"log"
	"net/http"
	"strings"

	"google.golang.org/adk/v2/agent"
	"google.golang.org/adk/v2/agent/llmagent"
	"google.golang.org/adk/v2/model/gemini"
	"google.golang.org/adk/v2/runner"
	"google.golang.org/genai"
	encore "sdk.encore.dev/v2"
	"sdk.encore.dev/v2/secrets"
)

var (
	googleAPIKey = secrets.New[string]("GoogleAPIKey")
	chatToken    = secrets.New[string]("ChatToken")
)

func main() {
	if googleAPIKey.Value() == "" || chatToken.Value() == "" {
		log.Fatal("Set GoogleAPIKey and ChatToken before starting the service")
	}
	model, err := gemini.NewModel(context.Background(), "gemini-flash-latest", &genai.ClientConfig{
		APIKey:  googleAPIKey.Value(),
		Backend: genai.BackendGeminiAPI,
	})
	if err != nil {
		log.Fatal(err)
	}
	root, err := llmagent.New(llmagent.Config{
		Name:        "assistant",
		Model:       model,
		Instruction: "Answer in one sentence.",
	})
	if err != nil {
		log.Fatal(err)
	}

	mux := http.NewServeMux()
	mux.HandleFunc("POST /chat", chatHandler(chatToken.Value(), func(ctx context.Context, prompt string) (string, error) {
		return runTurn(ctx, root, prompt)
	}))
	if err := encore.Run(mux); err != nil {
		log.Fatal(err)
	}
}

func runTurn(ctx context.Context, root agent.Agent, prompt string) (string, error) {
	// Each request gets its own session store.
	r, err := runner.NewInMemory("assistant", root)
	if err != nil {
		return "", err
	}
	msg := genai.NewContentFromText(prompt, genai.RoleUser)
	var reply strings.Builder
	for event, err := range r.Run(ctx, "demo", "turn", msg, agent.RunConfig{}) {
		if err != nil {
			return "", err
		}
		if event.ErrorCode != "" {
			return "", errors.New("agent returned an error")
		}
		if !event.IsFinalResponse() || event.Content == nil {
			continue
		}
		for _, part := range event.Content.Parts {
			if part != nil && !part.Thought {
				reply.WriteString(part.Text)
			}
		}
	}
	if reply.Len() == 0 {
		return "", errors.New("agent returned no text")
	}
	return reply.String(), nil
}

func chatHandler(token string, reply func(context.Context, string) (string, error)) http.HandlerFunc {
	return func(w http.ResponseWriter, req *http.Request) {
		got := req.Header.Get("Authorization")
		if subtle.ConstantTimeCompare([]byte(got), []byte("Bearer "+token)) != 1 {
			http.Error(w, "Unauthorized", http.StatusUnauthorized)
			return
		}
		body, err := io.ReadAll(http.MaxBytesReader(w, req.Body, 4096))
		if err != nil || strings.TrimSpace(string(body)) == "" {
			http.Error(w, "Send 1 to 4096 bytes of text", http.StatusBadRequest)
			return
		}
		answer, err := reply(req.Context(), string(body))
		if err != nil {
			http.Error(w, "Agent request failed", http.StatusBadGateway)
			return
		}
		w.Header().Set("Content-Type", "text/plain; charset=utf-8")
		io.WriteString(w, answer)
	}
}
```

### 3. Set local secrets and start the service

Run these commands in the project directory. When prompted, paste your
Gemini API key. The second secret is a separate, randomly generated token
that protects the chat route. If you renamed the service, replace
`assistant` in both secret names with your service name.

```bash
go mod tidy
encore secret set assistant.GoogleAPIKey
CHAT_TOKEN=$(openssl rand -hex 32)
printf %s "$CHAT_TOKEN" | encore secret set assistant.ChatToken
```

Keep this terminal open for the test requests. Encore stores the local
values in `secrets.user.toml`. Make sure `git check-ignore secrets.user.toml`
prints the filename. If it does not, add `secrets.user.toml` to `.gitignore`
before committing.

In another terminal, start the service from the same directory.

```bash
encore run
```

### 4. Test the agent

Return to the first terminal. The first request should return `401` without
calling the model. The second should return `200` and a text response.
Use the port printed by `encore run` if it differs from `4000`.

```bash
curl -i http://api.localhost:4000/chat --data-raw 'Hello'

curl -i http://api.localhost:4000/chat \
  -H "Authorization: Bearer $CHAT_TOKEN" \
  -H 'Content-Type: text/plain' \
  --data-raw 'What is the capital of Sweden?'
```

If the second request returns `401`, check that `CHAT_TOKEN` is set in the
shell running `curl`. A `400` indicates an empty or oversized request. For
a `502`, check the Gemini key, model availability and quota.

## Deploy

To deploy to your own [Google Cloud project](https://encore.dev/docs/platform/deploy/gcp),
you need [Encore Pro or Enterprise](https://encore.dev/pricing). Google
Cloud bills separately for the resources you create. The HTTP service
runs on Cloud Run. This example keeps session state in memory and
doesn't provision a database.

Sign in and link the app from the repository root. Skip the link command
if your app is already linked. The default setup adds an `encore` Git remote.

```bash
encore auth login
encore platform link
```

In the [dashboard](https://app.encore.dev), connect Google Cloud and create
an environment named `gcp-test` with **Manual deployment** and **Cloud Run**.
For [AWS](https://encore.dev/docs/platform/deploy/aws), choose an ECS
environment and substitute its name below.

Set the environment's [secrets](https://encore.dev/docs/go/primitives/secrets).
Enter the Gemini key at the prompt. Generate a fresh token for this
deployment and keep it available for the test.

```bash
encore secret set --env gcp-test assistant.GoogleAPIKey
CHAT_TOKEN=$(openssl rand -hex 32)
printf %s "$CHAT_TOKEN" | encore secret set --env gcp-test assistant.ChatToken
```

For the new module, commit the files below. For an existing app, adjust the
file list and check the branch's deployment triggers. Push the commit
before deploying it. Use the connected repository's remote if you linked
through GitHub.

```bash
git add .gitignore go.mod go.sum main.go encore.app.json encore.gateway.json encore.service.json
git diff --cached --stat
git commit -m "Serve an ADK Go agent through Encore"
git push encore HEAD:refs/heads/adk-test
encore deploy new --env gcp-test --commit HEAD --wait
encore env list
```

Repeat the two requests from step 4, replacing `http://api.localhost:4000`
with the `api` gateway URL for `gcp-test`. Expect `401` without the new token
and `200` with it. Treat the gateway as publicly reachable.

The example uses a single shared token. Before serving multiple users,
[authenticate each caller](https://encore.dev/docs/authentication) and
use their verified identity when selecting an ADK session. For multi-turn
conversations across requests or replicas, use `runner.New` with a
persistent session service.

## Additional resources

- [ADK Go quickstart](/get-started/go/)
- [ADK sessions](/sessions/session/)
- [Encore Go services](https://encore.dev/docs/go/primitives/services)
- [Encore on GitHub](https://github.com/encoredev/encore)
