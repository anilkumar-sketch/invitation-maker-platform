# API Documentation

## Base URL
```
https://api.invitationmaker.com/v1
```

## Authentication
All authenticated endpoints require:
```
Authorization: Bearer {JWT_TOKEN}
```

---

## Auth Endpoints

### POST /auth/signup
Create new user account

**Request:**
```json
{
  "phone": "+91-9876543210",
  "name": "John Doe",
  "email": "john@example.com"
}
```

**Response (201):**
```json
{
  "success": true,
  "message": "OTP sent to your phone",
  "phone": "+91-9876543210",
  "otp_expires_in": 600
}
```

### POST /auth/verify-otp
Verify OTP and create session

**Request:**
```json
{
  "phone": "+91-9876543210",
  "otp": "123456"
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "User verified successfully",
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "uuid",
    "phone": "+91-9876543210",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2024-07-17T10:00:00Z"
  }
}
```

### POST /auth/login
Login existing user

**Request:**
```json
{
  "phone": "+91-9876543210"
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "OTP sent to your phone",
  "otp_expires_in": 600
}
```

### POST /auth/google
Google OAuth login

**Request:**
```json
{
  "token": "google_id_token"
}
```

**Response (200):**
```json
{
  "success": true,
  "token": "jwt_token",
  "user": { ... }
}
```

---

## Template Endpoints

### GET /templates
Get all templates with filters

**Query Parameters:**
```
?category=wedding&type=video&price=free&language=en&page=1&limit=20
```

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "name": "Elegant Wedding",
      "category": "Wedding",
      "type": "video",
      "price": 299,
      "is_free": false,
      "thumbnail_url": "https://...",
      "preview_url": "https://...",
      "editable_fields": ["bride_name", "groom_name", ...],
      "rating": 4.5,
      "reviews_count": 125
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

### GET /templates/{id}
Get single template details

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "Elegant Wedding",
    "description": "Beautiful wedding invitation",
    "category": "Wedding",
    "type": "video",
    "price": 299,
    "editable_fields": {
      "bride_name": {"type": "text", "default": "Bride Name"},
      "groom_name": {"type": "text", "default": "Groom Name"},
      ...
    },
    "fonts": ["Arial", "Times", ...],
    "music": [{"id": "1", "name": "Classical", "url": "..."}],
    "preview_video_url": "https://...",
    "features": ["HD Quality", "Watermark Free", ...],
    "related_templates": [...]
  }
}
```

### GET /templates/search
Search templates

**Query Parameters:**
```
?q=wedding&category=wedding&color=red&language=en
```

---

## Invitation Endpoints

### POST /invitations
Create new invitation from template

**Request:**
```json
{
  "template_id": "uuid",
  "data": {
    "bride_name": "Priya",
    "groom_name": "Arjun",
    "date": "2024-12-15",
    ...
  }
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "invitation_uuid",
    "template_id": "uuid",
    "status": "draft",
    "created_at": "2024-07-17T10:00:00Z",
    "preview_url": "https://..."
  }
}
```

### GET /invitations
Get user's invitations

**Query Parameters:**
```
?status=paid&page=1&limit=10
```

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "name": "My Wedding",
      "template_name": "Elegant Wedding",
      "status": "paid",
      "file_url": "https://...",
      "created_at": "2024-07-17T10:00:00Z",
      "expires_at": "2025-07-17T10:00:00Z"
    }
  ]
}
```

