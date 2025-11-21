# 🚀 Quick Start Guide - CPU-CBA Website

## Getting Started in 3 Steps

### Step 1: Open the Website
Simply open `index.html` in any modern web browser:
- Double-click `index.html`, or
- Right-click → Open with → Your preferred browser

### Step 2: Explore the Features
The website includes:
- **Home** - Hero section with college overview
- **About** - Background, vision, and team
- **Programs** - 6 degree programs with contact info
- **Merchandise** - Store with size guide and pre-order
- **Organizations** - 6 student organizations
- **Marketing** - Market analysis and SWOT
- **Contact** - Contact form and map

### Step 3: Customize (Optional)
To customize the website:
1. **Colors**: Edit CSS variables in `css/style.css` (lines 1-50)
2. **Content**: Edit text in `index.html`
3. **Images**: Add images to an `images/` folder and update paths

---

## 📱 Features Overview

### Navigation
- Fixed top navigation bar
- Mobile-friendly hamburger menu
- Smooth scrolling to sections
- Active section highlighting

### Interactive Elements
- **Contact Form**: Submit inquiries
- **Pre-order Button**: Merchandise ordering
- **Email Links**: Click to send emails
- **Scroll to Top**: Button appears when scrolling down

### Responsive Design
✅ Desktop (1024px+)  
✅ Tablet (768px-1024px)  
✅ Mobile (< 768px)

---

## 🎨 Customization Guide

### Change Colors
Edit `css/style.css` at the top:
```css
:root {
    --primary-color: #003366;      /* Navy Blue */
    --secondary-color: #FFD700;    /* Gold */
    --accent-color: #CC0000;       /* Red */
}
```

### Update Content
Edit `index.html` to change:
- Text content
- Email addresses
- Phone numbers
- Program descriptions
- Organization information

### Add Images
1. Create an `images/` folder
2. Add your images
3. Update image paths in `index.html`

Example:
```html
<img src="images/logo.png" alt="CPU-CBA Logo">
```

---

## 🌐 Deployment Options

### Option 1: Simple Hosting
Upload all files to any web hosting service:
- **Files to upload**: `index.html`, `css/`, `js/`, `README.md`
- **Recommended hosts**: GitHub Pages, Netlify, Vercel

### Option 2: GitHub Pages (Free)
1. Create a GitHub repository
2. Upload all files
3. Go to Settings → Pages
4. Select main branch → Save
5. Your site will be live at `username.github.io/repo-name`

### Option 3: Professional Hosting
For production use:
1. Purchase domain (e.g., cba.cpu.edu.ph)
2. Get web hosting (cPanel, Plesk, etc.)
3. Upload files via FTP/SFTP
4. Configure SSL certificate

---

## 📧 Contact Information

### All Program Contacts
- **BSA**: cpu.jpia@cpu.edu.ph
- **BSMA**: cpu.jpama@cpu.edu.ph
- **BSBA-HRM**: cpu.bmap@cpu.edu.ph
- **BSBA-FM**: cpu.jcf@cpu.edu.ph
- **BSBA-MM**: cpujma.org@gmail.com
- **Entrepreneurship**: cpu.ace@cpu.edu.ph

### General Contact
- **Email**: cba@cpu.edu.ph
- **Phone**: +63 (33) 329-1971 to 72
- **Address**: Lopez Jaena St, Jaro, Iloilo City

---

## 🔧 Technical Support

### Browser Issues?
- **Clear cache**: Ctrl+F5 (Windows) or Cmd+Shift+R (Mac)
- **Update browser**: Use latest Chrome, Firefox, Safari, or Edge
- **Check console**: F12 → Console tab for error messages

### Mobile Issues?
- Test in mobile browser's responsive mode
- Ensure viewport meta tag is present
- Check touch events are working

### Performance Tips
- Optimize images before adding
- Keep file sizes reasonable
- Use modern web browsers
- Enable browser caching

---

## ✅ Pre-Launch Checklist

Before publishing:
- [ ] Test all navigation links
- [ ] Verify all email addresses
- [ ] Check phone numbers
- [ ] Test contact form
- [ ] Review all content for accuracy
- [ ] Test on mobile devices
- [ ] Test on different browsers
- [ ] Check loading speed
- [ ] Verify responsive design
- [ ] Test all interactive features

---

## 📊 Analytics Setup (Recommended)

Add Google Analytics for visitor tracking:

1. Get Google Analytics ID
2. Add before `</head>` in `index.html`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR-GA-ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR-GA-ID');
</script>
```

---

## 🎯 Next Steps

1. **Review Content**: Double-check all information
2. **Test Thoroughly**: Try all features on different devices
3. **Get Feedback**: Share with colleagues and students
4. **Deploy**: Choose a hosting option and go live
5. **Promote**: Share on social media and email
6. **Monitor**: Track visitor analytics and feedback
7. **Update**: Keep content fresh and current

---

## 📚 Additional Resources

- **README.md**: Complete documentation
- **index.html**: Main HTML file with comments
- **css/style.css**: Styling with CSS variables
- **js/main.js**: JavaScript functionality

---

## 🏆 Success Metrics

Track these KPIs:
- Website visitors
- Contact form submissions
- Email clicks
- Program page views
- Merchandise inquiries
- Social media referrals

---

**Need Help?**  
Contact: cba@cpu.edu.ph

---

*Excellence • Integrity • Leadership*  
**CPU-CBA Website - Ready to Launch! 🚀**