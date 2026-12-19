![ARR2611 IP & HTML Audit](https://github.com/meni60116013-rgb/arr2611-vcore-portal/actions/workflows/ip-and-html-audit.yml/badge.svg)

# ARR2611 — VCORE Commercial Portal

Copyright © 2026 ARR2611. All rights reserved.
Official contact: meni60116013-rgb@gmail.com

**OPTIMIZACIÓN EXTREMA DE RECURSOS**

Portal comercial estático para presentar el ecosistema ARR2611 / VCORE,
consultar cuatro líneas de producto y preparar solicitudes de licencia B2B.

## Architecture

- `index.html`: HTML5, CSS3 and vanilla JavaScript in one file; no external
  runtime dependencies or remote fonts.
- `localStorage`: local-only preview configuration for catalog and license
  copy. It is not a server-side CMS and changes do not publish to GitHub.
- Web Crypto API: SHA-256 digest used only for a local browser gate. This is
  not production authentication and must not be used to protect secrets or
  privileged server operations.
- `vercel.json`: static hosting response headers.
- `.github/workflows/audit-deploy.yml`: syntax, authorship marker and basic
  secret-pattern checks on pushes and pull requests targeting `main`.

## Catalog

1. VCORE GRID SUITE (`nexux_vcore`) — parametric 2D/3D industrial design.
2. TuboPro — tube bending, notching, cut optimization and offline exports.
3. HiddenSignal & V-core Sentinel — Wi-Fi/BLE diagnostics and integrity.
4. Nexus Engine & ARRK-2694 — low-resource execution and automation concepts.

Product status and capabilities are commercial descriptions and must be
validated against the actual release state before a customer commitment.

## Local preview panel

1. Open the portal and select **[ SYS_ADMIN ]** in the footer.
2. On first use, enter a new local password of at least 12 characters. The
   first password entered initializes a SHA-256 digest in this browser.
3. After unlocking, edit catalog and license fields. Changes are stored only
   in this browser's `localStorage`.
4. Use **EXPORTAR JSON** to download the configuration, or **EXPORTAR HTML
   ACTUALIZADO** to produce a local preview copy.
5. To make a change permanent, review it and commit the resulting content to
   the repository through GitHub. Local browser changes are not synchronized.

The local gate is intentionally not described as secure authentication:
any visitor can inspect public client-side code and browser storage. Do not
enter sensitive information, credentials, private pricing, or customer data.
A production admin system requires server-side authentication, authorization,
audit logging, and protected storage.

## Contact

The contact form opens a prefilled email draft; it does not transmit data by
itself.

- Email: [meni60116013-rgb@gmail.com](mailto:meni60116013-rgb@gmail.com)
- GitHub: https://github.com/meni60116013-rgb/arr2611-vcore-portal
- Vercel import: https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fmeni60116013-rgb%2Farr2611-vcore-portal

## CI and deployment

GitHub Actions runs the audit workflow on pushes and pull requests to
`main`. A passing workflow is a basic repository gate, not a full security
certification or legal verification. Link the repository to Vercel to enable
static deployments from the production branch.

## Intellectual property

Public visibility is provided for inspection and commercial evaluation only.
All rights are reserved unless a separate written license signed by ARR2611
expressly grants permission. Read [LICENSE](./LICENSE) and
[NOTICE.md](./NOTICE.md).
