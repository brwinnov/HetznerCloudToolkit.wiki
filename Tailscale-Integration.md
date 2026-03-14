# Tailscale Integration — Coming in a Future Release

Tailscale auto-install support has been temporarily removed from the extension while it is redesigned.

**What was available:** The extension previously allowed you to store a Tailscale auth key and automatically inject the installation into every server's cloud-init script at creation time.

**What you can do now:** You can still add Tailscale manually via the **Cloud-Init** step in the server wizard. Paste a `runcmd` block like this:

```yaml
#cloud-config

runcmd:
  - curl -fsSL https://tailscale.com/install.sh | sh
  - tailscale up --authkey=tskey-YOUR-KEY-HERE --accept-routes --ssh
```

Replace `tskey-YOUR-KEY-HERE` with a key from your [Tailscale Admin Console](https://login.tailscale.com/admin).

---

Tailscale integration is tracked in the [project roadmap](https://github.com/brwinnov/vscode-hetzner-cloud/blob/master/ROADMAP.md) as a future feature.
