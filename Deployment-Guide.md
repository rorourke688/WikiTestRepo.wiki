# Deployment Guide

This guide covers deployment strategies and infrastructure setup for the WikiTestRepo application in production environments.

## Deployment Overview

```
┌────────────────────────────────────────────────────────────┐
│                   Deployment Pipeline                       │
└────────────────────────────────────────────────────────────┘

Development          Testing            Staging          Production
────────────        ────────           ────────         ────────────

┌──────────┐       ┌──────────┐      ┌──────────┐     ┌──────────┐
│  Local   │       │   CI/CD  │      │ Staging  │     │Production│
│  Dev Env │──────▶│  Tests   │─────▶│  Server  │────▶│  Server  │
│          │       │          │      │          │     │          │
│ Port     │       │ • Lint   │      │ • UAT    │     │ • Live   │
│ 3001     │       │ • Build  │      │ • QA     │     │ • Monitor│
└──────────┘       └──────────┘      └──────────┘     └──────────┘
```

## Infrastructure Diagrams

### Single Server Deployment

```
                    Internet
                       │
                       ▼
              ┌────────────────┐
              │                │
              │  Firewall      │
              │  (Port 443)    │
              │                │
              └────────┬───────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│              Production Server                   │
│                                                  │
│  ┌────────────────────────────────────────────┐ │
│  │         Nginx (Reverse Proxy)              │ │
│  │         Port 80/443                        │ │
│  └──────────────────┬─────────────────────────┘ │
│                     │                            │
│                     ▼                            │
│  ┌────────────────────────────────────────────┐ │
│  │      Node.js Application                   │ │
│  │      Express Server (Port 3001)            │ │
│  │                                            │ │
│  │  ┌──────────────┐  ┌──────────────┐      │ │
│  │  │  server.js   │  │  index.html  │      │ │
│  │  └──────────────┘  └──────────────┘      │ │
│  └────────────────────────────────────────────┘ │
│                                                  │
│  ┌────────────────────────────────────────────┐ │
│  │         Process Manager (PM2)              │ │
│  │         • Auto-restart                     │ │
│  │         • Log Management                   │ │
│  └────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

### Load Balanced Deployment

```
                        Internet
                           │
                           ▼
                  ┌────────────────┐
                  │  Load Balancer │
                  │   (Nginx/ALB)  │
                  └────────┬───────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    ┌────────────┐  ┌────────────┐  ┌────────────┐
    │  Server 1  │  │  Server 2  │  │  Server 3  │
    │            │  │            │  │            │
    │  Node.js   │  │  Node.js   │  │  Node.js   │
    │  :3001     │  │  :3001     │  │  :3001     │
    └────────────┘  └────────────┘  └────────────┘
```

### Container-Based Deployment (Docker)

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Host                           │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │         Docker Network (Bridge)                    │ │
│  │                                                    │ │
│  │  ┌──────────────────┐    ┌──────────────────┐    │ │
│  │  │  Nginx Container │    │  App Container   │    │ │
│  │  │                  │    │                  │    │ │
│  │  │  Port: 80→443   │────│  Port: 3001      │    │ │
│  │  │                  │    │                  │    │ │
│  │  │  • SSL Termination│   │  • Node.js App  │    │ │
│  │  │  • Static Caching │   │  • Express.js   │    │ │
│  │  └──────────────────┘    └──────────────────┘    │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │         Docker Volumes                             │ │
│  │  • Logs                                            │ │
│  │  • Configuration                                   │ │
│  └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### Cloud Deployment Architecture (AWS Example)

```
                         Internet
                            │
                            ▼
              ┌─────────────────────────┐
              │    Route 53 (DNS)       │
              └────────────┬────────────┘
                           │
                           ▼
              ┌─────────────────────────┐
              │   CloudFront (CDN)      │
              │   • Static Caching      │
              │   • SSL/TLS             │
              └────────────┬────────────┘
                           │
                           ▼
         ┌─────────────────────────────────────┐
         │        Application Load Balancer     │
         │        (Multi-AZ)                    │
         └───────────────┬─────────────────────┘
                         │
         ┌───────────────┴───────────────┐
         ▼                               ▼
┌─────────────────┐            ┌─────────────────┐
│   AZ-1 (us-east-1a)          │   AZ-2 (us-east-1b)
│                 │            │                 │
│ ┌─────────────┐ │            │ ┌─────────────┐ │
│ │EC2 Instance │ │            │ │EC2 Instance │ │
│ │             │ │            │ │             │ │
│ │ Node.js App │ │            │ │ Node.js App │ │
│ │ Port 3001   │ │            │ │ Port 3001   │ │
│ └─────────────┘ │            │ └─────────────┘ │
│                 │            │                 │
│ Auto Scaling    │            │ Auto Scaling    │
│ Group           │            │ Group           │
└─────────────────┘            └─────────────────┘
         │                               │
         └───────────────┬───────────────┘
                         │
                         ▼
              ┌─────────────────────────┐
              │  CloudWatch Monitoring  │
              │  • Logs                 │
              │  • Metrics              │
              │  • Alarms               │
              └─────────────────────────┘
