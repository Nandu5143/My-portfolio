# Portfolio Deployment Guide

## 🚀 Quick Deployment Options

### Option 1: GitHub Pages (Free & Easy)
1. **Create a GitHub repository:**
   - Go to GitHub.com and create a new repository
   - Name it `portfolio` or `nandu-portfolio`
   - Make it public

2. **Upload your files:**
   - Upload all files (index.html, styles.css, script.js, README.md)
   - Commit and push to main branch

3. **Enable GitHub Pages:**
   - Go to repository Settings
   - Scroll to "Pages" section
   - Select "Deploy from a branch"
   - Choose "main" branch
   - Save

4. **Your portfolio will be live at:**
   ```
   https://yourusername.github.io/portfolio
   ```

### Option 2: Netlify (Recommended)
1. **Go to netlify.com**
2. **Drag and drop your portfolio folder** or connect GitHub
3. **Get instant deployment** with custom domain options
4. **Automatic HTTPS** and global CDN

### Option 3: Vercel
1. **Go to vercel.com**
2. **Import from GitHub** or drag and drop
3. **Automatic deployments** on every push

## 📱 Testing Your Portfolio

### Before Deployment:
1. **Open `index.html` in your browser**
2. **Test all sections:**
   - Navigation works
   - Contact form functions
   - All links are working
   - Mobile responsive

### After Deployment:
1. **Test on different devices**
2. **Check all external links**
3. **Verify contact information**

## 🔧 Customization Checklist

- [ ] Update your name (✅ Done)
- [ ] Add your photo (replace icon in hero section)
- [ ] Update project links with actual URLs
- [ ] Verify all contact information
- [ ] Test contact form
- [ ] Add more projects if needed
- [ ] Update skills percentages if needed

## 📧 Contact Form Setup

The contact form is currently set up for demonstration. To make it functional:

1. **Use a service like Formspree:**
   - Go to formspree.io
   - Create account
   - Get form endpoint
   - Update form action in HTML

2. **Or use Netlify Forms:**
   - Add `netlify` attribute to form
   - Netlify will handle submissions automatically

## 🎨 Further Customization

### Add Your Photo:
```html
<!-- Replace this in hero section -->
<div class="profile-image">
    <img src="your-photo.jpg" alt="Nagati Nandu" style="width: 100%; height: 100%; border-radius: 50%; object-fit: cover;">
</div>
```

### Add More Projects:
```html
<!-- Copy and modify project card structure -->
<div class="project-card">
    <!-- Your new project content -->
</div>
```

### Change Colors:
```css
/* Update these in styles.css */
background: linear-gradient(135deg, #your-color-1 0%, #your-color-2 100%);
```

## 🚀 Go Live!

Your portfolio is ready to impress recruiters! The modern design, responsive layout, and professional presentation will help you stand out in the job market.

**Good luck with your job search! 🎉**
