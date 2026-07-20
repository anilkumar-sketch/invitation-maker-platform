# Invitation Maker Platform - Complete Flow

## User Journey Map

### 1. Landing Page
```
┌────────────────────────────────────┐
│      Landing Page           │
├────────────────────────────────────┤
│  Logo | Search | Login/Signup
│  Categories | Browse          │
├────────────────────────────────────┤
│   Hero Banner                │
│ "Create Invitation 60 Secs"   │
│  [Start Creating] Button      │
├────────────────────────────────────┤
│   Trending Templates Grid     │
│   Wedding Templates Grid      │
│   Birthday Templates Grid     │
├────────────────────────────────────┤
│   Why Choose Us              │
│   Reviews                    │
│   FAQ                        │
├────────────────────────────────────┤
│   Footer                     │
└────────────────────────────────────┘
```

### 2. Template Browse & Filter
```
User visits landing page
    ↓
Clicks "Browse Templates" or category
    ↓
Template Grid Page
    ├─ Search bar
    ├─ Filters (Category, Price, Color, Orientation, Language, Festival)
    └─ Template Cards
       ├─ Image preview
       ├─ Template name
       ├─ Price (FREE/PREMIUM)
       ├─ [Preview Button]
       └─ [Use Template Button]
```

### 3. Template Preview
```
User clicks [Preview] on template card
    ↓
Modal/Page opens showing:
    ├─ Large template preview
    ├─ Template details
    ├─ Features list
    ├─ Price information
    ├─ [Edit Button]
    ├─ [Live Demo]
    ├─ Video preview (if video template)
    └─ Related templates
```

### 4. Authentication (If Not Logged In)
```
User clicks [Use Template] or [Edit]
    ↓
Check if user is authenticated
    ├─ If YES: Go to Editor
    └─ If NO: Show Auth Modal
       ├─ Signup/Login
       ├─ Signup Tab
       │  ├─ Mobile Number input
       │  ├─ Name input
       │  ├─ Email input (optional)
       │  └─ [Get OTP]
       │      ↓
       │      OTP Verification
       │      ├─ Enter OTP
       │      └─ [Verify]
       │          ↓
       │      Account Created ✓
       │          ↓
       │      Go to Editor
       │
       └─ Login Tab
          ├─ Mobile Number input
          └─ [Get OTP]
             ↓
             OTP Verification
             ├─ Enter OTP
             └─ [Verify]
                 ↓
             Login Success ✓
                 ↓
             Go to Editor
```

### 5. Invitation Editor
```
╔════════════════════════════════════════════╗
║         INVITATION EDITOR              ║
╠════════════════════════════════════════════╣
║                                            ║
║  ┌──────────────┐  ┌────────────────────┐║
║  │  LEFT PANEL │  │  CENTER PREVIEW  ││
║  ├──────────────┤  ├────────────────────┤║
║  │ Text Fields │  │  Live Preview    ││
║  │ - Bride     │  │  Exactly like    ││
║  │ - Groom     │  │  Canva           ││
║  │ - Father    │  │                  ││
║  │ - Mother    │  │  [Zoom]          ││
║  │ - Date      │  │  [Play]          ││
║  │ - Time      │  │  [Pause]         ││
║  │ - Venue     │  │                  ││
║  │ - RSVP      │  │  RIGHT PANEL     ││
║  │ - Address   │  │ ┌────────────────┐ ││
║  │ - Message   │  │ │ Properties   │ ││
║  │ - Photo     │  │ ├────────────────┤ ││
║  │ - Couple    │  │ │ - Colors     │ ││
║  │   Photo     │  │ │ - Fonts      │ ││
║  │ - Music     │  │ │ - Animation  │ ││
║  │ - Language  │  │ │ - Music      │ ││
║  │ - Font      │  │ │ - Icons      │ ││
║  │             │  │ │ - Background │ ││
║  │             │  │ │ - Frames     │ ││
║  │             │  │ │ - Stickers   │ ││
║  │             │  │ │ - Upload     │ ││
║  │             │  │ └────────────────┘ ││
║  └──────────────┘  └────────────────────┘║
║                                            ║
║  Live Editing: Changes update preview  ║
║  in real-time                          ║
║                                            ║
╚════════════════════════════════════════════╝
```

**Left Panel - Text Fields:**
- Bride Name → Groom Name
- Father Name → Mother Name
- Wedding Date → Time
- Venue Details
- RSVP Number
- Address
- Custom Message
- Upload Photo
- Upload Couple Photo
- Background Music
- Language Selection
- Font Selection

**Real-time Live Editing Example:**
```
User types "Bride Name: Priya"
    ↓
JSON Updated
    ↓
Preview updates instantly
    ↓
Bride Name appears in template with chosen font/color
```

