# Xander’s Website Learning Guide

Welcome to your coding journey! 🚀  
This document has everything you need to build and improve your own website: what to learn each week, where your files live, and the commands to manage your site.

---

## 📂 File Locations

- Website root:  
  `/var/www/xandrianc.com/html`

- Apache site config:  
  `/etc/apache2/sites-available/xandrianc.com.conf`

- Logs:
  - Error log → `/var/log/apache2/xandrianc.com-error.log`
  - Access log → `/var/log/apache2/xandrianc.com-access.log`

---

## 💻 Apache Commands

```bash
# Reload Apache after changes
sudo systemctl reload apache2

# Restart Apache (if needed)
sudo systemctl restart apache2


## 🔑 Git Workflow

Work on your laptop, then push changes to GitHub and pull them on the server.

# Save all changes
git add .

# Commit changes with a message
git commit -m "describe your change"

# Push changes to GitHub
git push

# On the server, update live site
git pull


## 📅 Curriculum

Week 1 — HTML Foundations
Learn: headings, paragraphs, lists, links, images, semantic tags.

Build: a homepage with your name, photo, and favorite games.
Week 2 — CSS Basics

Learn: selectors, colors, fonts, backgrounds, borders.
Build: style your homepage with a custom theme.

Week 3 — Layout with CSS
Learn: box model, flexbox basics.
Build: two-column layout (photo + text side by side).

Week 4 — Responsive Design
Learn: media queries, mobile-friendly design.
Build: make your site look good on phone and desktop.

Week 5 — Git & Workflow
Practice: edit locally, push to GitHub, pull to server.
Learn: commits, branching, rollback basics.

Week 6 — Browser Tools
Learn: inspect elements, live-edit CSS in DevTools.
Build: tweak styles live and copy changes back into code.

Week 7 — JavaScript Basics
Learn: alerts, variables, DOM manipulation.
Build: button that changes text or swaps images.

Week 8 — Mini Project
Combine HTML + CSS + JS.

Ideas:
Games collection page
Quiz with questions/answers
Image gallery with next/prev buttons

##  🎨 HTML & CSS Guides

MDN HTML basics 
https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content

MDN CSS basics 
https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content

Flexbox Froggy game 
https://flexboxfroggy.com/

Grid Garden game 
https://cssgridgarden.com/