# Deployment Guide

This guide provides several options for deploying your Robot Impact Report project to a personal server or hosting platform.

## Option 1: Traditional Web Hosting (FTP/SFTP)

1. **Prepare Files**:
   - Ensure all project files are in the robotproject directory
   - The main files needed are:
     - `index.html` (main page)
     - `style.css` (styling)
     - `robot_report_en.md` and `robot_report_ko.md` (reports)
     - `images/` directory with all images

2. **Upload Files**:
   - Use an FTP client (FileZilla, WinSCP) or your hosting provider's file manager
   - Upload all files to your web server's public directory (usually `public_html`, `www`, or `htdocs`)
   - Maintain the same directory structure

3. **Configure Server**:
   - Ensure your web server is configured to serve static files
   - If using Apache, you may need to enable `.htaccess` for proper MIME type handling
   - For Nginx, ensure `try_files` directive is properly configured

## Option 2: GitHub Pages (Free)

1. **Create Repository**:
   - Go to GitHub and create a new repository (e.g., `robot-report`)
   - Initialize with a README if you like

2. **Upload Files**:
   - Clone the repository to your local machine
   - Copy all files from robotproject directory to the repository folder
   - Commit and push to GitHub

3. **Enable GitHub Pages**:
   - Go to your repository settings
   - Scroll down to "Pages" section
   - Under "Source", select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"
   - Your site will be available at `https://username.github.io/repository-name/`

## Option 3: Netlify (Free)

1. **Sign Up**:
   - Visit netlify.com and sign up for an account

2. **Deploy**:
   - Drag and drop your robotproject folder to the deployment area
   - Netlify will automatically deploy your site
   - You'll get a temporary URL (e.g., `random-words.netlify.app`)

3. **Custom Domain** (Optional):
   - In site settings, go to "Domain management"
   - Add your custom domain
   - Follow DNS configuration instructions

## Option 4: Vercel (Free)

1. **Sign Up**:
   - Visit vercel.com and sign up for an account

2. **Deploy**:
   - Install Vercel CLI: `npm install -g vercel`
   - Navigate to your robotproject directory
   - Run `vercel` and follow the prompts
   - Your site will be deployed with a temporary URL

## Option 5: Local Network Sharing

1. **Using Python**:
   - Open command prompt
   - Navigate to the robotproject directory:
     ```
     cd C:\Users\jihui\OneDrive\Desktop\robotproject
     ```
   - Start the server:
     ```
     python -m http.server 8000
     ```
   - Find your IP address:
     ```
     ipconfig
     ```
   - Access from other devices on the same network using:
     `http://YOUR_IP_ADDRESS:8000`
     (Replace YOUR_IP_ADDRESS with your actual IP address)

2. **Using Node.js**:
   - If you have Node.js installed, you can use:
     ```
     npx serve
     ```
   - This will start a local server with a shareable URL

## Troubleshooting

1. **Images Not Loading**:
   - Ensure all image files are in the `images/` directory
   - Check file extensions match what's referenced in HTML
   - Verify file permissions on your server

2. **CSS Not Applied**:
   - Check that `style.css` is in the root directory
   - Verify the link tag in `index.html` points to the correct location
   - Check browser developer tools for 404 errors

3. **Reports Not Displaying**:
   - Ensure `robot_report_en.md` and `robot_report_ko.md` are in the root directory
   - Check browser console for JavaScript errors

## Maintenance

1. **Updating Content**:
   - Edit the markdown files directly
   - Re-upload to your server
   - Clear browser cache if changes don't appear immediately

2. **Adding Images**:
   - Add new images to the `images/` directory
   - Update `image_descriptions.txt` with new image descriptions
   - If needed, update the HTML to include new images in the gallery

3. **Backup**:
   - Keep a copy of all files in a separate location
   - Consider using version control (Git) for tracking changes