# IT Repair Pro - Astro Website

A modern, clean website template for IT repair and technology services businesses built with Astro. Features dark mode, a blog, contact form with SMTP integration, Google Maps, and a comprehensive services/pricing page.

## Features

- 🌙 **Dark Mode Toggle** - Smooth theme switching with persistent user preference
- 📝 **Blog System** - Built with Astro Content Collections
- 📧 **Contact Form** - Email submission via SMTP (Nodemailer)
- 🗺️ **Google Maps Integration** - Show your business location
- 💰 **Services & Pricing Page** - Clean pricing tables
- 📱 **Fully Responsive** - Works great on all devices
- ⚡ **Fast & Modern** - Built with Astro for optimal performance
- 🎨 **Clean Design** - Professional appearance with smooth animations

## Pages Included

- **Home** - Landing page with features and services overview
- **Services** - Comprehensive pricing tables for all services
- **About** - Company information with Google Maps integration
- **Blog** - Article listing and individual post pages
- **Contact** - Contact form with SMTP integration

## Getting Started

### Prerequisites

- Node.js 18+
- npm, pnpm, or yarn
- SMTP email credentials (Gmail, Outlook, or other provider)

### Installation

1. **Install dependencies:**

```bash
npm install
# or
pnpm install
# or
yarn install
```

2. **Set up environment variables:**

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` and add your SMTP credentials (see configuration section below).

3. **Start the development server:**

```bash
npm run dev
```

The site will be available at `http://localhost:4321`

### Building for Production

```bash
npm run build
npm run preview
```

## Docker Deployment

This site is ready to run in a Docker container using the official Astro Docker image.

### Using Docker Compose (Recommended)

Create a `docker-compose.yml` file:

```yaml
version: '3.8'

services:
  astro:
    image: node:18-alpine
    working_dir: /app
    volumes:
      - .:/app
    ports:
      - "4321:4321"
    environment:
      - NODE_ENV=production
    env_file:
      - .env
    command: sh -c "npm install && npm run build && npm run preview -- --host"
```

Then run:

```bash
docker-compose up
```

### Using Docker CLI

```bash
# Build and run
docker run -d \
  -p 4321:4321 \
  -v $(pwd):/app \
  -w /app \
  --env-file .env \
  node:18-alpine \
  sh -c "npm install && npm run build && npm run preview -- --host"
```

### Production Docker Build

For a production deployment, create a `Dockerfile`:

```dockerfile
FROM node:18-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:18-alpine AS runtime

WORKDIR /app
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/package.json ./

ENV HOST=0.0.0.0
ENV PORT=4321
EXPOSE 4321

CMD ["node", "./dist/server/entry.mjs"]
```

Build and run:

```bash
docker build -t it-repair-pro .
docker run -d -p 4321:4321 --env-file .env it-repair-pro
```

## Configuration

### SMTP Email Setup

The contact form uses Nodemailer to send emails. You need to configure SMTP settings in your `.env` file.

#### Gmail Setup (Recommended for Testing)

