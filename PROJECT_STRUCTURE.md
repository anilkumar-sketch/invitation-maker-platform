# Project Structure Documentation

## Directory Layout

```
invitation-maker-platform/
│
├── frontend/                          # Next.js Frontend
│   ├── public/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── index.tsx              # Landing Page
│   │   │   ├── templates/
│   │   │   │   ├── index.tsx          # Browse Templates
│   │   │   │   ├── [id].tsx           # Template Detail Page
│   │   │   │   └── preview.tsx        # Template Preview
│   │   │   ├── editor/
│   │   │   │   ├── image.tsx          # Image Editor
│   │   │   │   └── video.tsx          # Video Editor
│   │   │   ├── auth/
│   │   │   │   ├── signup.tsx         # Signup Page
│   │   │   │   ├── login.tsx          # Login Page
│   │   │   │   └── verify-otp.tsx     # OTP Verification
│   │   │   ├── checkout/
│   │   │   │   ├── payment.tsx        # Payment Page
│   │   │   │   └── success.tsx        # Payment Success
│   │   │   ├── dashboard/
│   │   │   │   ├── index.tsx          # Main Dashboard
│   │   │   │   ├── my-invitations.tsx # My Invitations
│   │   │   │   ├── drafts.tsx         # Drafts
│   │   │   │   ├── orders.tsx         # Orders
│   │   │   │   └── profile.tsx        # User Profile
│   │   │   └── admin/
│   │   │       ├── dashboard.tsx      # Admin Dashboard
│   │   │       ├── templates.tsx      # Manage Templates
│   │   │       ├── users.tsx          # Manage Users
│   │   │       ├── payments.tsx       # Payment Management
│   │   │       ├── analytics.tsx      # Analytics
│   │   │       └── coupons.tsx        # Coupon Management
│   │   │
│   │   ├── components/
│   │   │   ├── common/
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── Footer.tsx
│   │   │   │   ├── Navigation.tsx
│   │   │   │   └── Sidebar.tsx
│   │   │   ├── templates/
│   │   │   │   ├── TemplateCard.tsx
│   │   │   │   ├── TemplateGrid.tsx
│   │   │   │   ├── TemplateFilter.tsx
│   │   │   │   └── TemplateSearch.tsx
│   │   │   ├── editor/
│   │   │   │   ├── ImageEditor.tsx
│   │   │   │   ├── VideoEditor.tsx
│   │   │   │   ├── LeftPanel.tsx
│   │   │   │   ├── CenterPreview.tsx
│   │   │   │   ├── RightProperties.tsx
│   │   │   │   └── Timeline.tsx
│   │   │   ├── auth/
│   │   │   │   ├── SignupForm.tsx
│   │   │   │   ├── LoginForm.tsx
│   │   │   │   └── OTPVerification.tsx
│   │   │   └── payment/
│   │   │       ├── PaymentMethods.tsx
│   │   │       ├── CouponApply.tsx
│   │   │       └── InvoiceGenerator.tsx
│   │   │
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useTemplate.ts
│   │   │   ├── useEditor.ts
│   │   │   └── usePayment.ts
│   │   │
│   │   ├── services/
│   │   │   ├── api.ts
│   │   │   ├── auth.ts
│   │   │   ├── template.ts
│   │   │   ├── editor.ts
│   │   │   ├── payment.ts
│   │   │   └── storage.ts
│   │   │
│   │   ├── store/
│   │   │   ├── slices/
│   │   │   │   ├── authSlice.ts
│   │   │   │   ├── templateSlice.ts
│   │   │   │   ├── editorSlice.ts
│   │   │   │   └── paymentSlice.ts
│   │   │   └── store.ts
│   │   │
│   │   ├── types/
│   │   │   ├── index.ts
│   │   │   ├── user.ts
│   │   │   ├── template.ts
│   │   │   ├── invitation.ts
│   │   │   ├── payment.ts
│   │   │   └── editor.ts
│   │   │
│   │   ├── utils/
│   │   │   ├── constants.ts
│   │   │   ├── helpers.ts
│   │   │   ├── validators.ts
│   │   │   └── formatters.ts
│   │   │
│   │   ├── styles/
│   │   │   ├── globals.css
│   │   │   └── tailwind.config.ts
│   │   │
│   │   └── app.tsx
│   │
│   ├── .env.local.example
│   ├── package.json
│   ├── tsconfig.json
│   ├── next.config.js
│   └── tailwind.config.js
│
├── backend/                           # NestJS Backend
│   ├── src/
│   │   ├── main.ts                   # App Entry Point
│   │   │
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── auth.module.ts
│   │   │   │   ├── dto/
│   │   │   │   │   ├── signup.dto.ts
│   │   │   │   │   ├── login.dto.ts
│   │   │   │   │   └── verify-otp.dto.ts
│   │   │   │   ├── strategies/
│   │   │   │   │   ├── jwt.strategy.ts
│   │   │   │   │   └── google.strategy.ts
│   │   │   │   └── guards/
│   │   │   │       └── jwt.guard.ts
│   │   │   │
│   │   │   ├── templates/
│   │   │   │   ├── templates.controller.ts
│   │   │   │   ├── templates.service.ts
│   │   │   │   ├── templates.module.ts
│   │   │   │   ├── dto/
│   │   │   │   │   ├── create-template.dto.ts
│   │   │   │   │   └── update-template.dto.ts
│   │   │   │   └── entities/
│   │   │   │       └── template.entity.ts
│   │   │   │
│   │   │   ├── invitations/
│   │   │   │   ├── invitations.controller.ts
│   │   │   │   ├── invitations.service.ts
│   │   │   │   ├── invitations.module.ts
│   │   │   │   ├── dto/
│   │   │   │   │   ├── create-invitation.dto.ts
│   │   │   │   │   └── update-invitation.dto.ts
│   │   │   │   └── entities/
│   │   │   │       └── invitation.entity.ts
│   │   │   │
│   │   │   ├── editor/
│   │   │   │   ├── editor.controller.ts
│   │   │   │   ├── editor.service.ts
│   │   │   │   ├── editor.module.ts
│   │   │   │   ├── image-renderer.service.ts
│   │   │   │   └── video-renderer.service.ts
│   │   │   │
│   │   │   ├── payments/
│   │   │   │   ├── payments.controller.ts
│   │   │   │   ├── payments.service.ts
│   │   │   │   ├── payments.module.ts
│   │   │   │   ├── providers/
│   │   │   │   │   ├── razorpay.provider.ts
│   │   │   │   │   └── stripe.provider.ts
│   │   │   │   └── dto/
│   │   │   │       ├── create-payment.dto.ts
│   │   │   │       └── verify-payment.dto.ts
│   │   │   │
│   │   │   ├── orders/
│   │   │   │   ├── orders.controller.ts
│   │   │   │   ├── orders.service.ts
│   │   │   │   ├── orders.module.ts
│   │   │   │   └── entities/
│   │   │   │       └── order.entity.ts
│   │   │   │
│   │   │   ├── users/
│   │   │   │   ├── users.controller.ts
│   │   │   │   ├── users.service.ts
│   │   │   │   ├── users.module.ts
│   │   │   │   ├── entities/
│   │   │   │   │   └── user.entity.ts
│   │   │   │   └── dto/
│   │   │   │       └── update-profile.dto.ts
│   │   │   │
│   │   │   ├── categories/
│   │   │   │   ├── categories.controller.ts
│   │   │   │   ├── categories.service.ts
│   │   │   │   ├── categories.module.ts
│   │   │   │   └── entities/
│   │   │   │       └── category.entity.ts
│   │   │   │
│   │   │   ├── storage/
│   │   │   │   ├── storage.service.ts
│   │   │   │   ├── storage.module.ts
│   │   │   │   └── providers/
│   │   │   │       ├── aws-s3.provider.ts
│   │   │   │       └── cloudflare-r2.provider.ts
│   │   │   │
│   │   │   ├── notifications/
│   │   │   │   ├── notifications.service.ts
│   │   │   │   ├── notifications.module.ts
│   │   │   │   └── providers/
│   │   │   │       └── otp.provider.ts
│   │   │   │
│   │   │   ├── coupons/
│   │   │   │   ├── coupons.controller.ts
│   │   │   │   ├── coupons.service.ts
│   │   │   │   ├── coupons.module.ts
│   │   │   │   └── entities/
│   │   │   │       └── coupon.entity.ts
│   │   │   │
│   │   │   └── admin/
│   │   │       ├── admin.controller.ts
│   │   │       ├── admin.service.ts
│   │   │       ├── admin.module.ts
│   │   │       └── guards/
│   │   │           └── admin.guard.ts
│   │   │
│   │   ├── common/
│   │   │   ├── filters/
│   │   │   │   └── http-exception.filter.ts
│   │   │   ├── interceptors/
│   │   │   │   └── logging.interceptor.ts
│   │   │   ├── decorators/
│   │   │   │   ├── user.decorator.ts
│   │   │   │   └── admin.decorator.ts
│   │   │   └── middleware/
│   │   │       └── logger.middleware.ts
│   │   │
│   │   ├── config/
│   │   │   ├── database.config.ts
│   │   │   ├── auth.config.ts
│   │   │   ├── payment.config.ts
│   │   │   ├── storage.config.ts
│   │   │   └── redis.config.ts
│   │   │
│   │   └── app.module.ts
│   │
│   ├── test/
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   ├── nest-cli.json
│   └── .eslintrc.js
│
├── database/                          # Database Scripts
│   ├── migrations/
│   ├── seeds/
│   └── schema.sql
│
├── docker/
│   ├── Dockerfile.frontend
│   ├── Dockerfile.backend
│   ├── Dockerfile.render
│   └── docker-compose.yml
│
├── docs/
│   ├── API.md                         # API Documentation
│   ├── DATABASE.md                    # Database Schema
│   ├── DEVELOPMENT.md                 # Development Guide
│   ├── DEPLOYMENT.md                  # Deployment Guide
│   └── USER_FLOW.md                   # User Flow Documentation
│
├── .gitignore
├── .env.example
└── package.json (root)
```

## Key Features by Directory

### Frontend (`/frontend`)
- Landing page with hero banner
- Template browsing with filters & search
- Real-time image and video editor
- User authentication with OTP
- Payment gateway integration
- User dashboard with order history
- Admin panel for template management

### Backend (`/backend`)
- RESTful API endpoints
- User authentication & authorization
- Template management
- Order & payment processing
- Video/image rendering queue
- Storage management (S3/R2)
- Admin analytics

### Database
- User management
- Template storage
- Order tracking
- Payment records
- Invitation drafts

### Docker
- Frontend container
- Backend API container
- Video rendering worker container
- Docker Compose for local development
