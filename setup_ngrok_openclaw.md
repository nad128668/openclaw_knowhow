# How to Securely Set Up Ngrok to Access OpenClaw Gateway on Ubuntu

This guide walks you through securely exposing your **OpenClaw gateway** using **ngrok** on Ubuntu via a systemd service.

---

## 📦 Requirements

* ✅ OpenClaw installed and configured
* ✅ Ngrok account (free is fine)
* ✅ Ngrok authtoken

---

## 🚀 Step 1 — Get Your Ngrok Token

1. Sign up or log in at:
   [https://dashboard.ngrok.com](https://dashboard.ngrok.com)

2. Go to **Your Authtoken** page.

3. Copy your `<NGROK_TOKEN>`.

Then run on Ubuntu:

```bash
ngrok config add-authtoken <NGROK_TOKEN>
```

---

## 🔧 Step 2 — Create and Start Ngrok as a Service

Create a systemd service file:

```bash
sudo nano /etc/systemd/system/ngrok.service
```

Paste the following:

```ini
[Unit]
Description=ngrok tunnel for OpenClaw
After=network.target

[Service]
ExecStart=/usr/local/bin/ngrok http 18789 --log=stdout
Restart=on-failure
User=<YOUR_USER>
Group=<YOUR_USER>

[Install]
WantedBy=multi-user.target
```

> ⚠ Replace `<YOUR_USER>` with your actual Ubuntu username.
> Make sure `ngrok` is located at `/usr/local/bin/ngrok`. Verify with:
>
> ```bash
> which ngrok
> ```

Reload systemd and start service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable ngrok
sudo systemctl start ngrok
```

Check service status:

```bash
sudo systemctl status ngrok
```

---

## 🔒 Step 3 — Ensure Gateway is Bound to Loopback

Check current binding:

```bash
openclaw config get gateway.bind
```

It **must be**:

```
loopback
```

If not:

```bash
openclaw config set gateway.bind 'loopback'
openclaw gateway restart
```

This ensures OpenClaw is not publicly exposed — only ngrok can access it locally.

---

## 🌐 Step 4 — Allow Ngrok URL in OpenClaw

1. Go to ngrok dashboard and copy your public tunnel URL
   Example:

```
https://your-id.ngrok-free.dev
```

2. Add it to OpenClaw allowed origins:

```bash
openclaw config set gateway.controlUi.allowedOrigins '["https://your-id.ngrok-free.dev"]'
openclaw gateway restart
```

---

## 🔑 Step 5 — Get Gateway Token

Retrieve your OpenClaw gateway token:

```bash
cat ~/.openclaw/openclaw.json
```

Look for:

```json
gateway.auth.token
```

---

## 🔗 Step 6 — Trigger First Connection (Pairing Required)

Open in browser:

```
https://your-id.ngrok-free.dev?token=<gateway_token>
```

On first access, you will see:

```
pairing required
```

This is expected.

---

## 📱 Step 7 — Approve the Device

List devices:

```bash
openclaw devices list
```

Find the **pending device** and its `request_Id`.

Approve it:

```bash
openclaw devices approve <request_Id>
```

---

## ✅ Done

You can now securely access your OpenClaw gateway at:

```
https://your-id.ngrok-free.dev?token=<gateway_token>
```

---

## 🛡 Security Notes

* Keep `gateway.bind` set to `loopback`
* Never expose port `18789` directly to the internet
* Protect your `gateway_token`
* Rotate ngrok URLs if needed
* Consider using a paid ngrok domain for stability
