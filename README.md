# Tailscale worker installer

Enroll a fresh Linux systemd host in your existing tailnet and connect as an unprivileged `coder` user over Tailscale SSH.

**Read the [setup guide](docs/tailscale-worker.md) first.** Configure the controller and worker access rules before enrollment. Anyone with root access on the worker can read your code and credentials.

On the worker, download the installer and inspect it before running it with sudo.

```bash
curl -fsSLO https://raw.githubusercontent.com/datamonsterr/tailscale-worker/main/scripts/install-tailscale-worker
less install-tailscale-worker
sudo bash ./install-tailscale-worker
```

Paste a one-off auth key with only `tag:worker` at the hidden prompt. Run the printed SSH command from the authorized controller.

To run the offline tests from a checkout, use `scripts/install-tailscale-worker-test`.