1. Enable 2-factor authentication on your Google account
2. Generate an App Password: https://myaccount.google.com/apppasswords
3. Add to `.env`:

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-specific-password
SMTP_FROM=your-email@gmail.com
CONTACT_EMAIL=your-email@gmail.com
```

#### Other Email Providers

**Outlook/Office365:**
```env
SMTP_HOST=smtp-mail.outlook.com
SMTP_PORT=587
SMTP_SECURE=false
```

**Yahoo:**
```env
SMTP_HOST=smtp.mail.yahoo.com
SMTP_PORT=465
SMTP_SECURE=true
```

**SendGrid, Mailgun, Amazon SES:**
Check your provider's documentation for SMTP credentials.

### Google Maps Setup

The About page includes a Google Maps embed. You have two options:

**Option 1: Basic Embed (No API Key Required)**

The default setup uses Google Maps Embed without requiring an API key. Just update the coordinates in `src/pages/about.astro`:

```javascript
const latitude = 40.7128;  // Your business latitude
const longitude = -74.0060; // Your business longitude
```

**Option 2: Full API (More Features)**

For more control and features:

1. Get a Google Maps API key: https://developers.google.com/maps/documentation/embed/get-api-key
2. Add to `.env`:
```env
GOOGLE_MAPS_API_KEY=your-api-key
```
3. Uncomment the API version in `src/pages/about.astro`

### Customization

#### Update Business Information

Edit these files to customize for your business:

- **Company Name & Logo:** `src/layouts/Layout.astro`
- **Contact Information:** `src/pages/contact.astro` and `src/layouts/Layout.astro` (footer)
- **Services & Pricing:** `src/pages/services.astro`
- **About Page Content:** `src/pages/about.astro`
- **Location:** `src/pages/about.astro` (update coordinates)

#### Styling

The site uses CSS custom properties for easy theming. Edit `src/styles/global.css`:

```css
:root {
  --text-accent: #0066cc;  /* Change primary color */
  /* Other variables... */
}
```

#### Add Your Logo

1. Add your logo file to the `public/` directory
2. Update the logo link in `src/layouts/Layout.astro`:

```astro
<a href="/" class="logo">
  <img src="/your-logo.png" alt="Your Business" />
</a>
```

## Writing Blog Posts

Blog posts use Markdown with frontmatter metadata.

### Create a New Post

1. Create a new `.md` file in `src/content/blog/`
2. Add frontmatter and content:

```markdown
---
title: 'Your Article Title'
description: 'A brief description for SEO and previews'
pubDate: 2025-01-20
author: 'Your Name'
tags: ['tag1', 'tag2']
---

Your article content here in Markdown format.

## Headings

- Lists
- Work great

**Bold** and *italic* text supported.
```

### Frontmatter Fields

- `title`: Article title (required)
- `description`: Brief summary (required)
- `pubDate`: Publication date (required)
- `author`: Author name (optional, defaults to "IT Repair Pro Team")
- `image`: Path to header image (optional)
- `tags`: Array of tags (optional)

## Project Structure

```
/
├── public/              # Static assets
├── src/
│   ├── content/
│   │   ├── blog/       # Blog posts (Markdown)
│   │   └── config.ts   # Content collections config
│   ├── layouts/
│   │   └── Layout.astro # Main layout with nav and footer
│   ├── pages/
│   │   ├── api/
│   │   │   └── contact.ts    # Contact form API endpoint
│   │   ├── blog/
│   │   │   ├── [...slug].astro  # Individual blog posts
│   │   │   └── index.astro      # Blog listing
│   │   ├── about.astro
│   │   ├── contact.astro
│   │   ├── index.astro
│   │   └── services.astro
│   └── styles/
│       └── global.css   # Global styles
├── .env.example        # Environment variables template
├── astro.config.mjs    # Astro configuration
├── package.json
└── tsconfig.json
```

## Tech Stack

- **Framework:** [Astro](https://astro.build) 4.x
- **Styling:** Vanilla CSS with CSS Custom Properties
- **Email:** [Nodemailer](https://nodemailer.com)
- **Content:** Astro Content Collections
- **Deployment:** Node.js (SSR) with @astrojs/node adapter

## Troubleshooting

### Contact Form Not Sending Emails

1. Check your `.env` file is properly configured
2. Verify SMTP credentials are correct
3. Check console for error messages
4. Gmail users: Make sure you're using an App Password, not your regular password
5. Check your email provider's security settings

### Build Errors

```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Images Not Loading

- Make sure images are in the `public/` directory
- Reference them with `/image.jpg` (starting with `/`)

## Performance

This Astro site is optimized for performance:

- Static pages where possible
- Minimal JavaScript (only for dark mode toggle and contact form)
- No heavy frameworks on the frontend
- Optimized CSS with no unused styles
- Fast page loads with Astro's island architecture

## Support & Customization

Need help customizing this template for your business? Contact us for professional setup and customization services!

## License

This template is provided as-is for use in your IT repair business. Feel free to customize it to match your brand and services.

## Credits

Built with ❤️ using [Astro](https://astro.build)
