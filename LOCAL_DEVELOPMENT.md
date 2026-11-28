# Run DataLens locally with the frontend

Use Windows PowerShell, Docker Desktop with the Linux engine, Python 3.12, and the Node.js version required by `datalens-web`. Use local test accounts and fresh local credentials. Each service has its own checkout and environment.

| Component | Local address |
| --- | --- |
| Frontend | `http://localhost:5173` |
| Agent API | `http://localhost:8000` |
| Keycloak | `http://localhost:8081` |
| Keycloak realm issuer | `http://localhost:8081/realms/datalens` |
| Mailpit | `http://localhost:8025` |
| RabbitMQ | `127.0.0.1:5672`, vhost `identity` |
| Agent PostgreSQL | `127.0.0.1:54329` |
| Identity PostgreSQL | Internal by default. Projection setup exposes it on loopback port `55432`. |

Keep the frontend URL exactly `http://localhost:5173`. Switching to `127.0.0.1` or another port changes the browser origin and requires matching Keycloak and agent configuration.

Steps 1–4 cover sign-in and the Bearer API. Add step 5 to test live profile updates and revocation through RabbitMQ.

## 1. Get the repositories

Use four sibling folders. Skip clones for repositories you already have.

```powershell
git clone https://github.com/Agent-Tool-Use-Guardrail-Monitor-ATGM/datalens-agent.git
git clone https://github.com/Agent-Tool-Use-Guardrail-Monitor-ATGM/datalens-identity.git
git clone https://github.com/Agent-Tool-Use-Guardrail-Monitor-ATGM/datalens-messaging.git
git clone https://github.com/Agent-Tool-Use-Guardrail-Monitor-ATGM/datalens-web.git
```

Use an agent checkout containing the ATGM integration overlay. For the frontend, use the branch with your PKCE and Bearer implementation. The preview branch can render mock screens before that integration is ready.

## 2. Start Keycloak and Mailpit

Run from `datalens-identity`. Create the virtual environment and generate the local database configuration on first setup. Keep an existing `.env.postgres`.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (!(Test-Path .env.postgres)) { .\.venv\Scripts\python.exe tools/init_local_database.py }
docker compose --env-file .env.postgres -f compose.yaml -f compose.runtime.yaml up -d --build --wait --wait-timeout 180
```

For first-time administrator and realm setup, run the bootstrap once. Choose a local administrator password of at least 16 characters. The next three commands prompt for that password.

```powershell
.\.venv\Scripts\python.exe tools/bootstrap_identity.py --admin local-admin
.\.venv\Scripts\python.exe tools/configure_oidc.py --admin local-admin
.\.venv\Scripts\python.exe tools/configure_email.py --admin local-admin
.\.venv\Scripts\python.exe tools/configure_frontend.py --admin local-admin --frontend-origin http://localhost:5173
```

The OIDC setup creates the `agent-api` audience and application roles. Frontend setup registers public client `agent-web`, callback `http://localhost:5173/auth/callback`, and logout redirect `http://localhost:5173/`.

