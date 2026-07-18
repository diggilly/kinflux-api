# KinfluxAPI - WhatsApp API Platform

> A powerful, scalable WhatsApp API SaaS platform built on Node.js + Laravel.
> Send messages, manage instances, configure webhooks, and scale your 
> WhatsApp workflows with a clean developer-friendly API.

---

## 🌐 Live Infrastructure

| Service | URL | Technology |
|---------|-----|------------|
| WhatsApp Node Server | https://verify.onhandi.com | Node.js + Baileys |
| KinfluxAPI Dashboard | https://api.onhandi.com | Laravel + Blade |
| Database | localhost:3306 | MySQL |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    KinfluxAPI Platform                   │
│                                                         │
│  ┌─────────────────────┐   ┌─────────────────────────┐ │
│  │   Laravel App        │   │   Node.js Server         │ │
│  │   api.onhandi.com    │◄──►  verify.onhandi.com     │ │
│  │                      │   │   :3100                  │ │
│  │  • Landing Page      │   │                          │ │
│  │  • Auth System       │   │  • WhatsApp Connections  │ │
│  │  • Dashboard UI      │   │  • QR Generation         │ │
│  │  • API Key Mgmt      │   │  • Send Messages         │ │
│  │  • Webhook Config    │   │  • Receive Messages      │ │
│  │  • Message Logs      │   │  • Socket.IO Realtime    │ │
│  │  • Credits/Billing   │   │  • Baileys Library       │ │
│  │  • User Management   │   │  • Plugin System         │ │
│  │  • SMS Gateway(soon) │   │                          │ │
│  └──────────┬───────────┘   └──────────────────────────┘ │
│             │                          │                  │
│             └──────────┬───────────────┘                  │
│                        ▼                                  │
│              ┌─────────────────┐                         │
│              │  MySQL Database  │                         │
│              │  nyumban9_mpwa1  │                         │
│              │                  │                         │
│              │  • users         │                         │
│              │  • devices       │                         │
│              │  • api_keys      │                         │
│              │  • webhooks      │                         │
│              │  • message_logs  │                         │
│              │  • contacts      │                         │
│              │  • plans         │                         │
│              │  • orders        │                         │
│              └─────────────────┘                         │
└─────────────────────────────────────────────────────────┘
```

---

## 📁 Complete File Structure

### Node.js Server (verify.onhandi.com)
```
/home3/nyumban9/verify.onhandi.com/
│
├── server.js                          # Entry point - Express + Socket.IO
├── package.json                       # Dependencies
├── .env                               # Environment variables
├── migrate.php                        # DB migration runner
│
├── server/
│   ├── whatsapp.js                    # Core WhatsApp logic (Baileys)
│   ├── pluginLoader.js                # Plugin system
│   │
│   ├── controllers/
│   │   ├── index.js                   # All controller exports
│   │   ├── blast.js                   # Bulk message controller
│   │   ├── incomingMessage.js         # Incoming message handler
│   │   ├── store.js                   # Chat store
│   │   └── conversations/             # Bexa AI conversations
│   │
│   ├── database/
│   │   ├── index.js                   # MySQL pool + dbQuery
│   │   └── model.js                   # DB query models
│   │
│   ├── lib/
│   │   ├── index.js                   # Logger export
│   │   ├── cache.js                   # NodeCache instance
│   │   ├── helper.js                  # Format helpers
│   │   ├── middleware.js              # Auth + destination check
│   │   ├── pino.js                    # Logger config
│   │   ├── specs.js                   # Server stats (CPU/RAM)
│   │   └── controllers/
│   │       └── incomingMessage.js     # Lib message handler
│   │
│   └── router/
│       └── index.js                   # All Express routes
│
├── credentials/                       # WhatsApp session files
│   └── {phone_number}/                # Per-device auth state
│
├── plugins/                           # Plugin modules
│   └── {plugin-slug}/
│       └── nodejs/
│           ├── server.js
│           ├── route.js
│           └── incomingMessage.js
│
├── public/
│   ├── index.html                     # Test panel / Status page
│   └── images/
│       └── video-cover.png
│
├── database/
│   ├── migrations/                    # Laravel migrations (shared)
│   └── seeders/
│
└── tmp/                               # Temporary files
```

### Laravel App (api.onhandi.com)
```
/home3/nyumban9/api.onhandi.com/
│
├── .env                               # Laravel environment config
├── artisan                            # Laravel CLI
├── composer.json                      # PHP dependencies
│
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/
│   │   │   │   ├── LoginController.php
│   │   │   │   ├── RegisterController.php
│   │   │   │   └── LogoutController.php
│   │   │   │
│   │   │   ├── Dashboard/
│   │   │   │   └── DashboardController.php
│   │   │   │
│   │   │   ├── Instance/
│   │   │   │   └── InstanceController.php
│   │   │   │
│   │   │   ├── ApiKey/
│   │   │   │   └── ApiKeyController.php
│   │   │   │
│   │   │   ├── Webhook/
│   │   │   │   └── WebhookController.php
│   │   │   │
│   │   │   ├── Message/
│   │   │   │   └── MessageController.php
│   │   │   │
│   │   │   └── Api/
│   │   │       └── V1/
│   │   │           ├── SendController.php
│   │   │           ├── InstanceController.php
│   │   │           └── WebhookController.php
│   │   │
│   │   ├── Middleware/
│   │   │   ├── Authenticate.php
│   │   │   ├── ApiKeyMiddleware.php
│   │   │   └── RedirectIfAuthenticated.php
│   │   │
│   │   └── Requests/
│   │       ├── LoginRequest.php
│   │       ├── RegisterRequest.php
│   │       └── SendMessageRequest.php
│   │
│   ├── Models/
│   │   ├── User.php
│   │   ├── Device.php
│   │   ├── ApiKey.php
│   │   ├── Webhook.php
│   │   ├── MessageLog.php
│   │   └── Contact.php
│   │
│   └── Services/
│       ├── NodeService.php            # Communicates with Node.js
│       ├── WhatsappService.php        # WhatsApp operations
│       └── CreditService.php         # Credits management
│
├── config/
│   ├── app.php
│   ├── database.php
│   └── node.php                      # Node.js server config
│
├── database/
│   └── migrations/                   # Shared with Node.js
│
├── resources/
│   └── views/
│       ├── layouts/
│       │   ├── app.blade.php         # Dashboard layout
│       │   └── auth.blade.php        # Auth layout
│       │
│       ├── landing/
│       │   └── index.blade.php       # Public landing page
│       │
│       ├── auth/
│       │   ├── login.blade.php
│       │   └── register.blade.php
│       │
│       ├── dashboard/
│       │   └── index.blade.php       # Main dashboard
│       │
│       ├── instances/
│       │   └── index.blade.php       # WhatsApp instances + QR
│       │
│       ├── messages/
│       │   └── index.blade.php       # Message logs + send
│       │
│       ├── api-keys/
│       │   └── index.blade.php       # API key management
│       │
│       └── webhooks/
│           └── index.blade.php       # Webhook configuration
│
├── routes/
│   ├── web.php                       # Dashboard web routes
│   └── api.php                       # REST API routes
│
└── public/
    ├── index.php
    ├── css/
    │   └── app.css
    └── js/
        └── app.js
