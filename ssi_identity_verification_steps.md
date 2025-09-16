# SSI Identity Verification with Hyperledger Aries (Indy)

## 1. Prerequisites
- Docker installed and working.
- (Recommended) Add your user to the docker group to avoid using sudo with Docker commands:

  ```bash
  sudo usermod -aG docker $USER
  # Then log out and log back in, or restart your terminal session
  ```
- Python 3.8+ and `aries-cloudagent` Python package installed.
- (Optional) Postman or curl for API testing.

## 2. Use a Public Indy Test Ledger
Use Sovrin Staging Net or another public Indy testnet for development.
- Sovrin Staging Net Genesis URL:  
  https://raw.githubusercontent.com/sovrin-foundation/sovrin/stable/sovrin/pool_transactions_sandbox_genesis

## 3. Start Aries Cloud Agent Python (ACA-Py) Agents
You need at least two agents: Issuer and Verifier (Holder can be simulated).

Example command for Indy-compatible ACA-Py agent (replace `<AGENT_NAME>`, `<ADMIN_PORT>`, and endpoint as needed):

```bash
docker run -d --name <AGENT_NAME> \
  -e LEDGER_URL=https://raw.githubusercontent.com/sovrin-foundation/sovrin/stable/sovrin/pool_transactions_sandbox_genesis \
  -p <ADMIN_PORT>:8021 \
  bcgovimages/aries-cloudagent:py36-1.16-1_0.7.5 \
  start \
  --inbound-transport http 0.0.0.0 8020 \
  --outbound-transport http \
  --admin 0.0.0.0 8021 \
  --admin-insecure-mode \
  --genesis-url https://raw.githubusercontent.com/sovrin-foundation/sovrin/stable/sovrin/pool_transactions_sandbox_genesis \
  --wallet-type indy \
  --wallet-name <AGENT_NAME>_wallet \
  --wallet-key secret \
  --auto-provision \
  --auto-accept-invites \
  --auto-accept-requests \
  --log-level INFO \
  -e http://localhost:8020
```

**Note:** The `-e <endpoint>` argument is required for ACA-Py startup. It specifies the endpoint for DIDDocs and invitations. Replace `http://localhost:8020` with your agent's public endpoint if needed.

## Note on LTS Docker Images for ACA-Py

**Important:** The LTS ACA-Py images published to GHCR (e.g., `ghcr.io/openwallet-foundation/acapy-agent:py3.12-1.2-lts`) do **not** include Indy wallet/ledger support. If you need Indy support for SSI workflows, use the older image:

```bash
docker pull bcgovimages/aries-cloudagent:py36-1.16-1_0.7.5
```

Use the agent startup command above for Indy workflows. The LTS images are suitable for non-Indy workflows. For Indy, use the image above until official Indy support is restored in LTS releases.

## 4. Interact with the Agents
- Use the ACA-Py Admin API (default port 8021) to:
  - Create schemas and credential definitions (Issuer).
  - Issue credentials to a Holder.
  - Request proof from Holder (Verifier).
- You can use Python (`requests`), Postman, or curl to call the APIs.

## 5. Example Python Code to Interact with ACA-Py

```python
import requests

ADMIN_URL = "http://localhost:8021"

# Create a schema
schema = {
    "schema_name": "IDCard",
    "schema_version": "1.0",
    "attributes": ["name", "dob", "id_number"]
}
response = requests.post(f"{ADMIN_URL}/schemas", json=schema)
print(response.json())
```

## 6. Full SSI Flow
1. **Issuer**: Creates schema and credential definition.
2. **Issuer**: Issues credential to Holder.
3. **Holder**: Stores credential.
4. **Verifier**: Requests proof from Holder.
5. **Holder**: Presents proof.
6. **Verifier**: Verifies proof.

---

For more details, see the [Aries Cloud Agent Python documentation](https://github.com/hyperledger/aries-cloudagent-python).
