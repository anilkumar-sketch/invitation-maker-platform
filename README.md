# Invitation Maker Platform

A comprehensive video and image invitation creation platform with real-time editing, payment integration, and user authentication.

## Features

- **Multiple Template Types**: Video, Image, GIF, Carousel, WhatsApp Story, Instagram Story, Instagram Post, Facebook Cover
- **Rich Categories**: Wedding, Birthday, Anniversary, Baby Shower, and 15+ more
- **Real-time Editor**: Live preview with drag-and-drop editing
- **Multi-language Support**: 9 languages including Hindi, Gujarati, Marathi, etc.
- **Free & Paid Tiers**: Watermarked preview (free) vs HD downloads (paid)
- **Payment Integration**: UPI, Cards, Net Banking, Wallet, International payments
- **User Dashboard**: Order history, drafts, wishlist, referral system
- **Admin Panel**: Template management, user analytics, payment tracking

## Tech Stack

### Frontend
- Next.js with TypeScript
- Tailwind CSS
- Framer Motion for animations
- Fabric.js/Konva.js for image editing

### Backend
- Node.js + NestJS
- PostgreSQL
- Redis for queues

### Rendering
- Remotion (React-based video rendering)
- FFmpeg for video processing
- Sharp for image processing

### Storage & Hosting
- AWS S3/Cloudflare R2
- Vercel (frontend)
- Railway/Render/AWS (backend)

## Project Structure

```
invitation-maker-platform/
├── frontend/              # Next.js application
├── backend/               # NestJS API
├── docs/                  # Documentation
└── docker/                # Docker configurations
```

## Getting Started

1. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   npm run start:dev
   ```

3. **Environment Variables**
   - See `.env.example` in respective directories

## Platform Flow

1. Browse & Preview Templates → Login/Signup with OTP → Edit Invitation
2. Live Preview → Download Watermarked Sample → Payment
3. Generate Final HD → Download → Save to Dashboard

## User Roles

- **Guest**: Browse, search, filter, preview templates
- **Registered User**: Save drafts, edit, download watermarked preview, purchase
- **Admin**: Upload templates, manage payments, analytics, coupons

## License

MIT