### 6. Save Draft
```
User clicks [Save Draft]
    ↓
Invitation data stored in database
    ├─ User ID
    ├─ Template ID
    ├─ All edits (JSON)
    ├─ Draft name
    └─ Timestamp
    ↓
Notification: "Draft Saved ✓"
    ↓
User can continue editing or exit
```

### 7. Download Watermarked Preview
```
User clicks [Download Preview]
    ↓
System generates preview
    ├─ Add watermark
    ├─ Low resolution
    ├─ Quick generation (5-10 sec)
    └─ Download as image/video
    ↓
Message: "Preview downloaded with watermark"
To get HD version, please purchase.
```

### 8. Checkout & Payment
```
User clicks [Generate HD] or [Buy]
    ↓
Checkout Page
├─ Order Summary
│  ├─ Template name
│  ├─ Template price
│  └─ GST (if applicable)
├─ Discount/Coupon
│  ├─ [Apply Coupon]
│  └─ Coupon code input
├─ Total Amount
├─ Payment Methods
│  ├─ UPI
│  ├─ Cards (Visa, MC, Amex)
│  ├─ Net Banking
│  ├─ Wallet
│  └─ International (Stripe)
└─ [Pay Now]
```

**Payment Flow (Razorpay Example):**
```
[Pay Now]
    ↓
Redirect to Razorpay
    ├─ User selects payment method
    ├─ Completes payment
    └─ Redirects back
    ↓
Payment Status Check
├─ Verified: ✓
│  ↓
│  Order created (status: PAID)
│  ↓
│  [Generate Final HD]
│
└─ Failed: ✗
   ↓
   Retry payment or show error
```

### 9. Generate Final HD
```
After successful payment
    ↓
System queues rendering job
├─ Job added to Redis queue
├─ Rendering worker processes
│  ├─ Video: FFmpeg/Remotion
│  ├─ Image: Sharp/PIL
│  └─ Quality: HD (1080p+)
├─ Upload to S3/Cloudflare R2
└─ Generate download link
    ↓
Notification: "HD Generated! Ready to download"
    ↓
User clicks [Download]
```

### 10. Download
```
User clicks [Download]
    ↓
File downloaded
├─ Video: MP4 (HD 1080p+)
├─ Image: PNG/JPG (High res)
└─ No watermark
    ↓
Notification: "Download started"
    ↓
File saved to user's device
```

### 11. Dashboard
```
┌────────────────────────────────────────────┐
│  USER DASHBOARD                    │
├────────────────────────────────────────────┤
│                                            │
│  Sidebar Menu:                     │
│  ├─ Home                          │
│  ├─ My Invitations                │
│  ├─ Drafts                        │
│  ├─ Orders                        │
│  ├─ Profile                       │
│  ├─ Wishlist                      │
│  ├─ Support                       │
│  └─ Logout                        │
│                                            │
│  Main Content Area:                │
│  ┌────────────────────────────────┐   │
│  │ My Invitations             │   │
│  ├────────────────────────────────┤   │
│  │ Card 1                     │   │
│  │ ├─ Thumbnail              │   │
│  │ ├─ Name                   │   │
│  │ ├─ Status (Paid/Draft)    │   │
│  │ ├─ Date created           │   │
│  │ └─ Actions:               │   │
│  │    ├─ [Download]          │   │
│  │    ├─ [Edit Again]        │   │
│  │    ├─ [Duplicate]         │   │
│  │    ├─ [Share]             │   │
│  │    └─ [Delete]            │   │
│  │                            │   │
│  │ Card 2                     │   │
│  │ Card 3                     │   │
│  │ ...                        │   │
│  └────────────────────────────────┘   │
│                                            │
└────────────────────────────────────────────┘
```

### 12. User Actions in Dashboard

**My Invitations:**
- View all purchased invitations
- Download again anytime
- Edit and regenerate
- Duplicate for similar event
- Share with others
- Delete

**Drafts:**
- Auto-saved drafts
- Resume editing
- Delete drafts

**Orders:**
- Order history
- Payment status
- Download invoices
- Refund requests

**Profile:**
- Name
- Email
- Mobile number
- Profile picture
- Language preference
- Notification settings
- Referral code & rewards
- Saved templates/Wishlist

## Admin Panel Flow

