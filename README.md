# Privacy Policy Page

A simple, professional privacy policy page that can be hosted on GitHub Pages for Meta app submissions.

## Features

- ✅ Responsive design that works on all devices
- ✅ Professional styling with modern CSS
- ✅ Comprehensive privacy policy content
- ✅ Meta app submission ready
- ✅ Easy to customize and update

## How to Host on GitHub Pages

### Option 1: Create a New Repository (Recommended)

1. **Create a new GitHub repository:**

   - Go to [GitHub](https://github.com) and click "New repository"
   - Name it something like `privacy-policy` or `app-privacy-policy`
   - Make it public
   - Don't initialize with README (we already have one)

2. **Upload the files:**

   ```bash
   # Clone the repository
   git clone https://github.com/YOUR_USERNAME/privacy-policy.git
   cd privacy-policy

   # Copy the index.html file to this directory
   # Then commit and push
   git add .
   git commit -m "Add privacy policy page"
   git push origin main
   ```

3. **Enable GitHub Pages:**

   - Go to your repository on GitHub
   - Click "Settings" tab
   - Scroll down to "Pages" section
   - Under "Source", select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"

4. **Your privacy policy will be available at:**
   ```
   https://YOUR_USERNAME.github.io/privacy-policy/
   ```

### Option 2: Add to Existing Repository

If you want to add this to an existing repository:

1. Create a new branch or folder in your existing repository
2. Add the `index.html` file
3. Enable GitHub Pages for that repository
4. The URL will be: `https://YOUR_USERNAME.github.io/REPOSITORY_NAME/`

## Customization

Before using this privacy policy, make sure to:

1. **Update contact information:**

   - Replace `privacy@yourapp.com` with your actual email
   - Add your company address and phone number
   - Update the "Last Updated" date

2. **Customize content:**

   - Modify the data collection practices to match your app
   - Update the information usage section
   - Adjust any specific features or services mentioned

3. **Legal compliance:**
   - Review the policy with a legal professional
   - Ensure compliance with applicable laws (GDPR, CCPA, etc.)
   - Update based on your specific jurisdiction requirements

## Meta App Submission

When submitting your app to Meta, use the GitHub Pages URL as your privacy policy link:

```
https://YOUR_USERNAME.github.io/privacy-policy/
```

## File Structure

```
privacy-policy/
├── index.html          # Main privacy policy page
└── README.md           # This file
```

## Browser Compatibility

This page is compatible with:

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## License

This template is provided as-is for educational and commercial use. Please customize it according to your specific needs and legal requirements.
