<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Azure&nbsp;Entra ID Authentication&nbsp;Guide</h1>
<h3>Securing a VS&nbsp;Code Extension → FastAPI API with Scopes &amp; Roles</h3>
<hr>
<h2>📑&nbsp;Table&nbsp;of&nbsp;Contents</h2>
<ol>
<li>
<p><a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#architecture-overview">Architecture Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#prerequisites">Prerequisites</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step-by-step-implementation">Step‑by‑Step Implementation</a><br>
&nbsp;&nbsp;&nbsp;3.1&nbsp;<a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9131-create-app-registrations">Create App Registrations</a><br>
&nbsp;&nbsp;&nbsp;3.2&nbsp;<a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9132-expose-api--custom-scopes">Expose API &amp; Custom Scopes</a><br>
&nbsp;&nbsp;&nbsp;3.3&nbsp;<a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9133-define-app-roles">Define App Roles</a><br>
&nbsp;&nbsp;&nbsp;3.4&nbsp;<a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9134-grant-permissions--admin-consent">Grant Permissions &amp; Consent</a><br>
&nbsp;&nbsp;&nbsp;3.5&nbsp;<a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9135-vs-code-extension--acquire-tokens">VS&nbsp;Code Extension&nbsp;– Acquire Tokens</a><br>
&nbsp;&nbsp;&nbsp;3.6&nbsp;<a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9136-fastapi--token-validation">FastAPI&nbsp;– Token Validation</a><br>
&nbsp;&nbsp;&nbsp;3.7&nbsp;<a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9137-enforce-scopes--roles">Enforce Scopes &amp; Roles</a><br>
&nbsp;&nbsp;&nbsp;3.8&nbsp;<a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9138-test-the-endtoend-flow">Test the End‑to‑End Flow</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#security--production-check%E2%80%91list">Security &amp; Production Check‑list</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#troubleshooting">Troubleshooting</a></p>
</li>
</ol>
<hr>
<h2>Architecture&nbsp;Overview</h2>
<pre><code class="language-mermaid">flowchart TD
    A[VS&nbsp;Code&lt;br/&gt;Extension] -- 1.&nbsp;Login&nbsp;(PKCE) --&gt; B[Azure&nbsp;Entra&nbsp;ID]
    B -- 2.&nbsp;JWT&nbsp;Access&nbsp;Token --&gt; A
    A -- 3.&nbsp;API&nbsp;Call&lt;br/&gt;Bearer&nbsp;&amp;lt;token&amp;gt; --&gt; C[FastAPI&lt;br/&gt;Backend]
    C -- 4.&nbsp;Fetch&nbsp;JWKS --&gt; D[Azure&nbsp;Entra&nbsp;JWKS]
    C -- 5.&nbsp;JSON&nbsp;Response --&gt; A
</code></pre>
<blockquote>
<p><strong>Key Points</strong><br>
• Public client (extension) never holds a secret.<br>
• Backend validates <code inline="">aud</code>, <code inline="">iss</code>, signature, scopes, and roles.<br>
• JWKS is cached to minimise calls to Entra ID.</p>
</blockquote>
<hr>
<h2>Prerequisites</h2>

Requirement | Details
-- | --
Azure tenant | Global admin rights for one‑time consent grants.
Azure CLI or Azure Portal access | For app registration & role assignment.
Node ≥ 18 | VSIX build environment, MSAL Node.
Python ≥ 3.11 | FastAPI backend.
Packages | @azure/msal-node, fastapi, python‑jose[cryptography], uvicorn, requests.


<hr>
<blockquote>
<p>Document version&nbsp;1.0 • Generated&nbsp;2025‑05‑26 • Author:&nbsp;Platform&nbsp;Operations</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Azure Entra ID Authentication Guide

### Securing a VS Code Extension → FastAPI API with Scopes & Roles

---

## 📑 Table of Contents