```

---

## 🚀 What KinfluxAPI Achieves

### For Developers
- ✅ Clean REST API with API Key authentication
- ✅ Real-time webhooks for incoming messages
- ✅ Socket.IO for live QR code scanning
- ✅ Support for 17 message types
- ✅ Full API documentation

### For Users
- ✅ Connect WhatsApp instances via QR or Pairing Code
- ✅ Send text, media, documents, location, vcards
- ✅ Send buttons, lists, polls, products
- ✅ Auto-reply bot system
- ✅ AI integration (ChatGPT, Gemini, Claude, Groq)
- ✅ Contact management
- ✅ Message history and logs
- ✅ Webhook configuration per device

### For Business (SaaS)
- ✅ Multi-user platform
- ✅ Plans and credits system
- ✅ Billing integration (Phase 2)
- ✅ Admin panel
- ✅ Plugin system for extensions

---

## 📡 API Endpoints (v1)

### Authentication
```
POST /auth/login
POST /auth/register
POST /auth/logout
```

### Instances
```
GET    /api/v1/instances           # List all instances
POST   /api/v1/instances           # Create new instance
DELETE /api/v1/instances/{token}   # Delete instance
GET    /api/v1/instances/{token}   # Get instance info
```

### Messaging
```
POST /api/v1/send/text             # Send text message
POST /api/v1/send/media            # Send image/video/doc/audio
POST /api/v1/send/location         # Send location
POST /api/v1/send/vcard            # Send contact card
POST /api/v1/send/button           # Send button message
POST /api/v1/send/list             # Send list message
POST /api/v1/send/poll             # Send poll
POST /api/v1/send/product          # Send product
POST /api/v1/send/sticker          # Send sticker
POST /api/v1/send/channel          # Send to channel
```

### Utilities
```
POST /api/v1/check-number          # Check if number exists on WA
POST /api/v1/fetch-groups          # Get all groups
```

### Webhooks
```
GET  /api/v1/webhooks              # List webhooks
POST /api/v1/webhooks              # Create webhook
PUT  /api/v1/webhooks/{id}         # Update webhook
DELETE /api/v1/webhooks/{id}       # Delete webhook
```

---

## 🔧 Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| WhatsApp | Baileys v7 | WA Web protocol |
| Realtime | Socket.IO v4 | Live QR + events |
| Backend API | Node.js + Express v5 | WhatsApp server |
| Dashboard | Laravel 11 + Blade | SaaS UI |
| Database | MySQL 8 | All data |
| Auth | Laravel Sessions + JWT | User + API auth |
| Cache | NodeCache + Laravel Cache | Performance |
| AI | ChatGPT, Gemini, Claude, Groq | Bot responses |

---

## 🗺️ Roadmap

### Phase 1 - Core (Now)
- [x] Node.js WhatsApp server
- [x] Database migrations
- [x] QR + Pairing code connect
- [x] All 17 message types
- [ ] Laravel fresh install
- [ ] Landing page
- [ ] Login / Register
- [ ] Dashboard
- [ ] Instances page
- [ ] API Keys
- [ ] Webhooks

### Phase 2 - SaaS
- [ ] Credits system
- [ ] Plans/Pricing
- [ ] Stripe/PayPal billing
- [ ] Admin panel
- [ ] Analytics

### Phase 3 - Expand
- [ ] SMS Gateway
- [ ] Bulk SMS
- [ ] Email gateway
- [ ] More AI models
- [ ] Mobile app

---

## ⚙️ Environment Variables

### Node.js (.env)
```env
PORT_NODE=3100
APP_URL=https://verify.onhandi.com
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=ny
DB_USERNAME=nyumban
DB_PASSWORD=nyumban
AUTH=mpedia-server-uUdkfgli783pkfnlaskogoighr
ORIGIN=https://verify.onhandi.com
BEXA_URL=https://bexa.onexgen.com:8443/mpwa/completions
CHATGPT_URL=https://api.openai.com/v1/chat/completions
CHATGPT_MODEL=gpt-3.5-turbo
GEMINI_MODEL=gemini-2.5-flash-lite
```

### Laravel (.env)
```env
APP_NAME=KinfluxAPI
APP_ENV=production
APP_URL=https://api.onhandi.com
DB_CONNECTION=mysql
DB_HOST=localhost
DB_DATABASE=nyumban9_mpwa1
DB_USERNAME=nyumban9_mpwa1
DB_PASSWORD=nyumban9_mpwa1
NODE_SERVER_URL=https://verify.onhandi.com
NODE_SERVER_PORT=3100
NODE_AUTH=mpedia-server-uUdkfgli783pkfnlaskogoighr
SESSION_DRIVER=file
CACHE_DRIVER=file
```

---

## 🛠️ Installation

### Node.js Server
```bash
cd /home3/nyumban9/verify.onhandi.com
npm install
# Configure .env
# cPanel → Setup Node.js App → startup file: server.js
```

### Laravel App
```bash
cd /home3/nyumban9
composer create-project laravel/laravel api.onhandi.com
cd api.onhandi.com
# Configure .env
php artisan key:generate
php artisan migrate
```

### Database
```bash
# Migrations already ran via migrate.php
# Tables: users, devices, api_keys, webhooks,
#         message_histories, contacts, plans, orders
```

---

## 📞 Support & Contacts

- Platform: KinfluxAPI
- Node Server: verify.onhandi.com
- Dashboard: api.onhandi.com
- Database: nyumban9_mpwa1

---

*Built with ❤️ - KinfluxAPI - WhatsApp API Platform*
*Powered by Baileys + Laravel + Node.js*
```

---

## Save this file:

```bash
cd /home3/nyumban9/verify.onhandi.com
cat > README.md << 'EOF'
# paste content above
EOF
