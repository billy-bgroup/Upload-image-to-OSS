# Copilot Instructions for Upload Image to OSS

## Project Overview
A single-file HTML application for uploading images to Alibaba Cloud OSS (Object Storage Service). The app provides a user-friendly interface with image preview and custom naming functionality, communicating with a backend endpoint for secure credential handling.

## Architecture & Key Components

### Frontend Structure
- **upload.html** (single file): Contains all HTML, CSS, and JavaScript
  - UI Layer: Form with file input, preview, and custom filename field
  - Client Logic: File handling, base64 conversion, OSS parameter generation
  - Backend Integration: Fetch request to `https://new.mcmarkets.com/api/alioss-upload`

### Critical Data Flow
1. User selects image file → Preview generated via FileReader API
2. User submits form → File converted to base64
3. OSS upload parameters generated (signature, authorization header)
4. POST request sent to backend with parameters and base64 data
5. Backend handles actual OSS upload with credentials
6. Response path/URL returned to user

## Important Patterns & Conventions

### Configuration Management
- **Placeholder credentials** (lines 131-134): `accessKeyId`, `accessKeySecret`, `bucket`, `region` must be replaced
- Pattern: Configuration stored directly in script (not ideal for production—consider environment variables for enhancements)

### File Handling
- **Base64 encoding**: Required for JSON transmission (line 254: strip "data:image/*;base64," prefix)
- **Extension handling**: Auto-appends original extension if custom name lacks one (lines 166-169)
- **Content-Type mapping**: File extension → MIME type (lines 237-248)

### OSS Authentication
- **Signature algorithm**: HmacSHA1 (line 229), requires CryptoJS library
- **Object path convention**: `cms/images/{fileName}` (line 222)
- **Required headers**: Authorization, Date, Content-Type, x-oss-object-acl (set to "public-read")

### External Dependencies
- **CryptoJS** (v4.1.1): CDN-loaded for HMAC-SHA1 signing (line 302)
- No build tools or package managers required

## Developer Workflows

### Testing/Running
- Open `upload.html` directly in browser (no build step required)
- Configure credentials in script before use (lines 131-134)
- Browser DevTools console shows fetch errors and validation logs

### Common Customizations
- **Change OSS path**: Modify line 222 (`cms/images/` prefix)
- **Add file type restrictions**: Update line 115 `accept="image/*"` 
- **Modify styling**: Edit `<style>` block (lines 7-77)
- **Change backend endpoint**: Update line 275 URL

## Integration Notes
- Backend endpoint at `https://new.mcmarkets.com/api/alioss-upload` expects:
  - JSON body with: `fileData` (base64), `fileName`, `url`, `publicUrl`, `headers` object
  - Returns: JSON with `path` or `publicUrl` properties
- CORS must be properly configured on backend or browser will block requests
- Date header must be valid UTC format for OSS signature validation

## Debugging Tips
- Check browser console for fetch errors and network activity
- Verify HmacSHA1 signature generation (CryptoJS dependency must load first)
- Validate OSS credentials and region format in configuration
- Ensure backend properly handles base64 data and returns expected JSON structure
