# Tailscale setup for Agent Console

Agent Console is a private dashboard for your AI agent. It can show runtime health, sessions, cron jobs, skills and chat controls. That means you should **not put it straight on the public internet** unless you know exactly what you are doing.

The easiest safe path is Tailscale.

Tailscale gives your machines a private network. Your server, laptop and phone can see each other, but random people on the internet cannot open your Agent Console dashboard.

## When to use this guide

Use this guide if you want to open Agent Console from another device, like your laptop or phone, without setting up a public domain, public firewall rules, HTTPS certificates or a reverse proxy.

## The simple version

1. Install Tailscale on the machine that will run Agent Console.
2. Install Tailscale on the device you will use to open the dashboard.
3. Log into the same Tailscale account on both devices.
4. Start Agent Console on the server.
5. Open Agent Console from your other device using the server's Tailscale IP or MagicDNS name.

## Step 1: Install Tailscale on the server

### Linux

Use Tailscale's install script:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Then follow the login link shown in the terminal.

Check that Tailscale is running:

```bash
tailscale status
```

Find this machine's private Tailscale IP:

```bash
tailscale ip -4
```

You will use this IP later.

### macOS

1. Download Tailscale from [https://tailscale.com/download](https://tailscale.com/download).
2. Install it.
3. Open Tailscale.
4. Sign in.
5. Confirm the device appears in the Tailscale admin console.

### Windows

1. Download Tailscale from [https://tailscale.com/download](https://tailscale.com/download).
2. Install it.
3. Open Tailscale.
4. Sign in.
5. Confirm the device appears in the Tailscale admin console.

## Step 2: Install Tailscale on the device that opens the dashboard

Install Tailscale on your laptop, desktop or phone. Sign into the same Tailscale account you used on the server.

Then open the Tailscale app and make sure both devices show as connected.

## Step 3: Start Agent Console

From the Agent Console repo:

```bash
cp .env.example .env
python3 -m venv .venv
. .venv/bin/activate
pip install requests
AGENT_CONSOLE_HOST=0.0.0.0 AGENT_CONSOLE_PORT=4200 python3 agent_console.py
```

Why `0.0.0.0`? It lets your own Tailscale devices reach the dashboard. It does **not** mean you should open the server to the public internet.

## Step 4: Open the dashboard over Tailscale

On the server, get the Tailscale IP:

```bash
tailscale ip -4
```

If it returns:

```text
100.64.12.34
```

Open this on your laptop or phone:

```text
http://100.64.12.34:4200
```

If you use MagicDNS, you may also be able to open:

```text
http://your-server-name:4200
```

## Step 5: Verify it is working

On the server:

```bash
curl -s http://127.0.0.1:4200/health
```

From another Tailscale device:

```bash
curl -s http://<tailscale-ip>:4200/health
```

You should get a JSON response instead of a timeout.

## Safety rule

Do not expose Agent Console publicly unless you have added your own authentication, HTTPS and network controls.

Good default:

```text
Tailscale/private access only
```

Avoid this on day one:

```text
Public IP + open firewall + no auth
```

## Troubleshooting

### I cannot open the dashboard from my laptop

Check these in order:

1. Is Agent Console running on the server?

   ```bash
   curl -s http://127.0.0.1:4200/health
   ```

2. Is Tailscale running on both devices?

   ```bash
   tailscale status
   ```

3. Are both devices logged into the same Tailscale account?

4. Did you start Agent Console with `AGENT_CONSOLE_HOST=0.0.0.0`?

5. Are you using the right Tailscale IP?

   ```bash
   tailscale ip -4
   ```

### The page loads, but chat does not work

Agent Console is the dashboard. Live chat also needs your local agent runtime and gateway to be configured correctly.

Check:

- your `.env`
- your selected profile path
- your Hermes or custom runtime gateway
- `/health`
- `/agent-config`

### I want a public URL

That is an advanced deployment path. Add authentication, HTTPS and proper network controls first. Do not publish a raw Agent Console port to the open internet.
