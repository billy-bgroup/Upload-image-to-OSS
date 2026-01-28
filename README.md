# Upload Image to OSS

A single-file HTML application for uploading images to Alibaba Cloud OSS (Object Storage Service).

## Features
- 🖼️ Image preview before upload
- 📝 Custom filename support
- 🔐 Secure OSS signature generation
- 🔗 Clickable public URLs on success
- 📱 Responsive design
- 🐛 Detailed error logging for debugging

## Setup

### 1. Configure Your OSS Credentials

Edit `upload.html` and replace the placeholder values (lines 131-134):

```javascript
const accessKeyId = 'REPLACE_WITH_YOUR_ACCESS_KEY_ID';
const accessKeySecret = 'REPLACE_WITH_YOUR_ACCESS_KEY_SECRET';
const bucket = 'REPLACE_WITH_YOUR_BUCKET_NAME';
const region = 'REPLACE_WITH_YOUR_REGION';
```

See `.env.example` for credential examples from n8n.

### 2. Run Locally

**Option A: Python HTTP Server (Recommended)**
```bash
cd "Upload image to OSS"
python3 -m http.server 8000
# Open http://localhost:8000/upload.html
```

**Option B: Direct in Browser**
Simply open `upload.html` directly in your browser (file:// protocol)

### 3. Upload an Image

1. Select an image file (JPG, PNG, GIF, WebP)
2. Optionally enter a custom filename
3. Click "Upload Image"
4. On success, you'll get a clickable link to your uploaded image

## Architecture

### Data Flow
```
User selects file
    ↓
Preview generated (FileReader API)
    ↓
Form submission → Convert to base64
    ↓
Generate OSS signature (HmacSHA1)
    ↓
POST to backend endpoint
    ↓
Backend handles actual OSS upload
    ↓
Return public URL
```

### Key Components

- **upload.html**: Single-file application with HTML, CSS, and JavaScript
- **Frontend Logic**: File handling, base64 encoding, signature generation
- **Backend Endpoint**: `https://new.mcmarkets.com/api/alioss-upload`
- **External Library**: CryptoJS (v4.1.1) for HMAC-SHA1 signing

## Debugging

If upload fails:

1. **Open DevTools** (F12) and check the Console tab
2. **Check error message** - displayed in red box below form
3. **Verify credentials** - ensure lines 131-134 are correctly configured
4. **Check network tab** - verify request was sent to backend endpoint
5. **Backend logs** - check backend server logs for upload details

Common issues:
- ❌ "credentials are not configured" → Update lines 131-134
- ❌ "HTTP error 403" → Verify OSS credentials
- ❌ "Invalid JSON response" → Check backend endpoint is responding

## For n8n Integration

This HTML app can be used standalone or integrated with n8n workflows. The backend endpoint expects:

```json
{
  "fileData": "base64_encoded_image",
  "fileName": "image.jpg",
  "url": "http://bucket.region.aliyuncs.com/cms/images/image.jpg",
  "publicUrl": "https://bucket.region.aliyuncs.com/cms/images/image.jpg",
  "headers": {
    "Authorization": "OSS accessKeyId:signature",
    "Date": "RFC2822_date",
    "Content-Type": "image/jpeg",
    "x-oss-object-acl": "public-read"
  }
}
```

## Technology Stack

- **Frontend**: Vanilla JavaScript (no frameworks)
- **Cryptography**: CryptoJS (HmacSHA1)
- **Cloud Storage**: Alibaba Cloud OSS
- **Signing Algorithm**: RFC 2104 HMAC-SHA1

## License

MIT
