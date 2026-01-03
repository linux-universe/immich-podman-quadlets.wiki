# Run with Pocket ID

>[!NOTE]
>- This guide assumes you have a running installation based on the quadlet files in [main](https://github.com/linux-universe/immich-podman-quadlets/tree/main).
>- This guide assumes that you already know how to set up an HTTPS site with a reverse proxy.

## Pocket ID installation

>[!WARNING]
>Pocket ID requires a [secure context](https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts), meaning it must be served over HTTPS. This is necessary because Pocket ID uses the [WebAuthn API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API).

Create a file named `pocketid.container` in the `/etc/containers/systemd` directory, or in the `~/.config/containers/systemd/` directory when running rootless, with the following content:

```quadlet
[Unit]
Description=OIDC provider

[Container]
#AutoUpdate=registry
Image=ghcr.io/pocket-id/pocket-id:v2
PublishPort=1411:1411
Volume=pocket-id-data:/app/data:z
# See the documentation for more information: https://pocket-id.org/docs/configuration/environment-variables
# Generate with: openssl rand -base64 32
ENCRYPTION_KEY=
Environment=APP_URL=https://your-pocket-id-domain.com
Environment=TRUST_PROXY=true
Environment=MAXMIND_LICENSE_KEY=
Environment=PGID=1000
Environment=PUID=1000

[Service]
TimeoutStartSec=900

[Install]
WantedBy=default.target
```

Start with `systemctl daemon-reload && systemctl start pocketid`

## Integrate in immich

Take a look at this guide: https://pocket-id.org/docs/client-examples/immich