Open [Keycloak Admin Console](http://localhost:8081/admin/) and select realm `datalens`. Create an enabled test user with a unique local email address. Assign the `user` client role under `agent-api`. Send an execute-actions invitation for **Verify Email** and **Update Password**. Open it in [Mailpit](http://localhost:8025), complete activation, and confirm the email is verified. Use a separate browser window or profile for admin actions if needed.

### Local test accounts

| Account | How to set it up |
| --- | --- |
| `local-admin` | Keycloak platform administrator. Use the password you chose during bootstrap. Sign in to the Admin Console in the `master` realm, then select `datalens` to manage application accounts. |
| `web-user` and `web-other` | Two enabled application accounts. Assign each `agent-api:user` and activate each through Mailpit. Use separate browser profiles for ownership checks. |
| `web-roleless` | Activate by email and leave the account without an `agent-api` role. Use it to test access denial after sign-in. |
| `web-pending` | Assign `agent-api:user` and leave **Verify Email** and **Update Password** pending until testing activation. |
| `web-app-admin` | Optional application admin. Activate it and assign `agent-api:admin`. The API should return both `admin` and `user`. This application role grants no Keycloak platform administration. |

Use distinct local addresses such as `web-user@example.test`. Choose the application passwords during activation. Mailpit captures messages locally. Share neither passwords nor activation links with the test record.

## 3. Start the agent database and API

Run from `datalens-agent`.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install --no-deps --editable .
if (!(Test-Path .env.postgres)) { Copy-Item .env.postgres.example .env.postgres }
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

Set a local password in `.env.postgres` under `AGENT_POSTGRES_PASSWORD`. Update the existing `DATABASE_URL` in `.env` with that password, URL-encoded if it contains special characters. Set these keys in the same `.env`, keeping one entry per key:

```dotenv
APP_ENV=development
DATABASE_URL=postgresql+psycopg://agent_local:YOUR_ENCODED_PASSWORD@127.0.0.1:54329/agent_db
AUTH_HTTP_MODE=bearer
OIDC_ISSUER=http://localhost:8081/realms/datalens
OIDC_AUDIENCE=agent-api
OIDC_AUTHORIZED_PARTIES='["agent-web"]'
AUTH_CORS_ORIGINS='["http://localhost:5173"]'
```

Auth, dataset and history checks need no model API key or background agent worker. The statistics run checks below need both. Run the migration before starting the API.

```powershell
docker compose --env-file .env.postgres up -d --wait
.\.venv\Scripts\python.exe -m statistics_agent.persistence.migrate upgrade --env-file .env
.\.venv\Scripts\python.exe -m statistics_agent.persistence.migrate check --env-file .env
.\.venv\Scripts\python.exe -m uvicorn statistics_agent.app:create_app --factory --loop statistics_agent.core.event_loop:create_event_loop --env-file .env --host 127.0.0.1 --port 8000 --no-access-log
```

Keep this terminal open. From a second terminal:

```powershell
Invoke-RestMethod http://localhost:8000/health/ready
curl.exe -i http://localhost:8000/auth/me
curl.exe -i -X OPTIONS http://localhost:8000/auth/me -H "Origin: http://localhost:5173" -H "Access-Control-Request-Method: GET" -H "Access-Control-Request-Headers: Authorization"
```

Expect `ready`, a `401 login_required` with a Bearer challenge, and a successful preflight with the exact frontend origin.

## 4. Start the frontend and test sign-in

Run from `datalens-web`. Install dependencies and use the variable names wired by your frontend branch. Set the API base to `http://localhost:8000`, issuer to `http://localhost:8081/realms/datalens`, and public client to `agent-web`. Set `VITE_USE_MOCK_DATA=false` for real integration.

```powershell
npm ci
npm run dev -- --host localhost --port 5173 --strictPort
```

Open `http://localhost:5173/`. Sign in with the activated account. In browser DevTools, check that `GET /auth/me` reaches the agent origin with a Bearer header and returns 200. A `synchronizing` profile is expected until projection runs. Check refresh, sign-out, and an account without the agent role. Record request IDs and statuses. Keep tokens, credentials and invitation links out of screenshots or logs.

### Exercise the statistics workspace

Use the same agent checkout as in step 3. See the [workspace API guide](docs/workspace-api.md) for the routes and payloads. To test real statistics, set your own server-side `SERVICE_MODEL_API_KEY` in the agent's ignored `.env` and restart the API. Configure the worker's [local auth files](docs/auth-configuration.md) and start it from the agent repo:

```powershell
.\.venv\Scripts\python.exe -m statistics_agent.worker --env-file .env
```

1. Upload a CSV with header `price` and values `2`, `4`, `6` on separate lines. Check the preview, create a conversation and attach the dataset.
2. Ask for the mean price. Expect a queued run, then a finished result with mean `4`. Reload and confirm history and results remain available.
3. Upload and attach another CSV with the same header and values `10`, `20`, `30`. Ask for each dataset's mean separately. Check that the results identify their source datasets and show `4` and `20`.
4. Ask a question that needs clarification. Check that the current run finishes with `needs_input` and a reply starts a new run. If a run returns `incomplete`, show any verified results with that status.
5. Use a second activated user and check that opening the first user's dataset, conversation, run or result returns 404. Delete the original dataset as its owner and verify its preview and numerical artifact return 404 while conversation history remains.

## 5. Run RabbitMQ and test real profile projection and revocation

Run these steps to test Keycloak events through the publisher and consumer. The standard local Keycloak image serves sign-in. This local override builds the repository's outbox-enabled image and exposes identity PostgreSQL only on loopback. Use it on the local development database you created above.

### Start the broker

Run from `datalens-messaging`.

```powershell
py -3.12 prepare.py
docker compose up -d --wait
docker compose exec rabbitmq rabbitmqctl list_queues -p identity name messages_ready messages_unacknowledged
```

The broker generates separate passwords in `secrets/identity-publisher.password` and `secrets/agent-identity-consumer.password`.

### Enable the local identity outbox

Run from `datalens-identity`. Create the ignored file `.env.projection.compose.yaml` with these contents:

```yaml
services:
  identity-postgres:
    ports:
      - "127.0.0.1:55432:5432"
  identity-keycloak:
    build:
      dockerfile: docker/keycloak/Dockerfile.outbox-test
```

```powershell
$identityCompose = @('--env-file', '.env.postgres', '-f', 'compose.yaml', '-f', 'compose.runtime.yaml', '-f', '.env.projection.compose.yaml')
docker compose @identityCompose up -d --build --wait --wait-timeout 240
```

After Keycloak is healthy, open **Realm settings**, then **Events** in the `datalens` realm. Add listener `identity-outbox-proof` alongside the existing listeners and save. The listener records new or changed accounts and session actions. To project an account created earlier, edit a display field after enabling the listener.

Create the publisher role once in local identity PostgreSQL. The first password prompt uses `IDENTITY_DB_BOOTSTRAP_PASSWORD` from the ignored identity `.env.postgres`. The PostgreSQL `\password` command prompts for a separate publisher password.

```powershell
docker compose @identityCompose exec identity-postgres psql -h 127.0.0.1 -U identity_bootstrap -d identity_db -W
```

```sql
CREATE ROLE identity_publisher LOGIN;
\password identity_publisher
\q
```

Grant the existing outbox permissions as the identity schema owner:

```powershell
Get-Content -Raw tools/grant_publisher.sql | docker compose @identityCompose exec -T identity-postgres sh -c 'PGPASSWORD=$IDENTITY_DB_PASSWORD exec psql -X -h 127.0.0.1 -U $IDENTITY_DB_USER -d $POSTGRES_DB -f -'
```

### Start the two background processes

In a terminal in `datalens-identity`, use the dedicated publisher database password when prompted. These settings stay in this shell.

```powershell
$publisherLogin = Get-Credential -UserName identity_publisher -Message 'Local identity publisher PostgreSQL password'
$publisherDbPassword = [Uri]::EscapeDataString($publisherLogin.GetNetworkCredential().Password)
$publisherBrokerPassword = (Get-Content -Raw ..\datalens-messaging\secrets\identity-publisher.password).Trim()
$env:IDENTITY_PUBLISHER_DB_DSN = "postgresql://identity_publisher:${publisherDbPassword}@127.0.0.1:55432/identity_db"
$env:IDENTITY_PUBLISHER_AMQP_URL = "amqp://identity-publisher:${publisherBrokerPassword}@127.0.0.1:5672/identity"
$env:IDENTITY_PUBLISHER_ISSUER = 'http://localhost:8081/realms/datalens'
.\.venv\Scripts\python.exe tools/identity_publisher.py
```

In another terminal in `datalens-agent`, use the separate consumer password:

```powershell
$consumerBrokerPassword = (Get-Content -Raw ..\datalens-messaging\secrets\agent-identity-consumer.password).Trim()
$env:IDENTITY_CONSUMER_AMQP_URL = "amqp://agent-identity-consumer:${consumerBrokerPassword}@127.0.0.1:5672/identity"
.\.venv\Scripts\python.exe -m statistics_agent.identity_consumer --env-file .env
```

### Verify the end-to-end path

1. Change the test user's display name in Keycloak. Refresh the frontend profile with the same access token. Expect `ready` and the updated display value from the projected event.
2. Sign in again, then use **Sign out all sessions** for that user in Keycloak Admin Console. After the event is consumed, call the agent with the existing access token. Expect 401. If the frontend automatically refreshes, inspect the original request status in DevTools and confirm the revoked Keycloak session also cannot refresh.
3. If the profile stays `synchronizing`, confirm the listener is enabled, the publisher and consumer are still running, and the issuer exactly matches. Check queue depth with the broker command above. A rising dead-letter count points to invalid deliveries. Keep event payloads private.

RabbitMQ carries identity events in this walkthrough. Kafka telemetry and the statistics worker are separate from the frontend auth and profile flow.

## Manual acceptance checklist

| Check | Expected result |
| --- | --- |
| Readiness and browser origin | `/health/ready` returns ready. The registered origin passes preflight. A different origin, such as `http://127.0.0.1:5173`, is denied. |
| Invitation and email | Before activation, `web-pending` must complete the required actions. In Mailpit, verify the intended recipient and local Keycloak link. Complete email verification and set the password. Confirm **Email verified** and cleared actions in the Admin Console, then sign in successfully. Default invitation lifespan is 24 hours. Confirm an expired or consumed invitation cannot change credentials again. |
| Login and profile | The browser returns through `/auth/callback`. `GET /auth/me` returns 200 for an activated user. The profile is `synchronizing` until the identity projection arrives. Check that access and refresh tokens stay out of persistent browser storage. |
| Refresh and sign-out | After access-token expiry, the frontend uses Keycloak to refresh and retries the agent request once. Failed refresh returns to signed-out state. Sign-out clears profile and workspace data from the UI. |
| Role denial | Sign in as `web-roleless`. The API returns 403 and the frontend shows access denied without starting a refresh loop. |
| Workspace and ownership | Complete the statistics checks in step 4. Verify a second user gets 404 for the first user's resource IDs. Confirm dataset deletion removes the preview and artifact while chat history remains. |
| Profile update and session revocation | With step 5 running, a display-name change appears after projection. Admin sign-out-all causes the previous access token to receive 401 after the event is applied. If event delivery is interrupted, JWT expiry provides the fallback within 300 seconds. |
| Account Console | Check the frontend opens the realm's Account Console. With step 5 running, change the password while a second browser profile is signed in to the same account. Verify the old password fails and the other session loses access after the security event is applied. Sign in again with the new password. |

Record the frontend and agent revisions, local origin, account alias, expected and observed behavior, HTTP status, and request ID. Keep credentials, token values and invitation links out of logs and screenshots.

## Stop the local stack

Stop the frontend, API, worker, publisher, and consumer with Ctrl+C in their terminals. Close the secret-bearing shells. Then run these commands in the corresponding repos:

- **Agent:** `docker compose --env-file .env.postgres down`
- **Identity:** `docker compose --env-file .env.postgres -f compose.yaml -f compose.runtime.yaml down`. If you used the projection override, include it as the final `-f` argument.
- **Messaging:** `docker compose down`

Plain `down` preserves the named volumes and local data.
# Local public signup test

The local signup test uses the `datalens` realm with user registration and email
verification enabled. Add the `agent-api:user` client role to the realm's
default roles. Sign in from DataLens Web and use Keycloak's Register link. Use
an `@example.test` address and open the verification email in Mailpit at
`http://localhost:8025`.

For a 30-minute access token, set the Keycloak realm access-token lifespan to
30 minutes and set `OIDC_ACCESS_TOKEN_MAX_SECONDS=1800` in the agent's local
`.env`. Recreate the agent API and sign in again to get a new token.
