# Authentication

The Google Ads server reads your credentials from `~/google-ads.yaml`, the standard file for Google's own client libraries. The Ad Creative server needs Cloudinary keys. Nothing is stored in the plugin.

Claude Code does not load a `.env` file for plugins, so copying `.env.example` to `.env` has no effect.

## Google Ads: what you need

| Key | Where to get it |
|---|---|
| `developer_token` | [Google Ads → Admin → API Center](https://ads.google.com/aw/apicenter). Requires a manager (MCC) account. |
| `client_id` | [Google Cloud Console → Credentials](https://console.cloud.google.com/apis/credentials). Create an OAuth client ID of type **Desktop app**. Enable the Google Ads API in the same project. |
| `client_secret` | Shown with the client ID. |
| `refresh_token` | See below. |
| `login_customer_id` | Your manager account ID, 10 digits, no dashes. |

## Get a refresh token

Use Google's own helper script. In Google Cloud Console, download your OAuth client as `client_secret.json`, then:

```bash
pip install google-ads google-auth-oauthlib
curl -O https://raw.githubusercontent.com/googleads/google-ads-python/main/examples/authentication/generate_user_credentials.py
python generate_user_credentials.py --client_secrets_path=client_secret.json
```

Open the link it prints, sign in with a Google account that can see your Google Ads accounts, and copy the refresh token it shows.

## Create the file

Save this as `google-ads.yaml` in your home folder:

```yaml
developer_token: "..."
client_id: "..."
client_secret: "..."
refresh_token: "..."
login_customer_id: "1234567890"
use_proto_plus: True
```

Then make it readable only by you, and restart Claude Code:

```bash
chmod 600 ~/google-ads.yaml
```

If the file is somewhere else, export `GOOGLE_ADS_CREDENTIALS=/path/to/google-ads.yaml` in your shell profile.

### Using environment variables instead

You can export `GOOGLE_ADS_DEVELOPER_TOKEN`, `GOOGLE_ADS_CLIENT_ID`, `GOOGLE_ADS_CLIENT_SECRET`, `GOOGLE_ADS_REFRESH_TOKEN` and `GOOGLE_ADS_LOGIN_CUSTOMER_ID` in your shell profile. This needs `googleadsagent-mcp` 0.2.1 or later; version 0.2.0 reads only the file.

## Cloudinary setup (optional, for ad-creative MCP)

1. Sign up free at [cloudinary.com](https://cloudinary.com).
2. Go to **Dashboard** → copy `Cloud name`, `API Key`, `API Secret`.
3. Set:

```
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

If Cloudinary isn't set, the `ad-creative` MCP server starts in degraded mode (validation only, no resize/optimize).

## Where to put the Cloudinary keys

Export them in `~/.zshrc` or `~/.bashrc`, then restart your terminal and Claude Code:

```bash
export CLOUDINARY_CLOUD_NAME=...
export CLOUDINARY_API_KEY=...
export CLOUDINARY_API_SECRET=...
```

## Verifying

```shell
/googleadsagent:status
```

It lists the accounts your sign-in can reach.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `No credentials found` | `~/google-ads.yaml` is missing or Claude Code wasn't restarted | Create the file, restart Claude Code |
| `invalid_grant` from refresh token | Token expired (rare) or revoked | Re-run the OAuth flow |
| `customer is not in approved status` | MCC isn't approved yet | Apply for production access in API Center |
| `User has no access to customer XXX` | Wrong `login_customer_id` | Use the MCC ID, not the sub-account ID |
| `uvx: command not found` | Missing `uv` | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| `node: command not found` | Missing Node | Install Node 18+ |

## Security notes

- Never commit `google-ads.yaml` or `client_secret.json`.
- `developer_token`, `client_secret`, and `refresh_token` are equivalent to your account password — treat them as such.
- Buddy and the sub-agents won't echo these values back to chat. If you ever see them in a response, [report it](https://github.com/itallstartedwithaidea/claude-googleadsagent/security/advisories/new).
