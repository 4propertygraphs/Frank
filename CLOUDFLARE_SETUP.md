# Frank Platform - Cloudflare Tunnel + Ngrok Hybrid Setup
# This setup uses Cloudflare for HTTP and Ngrok for WebSocket

## Prerequisites
- Docker Desktop installed and running
- Cloudflare account with a domain
- Ngrok account (free tier is OK)

## Step 1: Install Cloudflared

### Windows (PowerShell as Admin):
```powershell
# Download cloudflared
Invoke-WebRequest -Uri "https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-windows-amd64.exe" -OutFile "C:\Windows\System32\cloudflared.exe"

# Verify installation
cloudflared --version
```

## Step 2: Setup Cloudflare Tunnel

### 2.1 Login to Cloudflare
```powershell
cloudflared tunnel login
```
This opens browser - authorize the domain you want to use.

### 2.2 Create Tunnel
```powershell
cloudflared tunnel create frank
```
Note the Tunnel ID that appears.

### 2.3 Update cloudflare-tunnel.yaml
Replace:
- `YOUR_TUNNEL_ID_HERE` with your tunnel ID
- `YOUR_DOMAIN.com` with your actual domain

### 2.4 Create DNS Records
```powershell
# Frontend
cloudflared tunnel route dns frank frank.YOUR_DOMAIN.com

# Account service
cloudflared tunnel route dns frank account.YOUR_DOMAIN.com

# Collaborator
cloudflared tunnel route dns frank collab.YOUR_DOMAIN.com
```

## Step 3: Install Ngrok (for WebSocket)

### Windows:
```powershell
# Install via Chocolatey
choco install ngrok

# Or download from https://ngrok.com/download
```

### Configure Ngrok:
```powershell
# Get your auth token from https://dashboard.ngrok.com/get-started/your-authtoken
ngrok config add-authtoken YOUR_NGROK_TOKEN
```

## Step 4: Start Services

### 4.1 Start Docker Services
```powershell
cd "c:\Users\Office\Downloads\HulY\platform-0.7.314\dev"
docker-compose up -d
```

Wait 2-3 minutes for all services to start.

### 4.2 Start Cloudflare Tunnel
```powershell
cd "c:\Users\Office\Downloads\HulY\platform-0.7.314"
cloudflared tunnel --config cloudflare-tunnel.yaml run frank
```

### 4.3 Start Ngrok for WebSocket
```powershell
# In a new terminal
ngrok http 3332
```

Copy the ngrok URL (e.g., `https://abc123.ngrok.io`)

## Step 5: Update Frontend Configuration

You need to update the frontend to use your domains:

**Edit: dev/.env**
```env
FRONT_URL=https://frank.YOUR_DOMAIN.com
ACCOUNTS_URL=https://account.YOUR_DOMAIN.com
TRANSACTOR_URL=wss://YOUR_NGROK_URL/
```

Then restart:
```powershell
docker-compose restart front account transactor_cockroach
```

## Step 6: Access Your Application

Open: **https://frank.YOUR_DOMAIN.com**

## Troubleshooting

### Services not starting:
```powershell
# Check logs
docker-compose logs -f

# Check individual service
docker-compose logs -f front
```

### Cloudflare Tunnel issues:
```powershell
# Check tunnel status
cloudflared tunnel info frank

# Test connection
cloudflared tunnel run frank
```

### WebSocket not connecting:
- Make sure ngrok is running
- Check ngrok web interface: http://localhost:4040
- Verify TRANSACTOR_URL in browser console

## Alternative: Pure Cloudflare Solution

If you want to try WebSocket through Cloudflare (might have issues):

1. Remove ngrok
2. Add WebSocket DNS:
```powershell
cloudflared tunnel route dns frank ws.YOUR_DOMAIN.com
```

3. Update frontend to use: `wss://ws.YOUR_DOMAIN.com`

## Keep Services Running

To run services in background:

### Windows Service (Cloudflare):
```powershell
cloudflared service install
```

### Ngrok background:
Use ngrok Agent API or paid plan for permanent URLs.

## Costs

- Cloudflare: **FREE** (up to 100k requests/day)
- Ngrok Free: **FREE** (1 tunnel, random URLs)
- Ngrok Paid: **$8/month** (permanent URLs)
- Docker: **FREE** (runs on your PC)

## Security Notes

1. Change `SERVER_SECRET` in dev/.env
2. Use strong passwords for services
3. Enable Cloudflare firewall rules
4. Consider Cloudflare Access for authentication

## Production Deployment

For production, consider:
- VPS (DigitalOcean, Linode) - $6-12/month
- Managed Kubernetes
- AWS/Azure/GCP with proper load balancing
