# Database Schema

## Entity-Relationship Diagram

```
Users
  ├─ 1:N Invitations
  ├─ 1:N Orders
  ├─ 1:N Payments
  ├─ 1:N Drafts
  └─ 1:N Reviews

Templates
  ├─ N:1 Categories
  ├─ 1:N Invitations
  ├─ 1:N Reviews
  └─ 1:N TemplateMusics

Invitations
  ├─ N:1 Users
  ├─ N:1 Templates
  ├─ 1:1 Orders
  └─ 1:N Downloads

Orders
  ├─ N:1 Users
  ├─ 1:1 Invitations
  ├─ 1:N Payments
  └─ N:1 Coupons

Payments
  ├─ N:1 Orders
  └─ N:1 Users

Coupons
  ├─ 1:N Orders
  └─ 1:N TemplateDiscounts
```

## Tables

### users
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone VARCHAR(15) NOT NULL UNIQUE,
  email VARCHAR(255) UNIQUE,
  name VARCHAR(100),
  password_hash VARCHAR(255),
  profile_picture_url VARCHAR(500),
  otp VARCHAR(6),
  otp_expires_at TIMESTAMP,
  role ENUM('user', 'admin', 'moderator') DEFAULT 'user',
  is_verified BOOLEAN DEFAULT FALSE,
  is_active BOOLEAN DEFAULT TRUE,
  language VARCHAR(10) DEFAULT 'en',
  last_login TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP,
  INDEX (phone),
  INDEX (email),
  INDEX (role)
);
```

### categories
```sql
CREATE TABLE categories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL UNIQUE,
  slug VARCHAR(100) UNIQUE,
  description TEXT,
  icon_url VARCHAR(500),
  display_order INT,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX (slug),
  INDEX (display_order)
);
```

### templates
```sql
CREATE TABLE templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  category_id UUID NOT NULL,
  type ENUM('video', 'image', 'gif', 'carousel', 'whatsapp_story', 'instagram_story', 'instagram_post', 'facebook_cover') NOT NULL,
  price DECIMAL(10, 2) DEFAULT 0,
  is_free BOOLEAN DEFAULT FALSE,
  template_url VARCHAR(500) NOT NULL,
  thumbnail_url VARCHAR(500),
  preview_url VARCHAR(500),
  duration INT, -- in seconds (for video)
  resolution VARCHAR(20), -- 1080p, 4K, etc
  editable_fields JSON, -- list of editable field configs
  default_values JSON, -- default values for fields
  languages JSON, -- supported languages
  fonts JSON, -- available fonts
  colors JSON, -- color palette
  is_published BOOLEAN DEFAULT FALSE,
  is_featured BOOLEAN DEFAULT FALSE,
  download_count INT DEFAULT 0,
  rating DECIMAL(3, 2),
  reviews_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (category_id) REFERENCES categories(id),
  INDEX (category_id),
  INDEX (type),
  INDEX (is_published),
  INDEX (is_featured)
);
```

### invitations
```sql
CREATE TABLE invitations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  template_id UUID NOT NULL,
  name VARCHAR(255),
  data JSON NOT NULL, -- user inputs and customizations
  status ENUM('draft', 'preview_generated', 'paid', 'generating', 'completed', 'failed') DEFAULT 'draft',
  file_url VARCHAR(500), -- generated file URL
  preview_url VARCHAR(500), -- watermarked preview URL
  thumbnail_url VARCHAR(500),
  file_format VARCHAR(20), -- mp4, png, gif, etc
  file_size INT, -- in bytes
  render_job_id UUID,
  render_attempts INT DEFAULT 0,
  last_render_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP, -- when download link expires
  deleted_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (template_id) REFERENCES templates(id),
  INDEX (user_id),
  INDEX (template_id),
  INDEX (status),
  INDEX (created_at)
);
```

### drafts
```sql
CREATE TABLE drafts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  invitation_id UUID,
  template_id UUID NOT NULL,
  name VARCHAR(255),
  data JSON,
  auto_saved BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (invitation_id) REFERENCES invitations(id),
  FOREIGN KEY (template_id) REFERENCES templates(id),
  INDEX (user_id),
  INDEX (updated_at)
);
```

### orders
```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  invitation_id UUID NOT NULL UNIQUE,
  amount DECIMAL(10, 2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'INR',
  coupon_id UUID,
  discount_amount DECIMAL(10, 2) DEFAULT 0,
  gst_amount DECIMAL(10, 2) DEFAULT 0,
  total_amount DECIMAL(10, 2) NOT NULL,
  payment_method VARCHAR(50), -- upi, card, net_banking, wallet
  payment_status ENUM('pending', 'completed', 'failed', 'refunded') DEFAULT 'pending',
  payment_id VARCHAR(100), -- razorpay or stripe payment ID
  order_notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  paid_at TIMESTAMP,
  expires_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (invitation_id) REFERENCES invitations(id),
  FOREIGN KEY (coupon_id) REFERENCES coupons(id),
  INDEX (user_id),
  INDEX (payment_status),
  INDEX (created_at)
);
```

### payments
```sql
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID NOT NULL,
  user_id UUID NOT NULL,
  amount DECIMAL(10, 2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'INR',
  payment_method VARCHAR(50),
  payment_gateway VARCHAR(50), -- razorpay, stripe
  gateway_payment_id VARCHAR(100),
  gateway_order_id VARCHAR(100),
  status ENUM('initiated', 'processing', 'completed', 'failed', 'refunded') DEFAULT 'initiated',
  response_data JSON, -- raw response from gateway
  verified_at TIMESTAMP,
  verified_by VARCHAR(50),
  refund_id VARCHAR(100),
  refund_amount DECIMAL(10, 2),
  refund_status VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX (order_id),
  INDEX (gateway_payment_id),
  INDEX (status)
);
```

### coupons
```sql
CREATE TABLE coupons (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  code VARCHAR(50) NOT NULL UNIQUE,
  description TEXT,
  discount_type ENUM('percentage', 'fixed') DEFAULT 'percentage',
  discount_value DECIMAL(10, 2) NOT NULL,
  max_discount_amount DECIMAL(10, 2), -- for percentage discounts
  min_purchase_amount DECIMAL(10, 2) DEFAULT 0,
  max_uses INT,
  current_uses INT DEFAULT 0,
  valid_from TIMESTAMP,
  valid_to TIMESTAMP,
  is_active BOOLEAN DEFAULT TRUE,
  created_by UUID,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX (code),
  INDEX (is_active)
);
```

### downloads
```sql
CREATE TABLE downloads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  invitation_id UUID NOT NULL,
  download_url VARCHAR(500),
  file_type VARCHAR(20),
  downloaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  ip_address VARCHAR(45),
  user_agent TEXT,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (invitation_id) REFERENCES invitations(id),
  INDEX (user_id),
  INDEX (downloaded_at)
);
```

### reviews
```sql
CREATE TABLE reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  template_id UUID NOT NULL,
  rating INT CHECK (rating >= 1 AND rating <= 5),
  review_text TEXT,
  helpful_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (template_id) REFERENCES templates(id),
  INDEX (template_id),
  INDEX (rating)
);
```

### render_jobs
```sql
CREATE TABLE render_jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  invitation_id UUID NOT NULL,
  user_id UUID NOT NULL,
  status ENUM('queued', 'processing', 'completed', 'failed') DEFAULT 'queued',
  progress INT DEFAULT 0,
  priority INT DEFAULT 5,
  worker_id VARCHAR(100),
  error_message TEXT,
  output_url VARCHAR(500),
  estimated_completion_time TIMESTAMP,
  started_at TIMESTAMP,
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (invitation_id) REFERENCES invitations(id),
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX (status),
  INDEX (priority),
  INDEX (created_at)
);
```

### wishlists
```sql
CREATE TABLE wishlists (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  template_id UUID NOT NULL,
  added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (template_id) REFERENCES templates(id),
  UNIQUE(user_id, template_id),
  INDEX (user_id)
);
```

### template_musics
```sql
CREATE TABLE template_musics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  template_id UUID NOT NULL,
  music_name VARCHAR(255),
  music_url VARCHAR(500) NOT NULL,
  duration INT, -- in seconds
  artist_name VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (template_id) REFERENCES templates(id),
  INDEX (template_id)
);
```

### analytics
```sql
CREATE TABLE analytics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_type VARCHAR(100),
  user_id UUID,
  template_id UUID,
  invitation_id UUID,
  data JSON,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX (event_type),
  INDEX (user_id),
  INDEX (created_at)
);
```

### settings
```sql
CREATE TABLE settings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  setting_key VARCHAR(255) UNIQUE NOT NULL,
  setting_value TEXT,
  data_type VARCHAR(50), -- string, int, boolean, json
  description TEXT,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX (setting_key)
);
```

## Indexes Strategy

- **Foreign Keys**: Always indexed for JOIN performance
- **Status Fields**: Indexed for filtering queries
- **Timestamps**: Indexed for sorting and range queries
- **User IDs**: Indexed for multi-tenant queries
- **Search Fields**: Indexed with FULLTEXT for search optimization

## Data Retention

- **Drafts**: 90 days of inactivity
- **Download Links**: 7 days expiration
- **OTP**: 10 minutes
- **Invitations**: User can delete anytime
- **Payments**: Retained indefinitely for compliance
- **Logs**: 1 year retention for analytics

## Backup Strategy

- Daily incremental backups
- Weekly full backups
- Cross-region replication
- Point-in-time recovery enabled