1. [[Architecture Overview](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#architecture-overview)](#architecture-overview)
2. [[Prerequisites](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#prerequisites)](#prerequisites)
3. [[Step‑by‑Step Implementation](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step-by-step-implementation)](#step-by-step-implementation)
      3.1 [[Create App Registrations](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9131-create-app-registrations)](#step‑31-create-app-registrations)
      3.2 [[Expose API & Custom Scopes](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9132-expose-api--custom-scopes)](#step‑32-expose-api--custom-scopes)
      3.3 [[Define App Roles](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9133-define-app-roles)](#step‑33-define-app-roles)
      3.4 [[Grant Permissions & Consent](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9134-grant-permissions--admin-consent)](#step‑34-grant-permissions--admin-consent)
      3.5 [[VS Code Extension – Acquire Tokens](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9135-vs-code-extension--acquire-tokens)](#step‑35-vs-code-extension--acquire-tokens)
      3.6 [[FastAPI – Token Validation](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9136-fastapi--token-validation)](#step‑36-fastapi--token-validation)
      3.7 [[Enforce Scopes & Roles](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9137-enforce-scopes--roles)](#step‑37-enforce-scopes--roles)
      3.8 [[Test the End‑to‑End Flow](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#step%E2%80%9138-test-the-endtoend-flow)](#step‑38-test-the-endtoend-flow)
4. [[Security & Production Check‑list](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#security--production-check%E2%80%91list)](#security--production-check‑list)
5. [[Troubleshooting](https://chatgpt.com/c/68343812-6218-8012-b5d7-999357ff59d3#troubleshooting)](#troubleshooting)

---

## Architecture Overview

```mermaid
flowchart TD
    A[VS Code<br/>Extension] -- 1. Login (PKCE) --> B[Azure Entra ID]
    B -- 2. JWT Access Token --> A
    A -- 3. API Call<br/>Bearer &lt;token&gt; --> C[FastAPI<br/>Backend]
    C -- 4. Fetch JWKS --> D[Azure Entra JWKS]
    C -- 5. JSON Response --> A
```

> **Key Points**
> • Public client (extension) never holds a secret.
> • Backend validates `aud`, `iss`, signature, scopes, and roles.
> • JWKS is cached to minimise calls to Entra ID.

---

## Prerequisites

| Requirement                      | Details                                                                            |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| Azure tenant                     | Global admin rights for one‑time consent grants.                                   |
| Azure CLI or Azure Portal access | For app registration & role assignment.                                            |
| Node ≥ 18                        | VSIX build environment, MSAL Node.                                                 |
| Python ≥ 3.11                    | FastAPI backend.                                                                   |
| Packages                         | `@azure/msal-node`, `fastapi`, `python‑jose[cryptography]`, `uvicorn`, `requests`. |

---

## Step‑by‑Step Implementation

### <a id="step‑31-create-app-registrations"></a>3.1 Create App Registrations

1. **Backend API**
   *Azure Portal → Azure AD → App registrations → *New registration*.*

   * Type: *Web/API*
   * Name: **My‑API‑App**
   * Application ID URI: `api://<API‑APP‑ID>`
2. **VS Code Extension**

   * Type: *Public client / native*
   * Name: **My‑Extension‑App**
   * Redirect URI: `http://localhost` or `vscode://<publisher>.<extension‑id>`
   * Enable **Allow public client flows**.

### <a id="step‑32-expose-api--custom-scopes"></a>3.2 Expose API & Custom Scopes

Backend App → *Expose an API* → **+ Add Scope**

| Field                     | Example                          |
| ------------------------- | -------------------------------- |
| Scope name                | `read_data`                      |
| Display name              | Read project data                |
| Who can consent           | Admins + Users                   |
| Admin consent description | Allow the extension to read data |

> You will obtain the scope string: `api://<API‑APP‑ID>/read_data`.

### <a id="step‑33-define-app-roles"></a>3.3 Define App Roles

Backend App → *App roles* → **+ Create app role**

| Property             | Value                      |
| -------------------- | -------------------------- |
| Display name         | **Admin**                  |
| Allowed member types | Users/Groups               |
| Value (claim)        | `Admin`                    |
| Description          | Full administrative access |

Assign users/groups: **Enterprise applications → My‑API‑App → Users & groups → Add assignment**.

### <a id="step‑34-grant-permissions--admin-consent"></a>3.4 Grant Permissions & Admin Consent

VSIX App → **API permissions** → + Add → *My‑API‑App* → tick **read\_data** → *Add permission* → **Grant admin consent**.

### <a id="step‑35-vs-code-extension--acquire-tokens"></a>3.5 VS Code Extension – Acquire Tokens

```ts
import { PublicClientApplication } from "@azure/msal-node";

const pca = new PublicClientApplication({
  auth: {
    clientId: "<EXTENSION-APP-ID>",
    authority: "https://login.microsoftonline.com/<TENANT-ID>"
  }
});

export async function callApi(url: string) {
  const { accessToken } = await pca.acquireTokenInteractive({
    scopes: ["api://<API‑APP‑ID>/read_data"]
  });

  return fetch(url, {
    headers: { Authorization: `Bearer ${accessToken}` }
  });
}
```

*Token caching*: MSAL‑Node persists tokens in an in‑memory cache by default; use `CachePlugin` for secure storage.

### <a id="step‑36-fastapi--token-validation"></a>3.6 FastAPI – Token Validation

```python
from fastapi import FastAPI, Depends, HTTPException
from fastapi.security import HTTPBearer
from jose import jwt
import requests

TENANT = "<TENANT-ID>"
AUDIENCE = "<API-APP-ID>"
ISSUER = f"https://login.microsoftonline.com/{TENANT}/v2.0"
JWKS_URL = f"{ISSUER}/discovery/v2.0/keys"
JWKS = {k["kid"]: k for k in requests.get(JWKS_URL, timeout=5).json()["keys"]}

auth_scheme = HTTPBearer()


def verify_token(token: str):
    header = jwt.get_unverified_header(token)
    key = JWKS.get(header["kid"])
    if not key:
        raise HTTPException(401, "Invalid signing key")

    return jwt.decode(
        token,
        jwt.algorithms.RSAAlgorithm.from_jwk(key),
        audience=AUDIENCE,
        issuer=ISSUER,
    )

async def current_user(credentials=Depends(auth_scheme)):
    try:
        return verify_token(credentials.credentials)
    except Exception:
        raise HTTPException(401, "Token validation failed")
```

### <a id="step‑37-enforce-scopes--roles"></a>3.7 Enforce Scopes & Roles

```python
REQUIRED_SCOPE = "read_data"
ALLOWED_ROLES  = {"Admin", "DevOps"}


def authorize(payload: dict):
    # Scope
    scopes = payload.get("scp", "").split()
    if REQUIRED_SCOPE not in scopes:
        raise HTTPException(403, "Missing scope read_data")

    # Role
    roles = set(payload.get("roles", []))
    if roles.isdisjoint(ALLOWED_ROLES):
        raise HTTPException(403, "Missing role")

    return payload


@app.get("/secure")
async def secure_endpoint(user=Depends(current_user)):
    authorize(user)
    return {"user": user["preferred_username"], "status": "ok"}
```

### <a id="step‑38-test-the-endtoend-flow"></a>3.8 Test the End‑to‑End Flow

| 🔍 Test                                      | Expected result                            |
| -------------------------------------------- | ------------------------------------------ |
| Extension first run                          | Browser pops up Entra sign‑in page (PKCE). |
| Access `/secure` with valid user, right role | HTTP 200 JSON payload.                     |
| Access `/secure` with wrong role             | HTTP 403 “Missing role”.                   |
| Tamper with token “aud”                      | HTTP 401 “Token validation failed”.        |

---

## Security & Production Check‑list

* **HTTPS everywhere** (including local dev via `https://localhost`).
* **Cache JWKS** for 24 h; refresh on `kid` miss.
* **Use Azure Managed Identities** for server‑to‑server calls (Client Credentials flow).
* **Rotate app secrets / certificates** regularly (although public client has none).
* **Monitor sign‑ins & audit logs** in Entra ID.
* **Add WAF & rate‑limiting** in front of FastAPI when Internet exposed.
* **Run security linter** (bandit, semgrep) on extension & API code.

---

## Troubleshooting

| Symptom                                                     | Fix                                                                     |
| ----------------------------------------------------------- | ----------------------------------------------------------------------- |
| `AADSTS65001: The user or administrator has not consented.` | Grant (or re‑grant) admin consent for the scope.                        |
| `401 Invalid signing key`                                   | Your JWKS cache is stale; clear & refetch.                              |
| `403 Missing scope`                                         | Extension didn’t request the scope → check `scopes` array in MSAL call. |
| Token lacks `roles` claim                                   | User/group not assigned to the app role → verify assignment.            |

---

> Document version 1.0 • Generated 2025‑05‑26 • Author: Platform Operations