# Cloudinary Setup for Production Image Uploads

For production deployments, use Cloudinary instead of local file storage.

## Why Cloudinary?

- Free tier: 25GB storage, 25GB bandwidth
- Persistent storage (files don't disappear on server restart)
- Image optimization and transformations
- CDN delivery for fast loading
- No server disk space needed

## Setup Steps

### 1. Create Cloudinary Account

1. Go to https://cloudinary.com/users/register/free
2. Sign up for free account
3. Verify your email

### 2. Get Your Credentials

1. Go to Dashboard: https://cloudinary.com/console
2. Copy these values:
   - Cloud Name
   - API Key
   - API Secret

### 3. Install Cloudinary Package

```bash
cd backend
npm install cloudinary multer-storage-cloudinary
```

### 4. Update Backend Environment Variables

Add to `backend/.env`:
```env
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### 5. Update Upload Middleware

Replace `backend/middleware/upload.js` with:

```javascript
import multer from 'multer';
import { CloudinaryStorage } from 'multer-storage-cloudinary';
import { v2 as cloudinary } from 'cloudinary';

// Configure Cloudinary
cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET
});

// Configure Cloudinary storage
const storage = new CloudinaryStorage({
  cloudinary: cloudinary,
  params: {
    folder: 'ecommerce-products',
    allowed_formats: ['jpg', 'jpeg', 'png', 'webp'],
    transformation: [{ width: 1000, height: 1000, crop: 'limit' }]
  }
});

const upload = multer({
  storage: storage,
  limits: {
    fileSize: 5 * 1024 * 1024 // 5MB
  },
  fileFilter: (req, file, cb) => {
    if (file.mimetype.startsWith('image/')) {
      cb(null, true);
    } else {
      cb(new Error('Only image files are allowed'), false);
    }
  }
});

export default upload;
```

### 6. Update Product Controller

In `backend/controllers/productController.js`, change image URL handling:

```javascript
// When creating/updating product
const imageUrl = req.file ? req.file.path : product.image;
```

Cloudinary automatically provides the full URL in `req.file.path`.

### 7. Deploy with Cloudinary

Add environment variables to your hosting platform:
- Render: Settings → Environment → Add variables
- Railway: Variables tab → Add variables
- Vercel: Settings → Environment Variables

### 8. Test Upload

1. Deploy your app
2. Login as admin
3. Create/edit a product
4. Upload an image
5. Check Cloudinary dashboard to see the uploaded image

## Cloudinary Features

### Image Transformations

Automatically resize/optimize images:
```javascript
// In CloudinaryStorage params
transformation: [
  { width: 1000, height: 1000, crop: 'limit' },
  { quality: 'auto' },
  { fetch_format: 'auto' }
]
```

### Multiple Image Sizes

Create thumbnails automatically:
```javascript
params: {
  folder: 'ecommerce-products',
  transformation: [
    { width: 1000, height: 1000, crop: 'limit', quality: 'auto' }
  ]
}
```

Access different sizes:
```javascript
// Original: https://res.cloudinary.com/demo/image/upload/sample.jpg
// Thumbnail: https://res.cloudinary.com/demo/image/upload/w_200,h_200,c_fill/sample.jpg
```

### Delete Old Images

Add cleanup when updating products:
```javascript
import { v2 as cloudinary } from 'cloudinary';

// Extract public_id from Cloudinary URL
const getPublicId = (url) => {
  const parts = url.split('/');
  const filename = parts[parts.length - 1];
  return `ecommerce-products/${filename.split('.')[0]}`;
};

// Delete old image
if (product.image && product.image.includes('cloudinary')) {
  const publicId = getPublicId(product.image);
  await cloudinary.uploader.destroy(publicId);
}
```

## Cost Estimates

### Free Tier
- 25 GB storage
- 25 GB bandwidth/month
- 25 credits/month
- Perfect for small projects

### Paid Plans (if needed)
- Plus: $89/month (100GB storage, 100GB bandwidth)
- Advanced: $224/month (200GB storage, 200GB bandwidth)

## Alternative: AWS S3

If you prefer AWS S3:

1. Install: `npm install multer-s3 @aws-sdk/client-s3`
2. Configure AWS credentials
3. Update upload middleware
4. Similar setup process

See AWS S3 documentation for details.

## Troubleshooting

**Upload fails:**
- Check Cloudinary credentials are correct
- Verify environment variables are set
- Check file size limits

**Images not displaying:**
- Verify Cloudinary URL is saved correctly
- Check CORS settings in Cloudinary dashboard
- Ensure image format is supported

**Slow uploads:**
- Enable auto-optimization
- Use smaller image sizes
- Consider image compression before upload

## Resources

- Cloudinary Docs: https://cloudinary.com/documentation
- Node.js SDK: https://cloudinary.com/documentation/node_integration
- Image Transformations: https://cloudinary.com/documentation/image_transformations