### GET /invitations/{id}
Get invitation details

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "template_id": "uuid",
    "status": "paid",
    "data": { ... },
    "file_url": "https://...",
    "created_at": "2024-07-17T10:00:00Z"
  }
}
```

### PUT /invitations/{id}
Update invitation

**Request:**
```json
{
  "data": {
    "bride_name": "Updated Name",
    ...
  }
}
```

**Response (200):**
```json
{
  "success": true,
  "data": { ... }
}
```

### DELETE /invitations/{id}
Delete invitation

**Response (200):**
```json
{
  "success": true,
  "message": "Invitation deleted"
}
```

---

## Draft Endpoints

### POST /drafts
Save invitation as draft

**Request:**
```json
{
  "invitation_id": "uuid",
  "name": "My Draft"
}
```

### GET /drafts
Get all user drafts

---

## Payment Endpoints

### POST /payments/create-order
Create payment order

**Request:**
```json
{
  "invitation_id": "uuid",
  "coupon_code": "SAVE20" (optional)
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "order_id": "razorpay_order_id",
    "amount": 25900, // in paise
    "currency": "INR",
    "user_id": "uuid",
    "invitation_id": "uuid"
  }
}
```

### POST /payments/verify
Verify payment

**Request:**
```json
{
  "razorpay_order_id": "order_id",
  "razorpay_payment_id": "payment_id",
  "razorpay_signature": "signature"
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Payment verified",
  "order_id": "uuid"
}
```

### GET /payments/orders
Get user's orders

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "amount": 299,
      "status": "paid",
      "payment_id": "razorpay_id",
      "invitation_id": "uuid",
      "created_at": "2024-07-17T10:00:00Z"
    }
  ]
}
```

---

## Editor Endpoints

### POST /editor/generate-preview
Generate watermarked preview

**Request:**
```json
{
  "invitation_id": "uuid"
}
```

**Response (200):**
```json
{
  "success": true,
  "preview_url": "https://...",
  "expires_in": 3600
}
```

### POST /editor/render
Start rendering final file

**Request:**
```json
{
  "invitation_id": "uuid",
  "format": "hd" // or "mobile"
}
```

**Response (202):**
```json
{
  "success": true,
  "job_id": "render_job_uuid",
  "status": "queued",
  "estimated_time": 300 // seconds
}
```

### GET /editor/render/{job_id}
Get rendering status

**Response (200):**
```json
{
  "success": true,
  "data": {
    "job_id": "uuid",
    "status": "processing", // queued, processing, completed, failed
    "progress": 45,
    "estimated_time_remaining": 150
  }
}
```

---

## Download Endpoints

### GET /downloads/{invitation_id}
Get download link

**Response (200):**
```json
{
  "success": true,
  "download_url": "https://...",
  "file_name": "invitation.mp4",
  "file_size": 52428800,
  "expires_in": 604800 // 7 days
}
```

---

## Category Endpoints

### GET /categories
Get all categories

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "name": "Wedding",
      "icon_url": "https://...",
      "template_count": 42
    }
  ]
}
```

---

## User Endpoints

### GET /users/profile
Get current user profile

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "John Doe",
    "phone": "+91-9876543210",
    "email": "john@example.com",
    "created_at": "2024-07-17T10:00:00Z",
    "total_orders": 5,
    "total_spent": 1495,
    "referral_code": "JOHN123"
  }
}
```

### PUT /users/profile
Update user profile

**Request:**
```json
{
  "name": "John Updated",
  "email": "newemail@example.com"
}
```

---

## Coupon Endpoints

### GET /coupons/validate
Validate coupon code

**Query Parameters:**
```
?code=SAVE20&amount=500
```

**Response (200):**
```json
{
  "success": true,
  "valid": true,
  "discount_percentage": 20,
  "discount_amount": 100,
  "final_amount": 400
}
```

---

## Error Responses

### 400 Bad Request
```json
{
  "success": false,
  "error": "Invalid input",
  "details": { ... }
}
```

### 401 Unauthorized
```json
{
  "success": false,
  "error": "Unauthorized",
  "message": "Please login to continue"
}
```

### 403 Forbidden
```json
{
  "success": false,
  "error": "Forbidden",
  "message": "You don't have permission"
}
```

### 404 Not Found
```json
{
  "success": false,
  "error": "Not found",
  "message": "Resource not found"
}
```

### 500 Server Error
```json
{
  "success": false,
  "error": "Server error",
  "message": "Something went wrong"
}
```

---

## Rate Limiting

- **Default Limit**: 100 requests per minute per IP
- **Auth Endpoints**: 10 requests per minute
- **Upload Endpoints**: 5 requests per hour

**Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1621424400
```
