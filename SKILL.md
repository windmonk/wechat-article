---
name: wechat-article
description: Create, edit, and publish WeChat Official Account articles with optimized HTML layout, image management, and professional styling. Use when: (1) Creating new WeChat article drafts, (2) Optimizing article layout and typography, (3) Managing article images and cover photos, (4) Publishing or updating existing drafts
---

# WeChat Article Creator

Create, optimize, and publish WeChat Official Account articles with professional HTML styling and responsive design.

## Prerequisites

Ensure WeChat Official Account MCP is configured:
```bash
mcp_wechat-official-account_wechat_auth --action configure --appId <APPID> --appSecret <APPSECRET>
```

## Quick Start

### 1. Prepare Content Structure

```bash
# Create article content file
write_file article_content.html
```

### 2. Upload Images

Use images from Unsplash or other sources. Recommended size:
- **Cover image**: 900×383px (2.35:1 ratio)
- **Inline images**: 900×500px (16:9 ratio) or smaller

```bash
# Download image
curl -L "https://source.unsplash.com/900x383/?technology,business" -o /tmp/cover.jpg

# Upload as thumbnail (for cover)
mcp_wechat-official-account_wechat_permanent_media --action add --type thumb --filePath /tmp/cover.jpg

# Or upload as inline image
mcp_wechat-official-account_wechat_upload_img --filePath /tmp/image.jpg
```

### 3. Create Article Draft

```bash
mcp_wechat-official-account_wechat_draft --action add --articles '[
  {
    "title": "Article Title",
    "author": "",  # Empty to use default WeChat account name
    "digest": "Article summary for share preview",
    "content": "<html>...</html>",
    "thumbMediaId": "THUMBNAIL_MEDIA_ID",
    "showCoverPic": 1
  }
]'
```

## Article Structure Best Practices

### HTML Template

See [assets/article-template.html](assets/article-template.html) for a complete, optimized template with:
- Responsive design
- Visual hierarchy (h1, h2, h3)
- Proper spacing and margins
- Color-coded sections
- Mobile-optimized typography

### Visual Hierarchy

| Element | Style | Purpose |
|---------|-------|---------|
| H1 (Main Title) | 24px bold, blue left border | Article main heading |
| H2 (Section Title) | 22px bold, blue left border | Major sections |
| H3 (Subsection Title) | 18px blue bold, bottom border | Subsections |
| Body Text | 16px, 1.9 line-height | Main content |
| Lists | 16px, proper indentation | Bullet/numbered lists |

### Typography Guidelines

- **Font**: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif`
- **Line height**: 1.8-1.9 for body text
- **Paragraph spacing**: 24px margin-bottom
- **Section separators**: 2px gray horizontal line (`<hr>`)

## Image Management

### Image Placement Strategy

```
Article Structure:
├── Cover Image (thumbnailMediaId)
├── Introduction
├── Image 1 (intro illustration)
├── Section 1
├── Image 2 (section illustration)
├── Section 2
├── Image 3 (concept visualization)
└── Conclusion
```

### Image Caption Format

```html
<div style="text-align: center; margin: 30px 0;">
  <img src="IMAGE_URL" alt="description" style="max-width: 100%; border-radius: 8px;">
  <p style="font-size: 12px; color: #999; margin-top: 8px;">▲ Caption text here</p>
</div>
```

### Suggested Image Sources

- **Unsplash**: High-quality free images
- **Pexels**: Free stock photos and videos
- **Pixabay**: Royalty-free images

Search terms for business/tech articles:
- `technology,business,teamwork`
- `meeting,office,collaboration`
- `innovation,digital,future`

## Color System

### Primary Palette

```css
--primary-blue: #2196F3;      /* Main headings, highlights */
--accent-purple: #667eea;     /* Gradients, emphasis */
--success-green: #4caf50;     /* Positive content */
--warning-orange: #ff9800;    /* Important notes */
--danger-red: #f44336;        /* Alerts, negative content */
```

### Background Shades

```css
--bg-light-blue: #f5f8ff;    /* Blue-themed cards */
--bg-light-red: #fff5f5;     /* Red-themed cards */
--bg-light-yellow: #fff9e6;  /* Yellow-themed cards */
--bg-light-green: #e8f5e9;   /* Green-themed cards */
--bg-gray: #f9f9f9;          /* Table alternate rows */
```

## Common Patterns

### Section Header with Separator

```html
<h2 style="font-size: 22px; color: #1a1a1a; font-weight: bold; margin-top: 40px; margin-bottom: 20px; padding-bottom: 10px; border-left: 5px solid #2196F3; padding-left: 15px;">
  Section Title
