# kinflux-api
unoficial whatsapp  and  bulk sms system 

Laravel File Structure for KinfluxAPI
/home3/nyumban9/api.onhandi.com/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/
│   │   │   │   ├── LoginController.php
│   │   │   │   ├── RegisterController.php
│   │   │   │   └── LogoutController.php
│   │   │   ├── Dashboard/
│   │   │   │   └── DashboardController.php
│   │   │   ├── Instance/
│   │   │   │   └── InstanceController.php
│   │   │   ├── ApiKey/
│   │   │   │   └── ApiKeyController.php
│   │   │   ├── Webhook/
│   │   │   │   └── WebhookController.php
│   │   │   ├── Message/
│   │   │   │   └── MessageController.php
│   │   │   └── Api/
│   │   │       └── V1/
│   │   │           ├── SendController.php
│   │   │           ├── InstanceController.php
│   │   │           └── WebhookController.php
│   │   ├── Middleware/
│   │   │   ├── Authenticate.php
│   │   │   ├── ApiKeyMiddleware.php
│   │   │   └── RedirectIfAuthenticated.php
│   │   └── Requests/
│   │       ├── LoginRequest.php
│   │       ├── RegisterRequest.php
│   │       └── SendMessageRequest.php
│   │
│   ├── Models/
│   │   ├── User.php
│   │   ├── Device.php          ← WhatsApp instances
│   │   ├── ApiKey.php
│   │   ├── Webhook.php
│   │   ├── MessageLog.php
│   │   └── Contact.php
│   │
│   └── Services/
│       ├── NodeService.php     ← talks to Node.js
│       ├── WhatsappService.php
│       └── CreditService.php
│
├── database/
│   └── migrations/             
│
├── resources/
│   └── views/
│       ├── layouts/
│       │   ├── app.blade.php       ← main dashboard layout
│       │   └── auth.blade.php      ← login/register layout
│       ├── auth/
│       │   ├── login.blade.php
│       │   └── register.blade.php
│       ├── dashboard/
│       │   └── index.blade.php
│       ├── instances/
│       │   └── index.blade.php     ← QR connect page
│       ├── messages/
│       │   └── index.blade.php
│       ├── api-keys/
│       │   └── index.blade.php
│       ├── webhooks/
│       │   └── index.blade.php
│       └── landing/
│           └── index.blade.php     ← public landing page
│
├── routes/
│   ├── web.php                 ← dashboard routes
│   └── api.php                 ← REST API routes
│
├── config/
│   └── node.php                ← Node.js server config
│
├── public/
│   ├── index.php
│   ├── css/
│   │   └── app.css
│   └── js/
│       └── app.js
│
└── .env
