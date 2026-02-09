# Veracode API Postman Collections

A comprehensive set of Postman collections covering **all Veracode REST APIs** with built-in HMAC-SHA-256 authentication.

Built for Solutions Architects, security engineers, and anyone integrating with the Veracode platform.

---

## Repository Structure

```
veracode-postman-collections/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
├── collections/                          # Postman Collection v2.1 files
│   ├── Veracode_Applications_API.postman_collection.json
│   ├── Veracode_Findings_API.postman_collection.json
│   ├── Veracode_Policy_API.postman_collection.json
│   ├── Veracode_Identity_API.postman_collection.json
│   ├── Veracode_Dynamic_Analysis_API.postman_collection.json
│   ├── Veracode_SCA_API.postman_collection.json
│   ├── Veracode_Pipeline_Scan_API.postman_collection.json
│   └── Veracode_Sandbox_Reporting_Misc_API.postman_collection.json
├── environments/                         # Postman Environment files
│   └── Veracode_Environment.postman_environment.json
└── docs/                                 # Additional documentation
    └── HMAC_AUTHENTICATION.md
```

---

## Quick Start

### 1. Generate Veracode API Credentials

If you don't already have credentials:

1. Log in to the [Veracode Platform](https://analysiscenter.veracode.com)
2. Navigate to your **user profile** (top-right menu)
3. Click **API Credentials**
4. Click **Generate API Credentials**
5. Copy your **API ID** and **API Key** (the key is only shown once)

Alternatively, your credentials are stored in `~/.veracode/credentials`:

```ini
[default]
veracode_api_key_id = YOUR_API_ID
veracode_api_key_secret = YOUR_API_KEY
```

### 2. Import into Postman

1. Open **Postman**
2. Click **Import** (top-left corner)
3. Drag and drop **all files** from the `collections/` folder
4. Repeat the import for the file in the `environments/` folder

> **Tip:** You can also import the entire `collections/` folder at once.

### 3. Configure the Environment

1. In Postman, click the **Environment** dropdown (top-right)
2. Select **Veracode API Environment**
3. Click the **eye icon** to view/edit variables
4. Set the following required values:

| Variable | Value | Notes |
|----------|-------|-------|
| `api_id` | Your Veracode API ID | Set type to **secret** |
| `api_key` | Your Veracode API Key | Set type to **secret** |
| `base_url` | `https://api.veracode.com` | See [Regional URLs](#regional-urls) |

5. Click **Save**

### 4. Send Your First Request

1. Open the **Veracode - Applications API** collection
2. Select **List Applications**
3. Ensure the environment is selected (top-right dropdown)
4. Click **Send**

The pre-request script handles HMAC authentication automatically -- no manual header configuration needed.

---

## Collections Overview

| Collection | Endpoints | Description |
|------------|:---------:|-------------|
| **Applications API** | 5 | CRUD operations for application profiles with filtering by name, tag, policy compliance, scan type, business unit |
| **Findings & Annotations API** | 11 | Retrieve SAST/DAST/SCA/MPT findings, static and dynamic flaw details, summary reports. Manage mitigations: comment, propose, approve, reject |
| **Policy API** | 5 | Create and manage security policies with finding rules and scan frequency rules |
| **Identity API** | 22 | Full user lifecycle, teams, business units, API credentials management, roles, permissions, principal info |
| **Dynamic Analysis API** | 9 | Web scans, API scans, API specification uploads (OpenAPI/HAR/Postman), scan configurations |
| **SCA API** | 11 | Software Composition Analysis: workspaces, projects, agents, issues, libraries, SBOM generation (CycloneDX & SPDX) |
| **Pipeline Scan API** | 6 | CI/CD pipeline scans: create, upload binary segments, start, poll status, get findings, cancel |
| **Sandbox, Reporting & Misc** | 21 | Development sandboxes (CRUD + promote), analytics reporting (findings/scans/audit), eLearning, DAST Essentials targets & profiles, healthcheck |

**Total: 90 endpoints** across all Veracode REST APIs.

---

## Authentication

All collections use **Veracode HMAC-SHA-256** authentication via a collection-level pre-request script. The script:

1. Reads `api_id` and `api_key` from your Postman environment
2. Computes a chained HMAC-SHA-256 signature per Veracode's specification
3. Adds the `Authorization` header automatically to every request

**Authorization header format:**
```
VERACODE-HMAC-SHA-256 id={api_id},ts={timestamp_ms},nonce={hex_nonce},sig={hex_signature}
```

No additional auth configuration is needed. See [`docs/HMAC_AUTHENTICATION.md`](docs/HMAC_AUTHENTICATION.md) for implementation details.

---

## Regional URLs

Veracode operates in three regions. Set `base_url` based on your account region:

| Region | Base URL |
|--------|----------|
| **Commercial (US)** | `https://api.veracode.com` |
| **European (EU)** | `https://api.veracode.eu` |
| **US Federal** | `https://api.veracode.us` |

> If you're unsure of your region, check the URL you use to log in to the Veracode Platform.

---

## Environment Variables Reference

The environment template includes these variables. Only `api_id`, `api_key`, and `base_url` are required. The rest are used as path parameters across collections -- set them as you work.

| Variable | Required | Description |
|----------|:--------:|-------------|
| `base_url` | Yes | API base URL for your region |
| `api_id` | Yes | Veracode API ID |
| `api_key` | Yes | Veracode API Key (secret) |
| `application_guid` | No | Application GUID for app-scoped requests |
| `sandbox_guid` | No | Sandbox GUID for sandbox-scoped requests |
| `policy_guid` | No | Policy GUID for policy operations |
| `user_id` | No | User ID for identity operations |
| `team_id` | No | Team ID for team operations |
| `workspace_guid` | No | SCA workspace GUID |
| `scan_id` | No | Scan ID for pipeline scan operations |
| `analysis_id` | No | Dynamic analysis ID |
| `finding_id` | No | Finding ID for finding-scoped requests |
| `report_id` | No | Report ID for retrieving generated reports |

---

## Tips for SAs

### Demo Workflow

A typical demo flow using these collections:

1. **Healthcheck** -- Verify connectivity and auth
2. **List Applications** -- Show the customer's app portfolio
3. **Get Findings** -- Pull findings for a specific app (filter by severity, scan type)
4. **Summary Report** -- Generate a high-level compliance report
5. **Annotations** -- Demonstrate the mitigation workflow (propose > approve)
6. **SCA Issues** -- Show third-party library vulnerabilities
7. **SBOM Generation** -- Export CycloneDX or SPDX for compliance

### Using Optional Query Parameters

Many GET requests include **disabled query parameters** that you can enable as needed. In Postman:

1. Open a request
2. Go to the **Params** tab
3. Check the box next to any disabled parameter to enable it
4. Fill in the value

### Setting Variables from Responses

After running a request that returns GUIDs, you can auto-set environment variables:

1. Go to the request's **Tests** tab
2. Add a script like:
```javascript
const response = pm.response.json();
if (response._embedded && response._embedded.applications) {
    const app = response._embedded.applications[0];
    pm.environment.set('application_guid', app.guid);
}
```

### Postman Flows

You can chain these collections in **Postman Flows** for automated testing:
- List apps → Get findings → Generate report
- Create sandbox → Run scan → Get results → Promote to policy

---

## Veracode API Documentation

| Resource | Link |
|----------|------|
| REST APIs Overview | https://docs.veracode.com/r/c_rest_intro |
| All Veracode APIs | https://docs.veracode.com/r/Veracode_APIs |
| REST APIs Quickstart | https://docs.veracode.com/r/REST_APIs_Quickstart |
| HMAC Signing Reference | https://docs.veracode.com/r/c_enabling_hmac |
| Region Domains | https://docs.veracode.com/r/Region_Domains_for_Veracode_APIs |
| SwaggerHub Specs | https://app.swaggerhub.com/organizations/Veracode |
| Official Postman Integration | https://github.com/veracode/veracode-postman |
| API Usage Guidelines | https://docs.veracode.com/r/c_API_usage_guidelines |

---

## Troubleshooting

### "401 Unauthorized" Response

- Verify `api_id` and `api_key` are set correctly in the environment
- Check that you selected the correct environment in Postman (top-right dropdown)
- Ensure your API credentials have not expired (credentials expire after 1 year)
- Confirm `base_url` matches your account region

### "403 Forbidden" Response

- Your API user may lack the required role/permission for the endpoint
- Check your user's roles in the Veracode Platform under Administration > Users

### Pre-request Script Errors

- If you see `CryptoJS is not defined`, update Postman to the latest version
- The HMAC script uses Postman's built-in CryptoJS library (available in all recent versions)

### Clock Skew

- The HMAC signature includes a timestamp. If your system clock is significantly off, requests will fail
- Ensure your system time is synced (NTP)

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding endpoints or updating collections.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

These collections are community-maintained and not officially supported by Veracode. Refer to the [official Veracode documentation](https://docs.veracode.com) for authoritative API specifications.
