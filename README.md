# Sumukha's Portfolio

A modern, responsive portfolio website built with HTML, CSS, and JavaScript. Showcase your projects, skills, and professional experience as an aspiring Business Analyst.

## 📁 Project Structure

```
portfolio/
├── index.html           # Main HTML file
├── styles.css          # Main stylesheet
├── script.js           # JavaScript functionality
├── assets/
│   └── resume.pdf      # Your resume (add your file here)
└── README.md           # This file
```

## 🎨 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with smooth animations
- **Sections**:
  - Hero/Home - Eye-catching introduction
  - About - Professional summary and quick stats
  - Projects - Featured projects with descriptions (⭐ Primary focus)
  - Skills - Technical skills with progress bars + Soft skills showcase
  - Blog - Coming soon section for articles
  - Contact - Multiple ways to get in touch
  - Social Links - GitHub, LinkedIn, Twitter integration

- **Interactive Elements**:
  - Smooth scrolling navigation
  - Mobile hamburger menu
  - Hover animations
  - Scroll animations for cards
  - Active nav link highlighting

## 🚀 Getting Started

### 1. **Customize Your Information**

Open `index.html` and update these sections:

**Hero Section:**
```html
<h1>Hi, I'm [Your Name]</h1>
<p class="hero-subtitle">Aspiring Business Analyst | Your Tagline</p>
```

**About Section:**
- Replace the about text with your bio
- Update the stats (Projects count, Years, Skills count)
- Add link to your resume in `assets/resume.pdf`

**Projects Section:**
- Update the 4 project cards with your actual projects
- Change project titles, descriptions, tags, and highlights
- Update project links to your actual project URLs

**Skills Section:**
- Modify technical skills and proficiency levels
- Customize soft skills to match your strengths
- Adjust skill percentages in the `style="width: XX%"` attributes

**Contact Section:**
```html
<a href="mailto:your.email@example.com">your.email@example.com</a>
<a href="tel:+1234567890">+1 (234) 567-890</a>
<p>Your City, Your Country</p>
```

**Social Links:**
- Update GitHub, LinkedIn, and Twitter URLs
- Add more social links if needed

### 2. **Add Your Resume**

1. Create an `assets` folder in your portfolio directory
2. Add your resume as `resume.pdf` in that folder

```
portfolio/
└── assets/
    └── resume.pdf
```

### 3. **View Your Portfolio**

Simply open `index.html` in your browser:
- Double-click `index.html`, or
- Right-click → Open with → Your preferred browser, or
- Use a local server (see below for better experience)

### 4. **Optional: Run with Local Server**

For the best experience with smooth navigation, use a local server:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js (with http-server):**
```bash
npm install -g http-server
http-server
```

Then visit `http://localhost:8000` in your browser.

## 🎯 Customization Tips

### Change Color Scheme
Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #2563eb;        /* Main blue */
    --secondary-color: #1e40af;      /* Dark blue */
    --accent-color: #f59e0b;         /* Orange accent */
    --text-dark: #1f2937;            /* Dark text */
    --text-light: #6b7280;           /* Light text */
    --bg-light: #f9fafb;             /* Light background */
}
```

### Add More Projects
Duplicate a project card in the HTML and modify:

```html
<div class="project-card">
    <div class="project-header">
        <h3>Your Project Title</h3>
        <span class="project-tag">Category</span>
    </div>
    <p class="project-description">Your description here</p>
    <div class="project-highlights">
        <span>Skill 1</span>
        <span>Skill 2</span>
    </div>
    <div class="project-links">
        <a href="your-link" class="project-link">View Details</a>
    </div>
</div>
```

### Enable Blog Section
Once you start writing articles, update the blog section:

```html
<section id="blog" class="blog">
    <div class="container">
        <h2 class="section-title">Latest Articles</h2>
        <!-- Add your blog posts here -->
    </div>
</section>
```

## 📱 Responsive Breakpoints

The portfolio is optimized for:
- Desktop: 1200px and above
- Tablet: 768px - 1199px
- Mobile: Below 768px

## 🔗 Important Links to Update

1. **Hero Section**: GitHub and LinkedIn buttons
2. **About Section**: Resume PDF link and GitHub profile
3. **Contact Section**: 
   - Email address
   - Phone number
   - City/Country
4. **Social Links**: All social media profiles

## 💡 Next Steps

1. ✅ Customize all personal information
2. ✅ Add your project details and links
3. ✅ Update your skills section
4. ✅ Add your resume PDF
5. ⭐ Deploy to GitHub Pages, Netlify, or Vercel (all free!)

## 🚀 Deployment Options

### GitHub Pages (Free)
1. Push to GitHub repo named `username.github.io`
2. Visit `https://username.github.io`

### Netlify (Free)
1. Drag and drop your folder to Netlify.com
2. Get instant live URL

### Vercel (Free)
1. Import project from GitHub
2. Deploy with one click

## 📧 Contact & Support

Update the contact section with your email and phone for interested recruiters and collaborators to reach you easily.

---

**Good luck with your portfolio! Remember to update it regularly with new projects and achievements! 🎉**