</h2>
```

### Card-style Content Block

```html
<div style="margin: 25px 0; padding: 20px; background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%); border-radius: 8px; border: 1px solid #667eea;">
  <h3 style="font-size: 18px; color: #667eea; font-weight: bold; margin-top: 0; margin-bottom: 15px; padding-bottom: 10px; border-bottom: 2px solid #667eea;">
    Card Title
  </h3>
  <p style="font-size: 16px; line-height: 1.9; margin-bottom: 0; color: #333;">
    Card content here...
  </p>
</div>
```

### Highlighted Quote

```html
<p style="font-size: 16px; line-height: 1.9; text-align: justify; padding: 20px; background-color: #fff9e6; border-left: 5px solid #ff9800; border-radius: 4px;">
  <strong>Key Insight:</strong> Important quote or takeaway here...
</p>
```

### Styled Table

```html
<table style="width: 100%; border-collapse: collapse; margin: 30px 0; font-size: 15px; line-height: 1.8;">
  <thead>
    <tr style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white;">
      <th style="border: 1px solid #ddd; padding: 15px; text-align: left; font-weight: bold;">Column 1</th>
      <th style="border: 1px solid #ddd; padding: 15px; text-align: left; font-weight: bold;">Column 2</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #f9f9f9;">
      <td style="border: 1px solid #ddd; padding: 15px;">Cell 1</td>
      <td style="border: 1px solid #ddd; padding: 15px;">Cell 2</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ddd; padding: 15px;">Cell 3</td>
      <td style="border: 1px solid #ddd; padding: 15px;">Cell 4</td>
    </tr>
  </tbody>
</table>
```

## Publishing Workflow

### Complete Article Creation Process

```bash
# 1. Get fresh access token
mcp_wechat-official-account_wechat_auth --action get_token

# 2. Download and upload images (3-5 recommended)
curl -L "URL" -o /tmp/img1.jpg
mcp_wechat-official-account_wechat_upload_img --filePath /tmp/img1.jpg

# 3. Upload cover thumbnail
mcp_wechat-official-account_wechat_permanent_media --action add --type thumb --filePath /tmp/cover.jpg

# 4. Create article HTML (use template from assets/)
# Edit article_content.html...

# 5. Create draft
mcp_wechat-official-account_wechat_draft --action add --articles '[...]'

# 6. Verify draft
mcp_wechat-official-account_wechat_draft --action get --mediaId <DRAFT_ID>

# 7. Publish (when ready)
mcp_wechat-official-account_wechat_publish --action submit --mediaId <DRAFT_ID>

# 8. Check publish status
mcp_wechat-official-account_wechat_publish --action get --publishId <PUBLISH_ID>
```

## Troubleshooting

### Image Upload Issues

- **Error**: "Invalid file format"
  - Solution: Ensure images are JPG or PNG, max 2MB
- **Error**: "Thumbnail size incorrect"
  - Solution: Use 900×383px (2.35:1) for cover thumbnails

### Draft Creation Issues

- **Error**: "Content length exceeds limit"
  - Solution: Split into multiple articles or reduce content
- **Error**: "Invalid HTML format"
  - Solution: Validate HTML and ensure proper tag closing

### Layout Issues

- **Text too dense**: Increase paragraph spacing to 24px
- **Hierarchy unclear**: Add colored left borders to headers
- **Images misaligned**: Use `text-align: center` wrapper with margin

## Advanced Tips

1. **Preview Before Publishing**: Always verify draft content in WeChat dashboard
2. **Mobile Optimization**: Test layout on mobile screens (max-width: 100% on images)
3. **SEO Considerations**: Include relevant keywords in title and digest
4. **Call-to-Action**: Add CTA at end of articles for engagement
5. **Image Alt Text**: Always include descriptive alt text for accessibility

## Resources

- **WeChat API Docs**: https://developers.weixin.qq.com/doc/offiaccount/Getting_Started/Overview.html
- **HTML Template**: [assets/article-template.html](assets/article-template.html) - Copy-paste ready optimized template
