# PGL Registry (retired)

![Vercel](https://img.shields.io/badge/Vercel-retired-000000?logo=vercel&logoColor=white)

This repository is retired. Student sign-up moved to the
[`pgl_auth_frontend`](https://github.com/renansantosmendes/pgl_auth_frontend) project,
live at <https://pglauthfrontend.vercel.app/>.

`index.html` now only redirects to the new address. The old form sent the password
straight to `POST /api/register` and treated the response as a finished account. The
server now sends a confirmation e-mail instead and creates the account only after the link
is opened, so the old form would report success without creating anything.

## Architecture overview

```mermaid
flowchart LR
    old["pgl-registry-front (retired)"] -->|redirect| new["pglauthfrontend.vercel.app"]
    new -->|POST /api/register| api["pgl_auth_server"]
```