```
Admin Login
    ↓
Admin Dashboard
├─ Overview Statistics
│  ├─ Total Users
│  ├─ Total Sales
│  ├─ Total Orders
│  └─ Growth Charts
├─ Templates Management
│  ├─ Upload new templates
│  │  ├─ Upload MP4 (video)
│  │  ├─ Upload JSON (config)
│  │  ├─ Upload PNG (thumbnail)
│  │  ├─ Select category
│  │  ├─ Set price
│  │  ├─ Select fonts
│  │  ├─ Select music
│  │  ├─ Set editable fields
│  │  └─ Set default values
│  ├─ Edit templates
│  ├─ Delete templates
│  └─ Publish/Unpublish
├─ Categories
│  ├─ Create category
│  ├─ Edit category
│  └─ Delete category
├─ Users Management
│  ├─ View all users
│  ├─ Ban/Unban users
│  ├─ View user activity
│  └─ Send notifications
├─ Payment Management
│  ├─ View transactions
│  ├─ Verify payments
│  ├─ Refunds
│  └─ Payment reports
├─ Orders
│  ├─ View all orders
│  ├─ Order status
│  └─ Export data
├─ Coupons & Offers
│  ├─ Create coupon
│  ├─ Set discount %
│  ├─ Set expiry date
│  ├─ Track usage
│  └─ Deactivate coupon
├─ Reports & Analytics
│  ├─ Revenue reports
│  ├─ User growth
│  ├─ Template performance
│  ├─ Conversion rates
│  └─ Export data
├─ Blogs & SEO
│  ├─ Create blog posts
│  ├─ Manage SEO metadata
│  └─ Publish
├─ Reviews & Feedback
│  ├─ View reviews
│  ├─ Respond to feedback
│  └─ Moderate comments
└─ Settings
   ├─ Site settings
   ├─ Email templates
   ├─ SMS templates
   ├─ API keys
   └─ Backup & Restore
```

## Video Rendering Pipeline

```
User completes editing and clicks [Generate HD]
    ↓
System prepares rendering job
├─ Extract all edits (text, images, colors, animations)
├─ Load template JSON
├─ Merge user data with template
└─ Create render config
    ↓
Job added to Redis Queue
    ↓
Rendering Worker picks up job
├─ For Remotion:
│  ├─ Create React component
│  ├─ Use template + user data
│  ├─ Apply animations & transitions
│  └─ Render to MP4 via FFmpeg
│
└─ For FFmpeg Direct:
   ├─ Create filter graph
   ├─ Apply text overlays
   ├─ Add images
   ├─ Add music/audio
   ├─ Apply transitions
   └─ Encode to MP4
    ↓
Post-processing
├─ Quality check
├─ Compress if needed
└─ Generate thumbnail
    ↓
Upload to Storage (S3/R2)
├─ Store MP4
├─ Store thumbnail
└─ Generate download URL
    ↓
Update Database
├─ Mark order as COMPLETED
├─ Store file URL
├─ Record completion time
└─ Send notification to user
    ↓
Notify User
├─ Email notification
├─ SMS notification (if enabled)
└─ In-app notification
    ↓
User downloads file
```

## Image Rendering Pipeline

```
User completes editing and clicks [Generate HD]
    ↓
System prepares rendering job
├─ Extract edits (text, images, colors)
├─ Load template (PSD/PNG/JSON)
└─ Prepare render config
    ↓
Image Renderer processes
├─ Load template
├─ Replace text fields
├─ Replace images
├─ Apply colors
├─ Apply fonts
└─ Generate high-res PNG
    ↓
Additional formats
├─ Generate PDF version
├─ Generate JPG (for social)
└─ Generate compressed versions
    ↓
Upload to Storage
├─ Store primary format
├─ Store alternate formats
└─ Generate download URLs
    ↓
Notify User & Complete
```

## Database Schema Overview

```
Users
├─ id, phone, email, name
├─ password_hash, otp
├─ role (user/admin)
├─ created_at, updated_at
└─ is_verified, is_active

Templates
├─ id, name, category_id
├─ type (video/image/gif/carousel)
├─ price, is_free
├─ template_url (S3/R2)
├─ thumbnail_url
├─ editable_fields (JSON)
├─ default_values (JSON)
├─ languages, fonts
├─ created_at, updated_at
└─ is_published, is_featured

Invitations
├─ id, user_id, template_id
├─ data (JSON - all user inputs)
├─ status (draft/paid/generated)
├─ file_url (generated output)
├─ preview_url (watermarked)
├─ created_at, updated_at
└─ expires_at

Orders
├─ id, user_id, invitation_id
├─ amount, currency
├─ payment_id, payment_status
├─ coupon_applied
├─ gst_amount, total
├─ created_at, updated_at
└─ expires_at

Payments
├─ id, order_id, user_id
├─ amount, method (upi/card/etc)
├─ razorpay_id, stripe_id
├─ status, verified_at
└─ created_at

Coupons
├─ id, code, discount %
├─ valid_from, valid_to
├─ max_uses, current_uses
├─ min_amount
└─ is_active

Categories
├─ id, name, slug
├─ description
├─ icon_url
└─ display_order
```

## Key Statistics

- **Landing to Purchase Time**: < 5 minutes
- **Template Browse**: 20+ templates visible
- **Live Preview**: Real-time updates
- **Video Rendering**: 2-5 minutes (depending on length)
- **Image Rendering**: < 30 seconds
- **File Sizes**: HD videos 50-300MB, Images 5-50MB
- **Concurrent Users**: Scalable with queue system
- **Payment Success Rate**: Tracked and monitored
