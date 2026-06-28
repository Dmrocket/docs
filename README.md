# DMRocket Mintlify Zoom documentation

## Changed documentation files

- `integrations/zoom-booking.mdx` — complete Zoom Booking documentation for customers, workspace administrators, DMRocket operators, and Zoom Marketplace review.

The page now covers:

- Connecting and removing Zoom
- Unique meeting creation, rescheduling, and cancellation
- Exact non-admin Zoom scopes
- Data handling and deletion requests
- Correct OAuth callback and secure state flow
- Development credential and “Application not found” troubleshooting
- Why Zoom Local Test → Add App must not be used for the DMRocket end-to-end connection
- General App selection
- Access, Surface, Connect, Custom Form, Actions, and Triggers settings
- Railway variables and migration
- Marketplace listing URLs and copy
- EU listing accuracy guidance
- Technical architecture and security-review guidance

## Navigation

The existing navigation entry remains:

```json
{
  "group": "Integrations",
  "pages": [
    "integrations/zoom-booking"
  ]
}
```

No navigation change is required when `integrations/zoom-booking` is already present in your Mintlify `docs.json`.

## Target public URL

After publishing on the Mintlify custom domain, the page should resolve to:

`https://docs.dmrocket.co/integrations/zoom-booking`

Use this URL in Zoom Marketplace as the **Documentation URL** only after it is publicly reachable without authentication.

## Deployment steps

1. Copy `integrations/zoom-booking.mdx` into the matching path in the active Mintlify documentation repository.
2. Confirm that `integrations/zoom-booking` exists in the Integrations navigation group.
3. Run the Mintlify preview or validation command used by the documentation repository.
4. Deploy the documentation site.
5. Open the final URL in a logged-out browser session and confirm that all legal, support, and configuration links are reachable.

## Important

Do not publish OAuth client secrets, access tokens, refresh tokens, signed OAuth state values, or Zoom authorization codes in Mintlify, screenshots, support tickets, or review recordings.




```
docs-main
├─ .mintignore
├─ AGENTS.md
├─ CONTRIBUTING.md
├─ README.md
├─ api-reference
│  ├─ authentication.mdx
│  ├─ endpoint
│  │  ├─ create.mdx
│  │  ├─ delete.mdx
│  │  ├─ get.mdx
│  │  └─ leads.mdx
│  ├─ introduction.mdx
│  ├─ openapi.json
│  ├─ rate-limits.mdx
│  └─ webhooks.mdx
├─ automations
│  ├─ flow-builder.mdx
│  ├─ icebreakers.mdx
│  └─ smart-nodes.mdx
├─ billing
│  ├─ team-management.mdx
│  └─ upgrading-plan.mdx
├─ docs.json
├─ favicon.svg
├─ getting-started
│  ├─ connect-instagram.mdx
│  ├─ first-auto-reply.mdx
│  └─ permissions.mdx
├─ images
│  ├─ checks-passed.png
│  ├─ hero-dark.png
│  └─ hero-light.png
├─ index.mdx
├─ logo
│  ├─ dark.svg
│  └─ light.svg
├─ privacy
│  ├─ is-dmrocket-safe.mdx
│  └─ meta-compliance.mdx
├─ quickstart.mdx
└─ snippets
   └─ snippet-intro.mdx

```