```

## Deployment Methods

### Method 1: Traditional VPS/Server

#### Prerequisites
- Ubuntu 20.04+ or similar Linux distribution
- Node.js 14+ installed
- Git installed
- Domain name (optional)

#### Steps

1. **Connect to Server**
   ```bash
   ssh user@your-server-ip
   ```

2. **Install Dependencies**
   ```bash
   sudo apt update
   sudo apt install -y nodejs npm nginx
   ```

3. **Clone Repository**
   ```bash
   cd /var/www
   git clone git@github.com:rorourke688/WikiTestRepo.git
   cd WikiTestRepo
   ```

4. **Install Application Dependencies**
   ```bash
   npm install --production
   ```

5. **Install PM2**
   ```bash
   sudo npm install -g pm2
   ```

6. **Start Application**
   ```bash
   pm2 start server.js --name wikitestrepo
   pm2 save
   pm2 startup
   ```

7. **Configure Nginx**
   ```bash
   sudo nano /etc/nginx/sites-available/wikitestrepo
   ```

   Add configuration:
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;

       location / {
           proxy_pass http://localhost:3001;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

8. **Enable Site**
   ```bash
   sudo ln -s /etc/nginx/sites-available/wikitestrepo /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl restart nginx
   ```

### Method 2: Docker Deployment

#### Create Dockerfile

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --production

COPY . .

EXPOSE 3001

CMD ["node", "server.js"]
```

#### Create docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3001:3001"
    restart: unless-stopped
    environment:
      - NODE_ENV=production
    volumes:
      - ./logs:/app/logs

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - app
    restart: unless-stopped
```

#### Deploy

```bash
docker-compose up -d
```

### Method 3: Cloud Platform (Heroku)

```bash
# Install Heroku CLI
brew tap heroku/brew && brew install heroku

# Login
heroku login

# Create app
heroku create wikitestrepo

# Add Procfile
echo "web: node server.js" > Procfile

# Deploy
git push heroku master

# Open app
heroku open
```

### Method 4: Serverless (AWS Lambda + API Gateway)

```
                    API Gateway
                         │
                         ▼
              ┌──────────────────┐
              │                  │
              │  Lambda Function │
              │                  │
              │  • Node.js 18.x  │
              │  • Express App   │
              │  • Serverless    │
              │    HTTP Adapter  │
              │                  │
              └──────────────────┘
```

## Environment Configuration

### Production Environment Variables

Create a `.env` file:

```env
NODE_ENV=production
PORT=3001
HOST=0.0.0.0
```

### PM2 Ecosystem File

Create `ecosystem.config.js`:

```javascript
module.exports = {
  apps: [{
    name: 'wikitestrepo',
    script: 'server.js',
    instances: 'max',
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3001
    }
  }]
};
```

## Monitoring and Logging

### Application Monitoring Stack

```
┌──────────────────────────────────────────┐
│         Monitoring Architecture           │
└──────────────────────────────────────────┘

┌──────────────┐       ┌──────────────┐
│ Application  │──────▶│   PM2 Logs   │
│              │       └──────────────┘
└──────────────┘              │
       │                      │
       │                      ▼
       │              ┌──────────────┐
       │              │  Log Files   │
       │              └──────────────┘
       │                      │
       ▼                      │
┌──────────────┐             │
│  Metrics     │◀────────────┘
│  Collection  │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Monitoring  │
│  Dashboard   │
│              │
│  • Grafana   │
│  • DataDog   │
│  • New Relic │
└──────────────┘
```

## SSL/TLS Configuration

### Using Let's Encrypt

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Obtain Certificate
sudo certbot --nginx -d your-domain.com

# Auto-renewal
sudo certbot renew --dry-run
```

## Scaling Strategy

```
Traffic Growth Timeline:

0-1K users/day          1K-10K users/day        10K-100K users/day
──────────────          ────────────────        ──────────────────
Single Server           Load Balanced           Multi-Region
    │                   Multiple Servers        CDN + Edge
    │                   + Database              + Auto-scaling
    │                   + Caching               + Message Queue
    │                   + Monitoring            + Microservices
    │
    ▼                        ▼                       ▼
┌─────────┐            ┌─────────┐            ┌─────────┐
│1 Server │            │3 Servers│            │10+ Nodes│
└─────────┘            └─────────┘            └─────────┘
```

## Backup and Disaster Recovery

```
┌────────────────────────────────────────────┐
│         Backup Strategy                     │
└────────────────────────────────────────────┘

Daily Backups           Weekly Backups          Monthly Archives
─────────────           ──────────────          ────────────────
• Code                  • Full System           • Long-term
• Configuration         • Database              • Compliance
• Logs (7 days)         • User Data            • Audit Trail

      │                       │                       │
      └───────────────────────┼───────────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Backup Storage  │
                    │                  │
                    │  • S3            │
                    │  • Glacier       │
                    │  • Off-site      │
                    └──────────────────┘
```

## Performance Optimization

### Caching Strategy

```
┌────────────────────────────────────────────────┐
│            Caching Layers                       │
└────────────────────────────────────────────────┘

Browser Cache (Client)
         │
         ▼
CDN Cache (Edge)
         │
         ▼
Nginx Cache (Server)
         │
         ▼
Application (Node.js)
         │
         ▼
Static Files (Disk)
```

## Security Checklist

- [ ] Enable HTTPS/TLS
- [ ] Configure firewall rules
- [ ] Set up fail2ban
- [ ] Regular security updates
- [ ] Use environment variables for secrets
- [ ] Implement rate limiting
- [ ] Add security headers (helmet.js)
- [ ] Enable CORS properly
- [ ] Regular backups
- [ ] Monitor logs for suspicious activity

## Rollback Procedure

```
Production Issue Detected
         │
         ▼
Stop New Deployments
         │
         ▼
Identify Last Stable Version
         │
         ▼
Execute Rollback Command
         │
         ▼
pm2 reload ecosystem.config.js --update-env
         │
         ▼
Verify Application Health
         │
         ▼
Monitor Metrics
         │
         ▼
Post-Mortem Analysis
```

---
[Back to Home](Home) | [Architecture](Architecture) | [Getting Started](Getting-Started)
