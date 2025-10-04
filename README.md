# Custom Water Bottles Website

A modern, responsive static website for a custom water bottle business targeting restaurants, cafés, hotels, events, and corporate offices.

## Features

- **Responsive Design**: Mobile-first design that works seamlessly on all devices
- **Modern UI**: Clean, minimal design with Tailwind CSS
- **Typography**: Playfair Display for headings, Inter for body text
- **Sections**:
  - Hero with call-to-action
  - About Us
  - Products (PET bottles, Premium glass, Event packages)
  - How It Works (3-step process)
  - Gallery showcase
  - Contact form with WhatsApp integration

## Tech Stack

- HTML5
- Tailwind CSS (via CDN)
- Vanilla JavaScript
- Google Fonts

## Deployment to Netlify

### Option 1: Drag and Drop
1. Go to [Netlify](https://app.netlify.com)
2. Drag the entire `bottle` folder into the deployment area

### Option 2: Git Deployment
1. Initialize git repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```
2. Push to GitHub/GitLab
3. Connect repository to Netlify
4. Deploy!

### Option 3: Netlify CLI
1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```
2. Deploy:
   ```bash
   netlify deploy --prod
   ```

## Local Development

Simply open `index.html` in your browser. No build process required!

## Customization

### Update Contact Information
Edit the contact section in `index.html`:
- Email: Line 365
- Phone: Line 375
- WhatsApp: Line 383

### Replace Placeholder Images
The gray placeholders can be replaced with actual images by:
1. Adding image files to an `images/` folder
2. Replacing the `<div>` placeholders with `<img>` tags

### Change Colors
Update the brand colors in the Tailwind config (lines 12-14):
```javascript
colors: {
    'brand-blue': '#0066CC',
    'brand-black': '#1a1a1a',
}
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

© 2025 CustomBottles. All rights reserved.# NEW-Bottles
