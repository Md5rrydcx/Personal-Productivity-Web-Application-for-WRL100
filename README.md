# Personal-Productivity-Web-Application-for-WRL100

Personal Productivity Web Application for WRL100.

## Run the app

From the project root:

```bash
python3 -m http.server 8000
```

Then open:

- `http://localhost:8000` (same machine)
- `http://127.0.0.1:8000` (same machine)

## If links do not work

If the server is running in a remote/container environment, `localhost` points to that remote machine, not your own browser session. In that case, use your platform's **Port Forwarding / Open in Browser / Preview** feature for port `8000`.
