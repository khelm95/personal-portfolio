
# My Personal Portfolio

## Project Overview
This website is my personal portfolio. It includes a home page, projects page, and about/contact page. The website uses a consistent purple and lavender color palette and is designed to be responsive and accessible.

## Accessibility Improvements
- Added descriptive navigation labels to help screen reader users identify the main navigation.
- Added skip links to all three pages so keyboard users can jump directly to the main content.
- Added visible keyboard focus indicators to help users see which link or form element is selected.
- Used descriptive alt text for images.
- Checked text and background color combinations using the WebAIM Contrast Checker. The combinations tested passed WCAG AA requirements.
- Added labels, required fields, and built-in browser validation to the contact form.

## Visual Design and Gestalt Principles

### 1. Proximity
I used proximity to group related information together. The contact form labels are placed close to their input fields, making it easier for visitors to understand which information belongs in each field.

### 2. Similarity
I used similarity by keeping the same purple and lavender colors, fonts, and styling across all three pages. This creates a consistent appearance and helps visitors recognize that each page belongs to the same website.

## Contact Form
The About/Contact page includes a contact form with labeled name, email, and message fields. A fieldset and legend group the contact reason options. Required fields and email validation help users identify information that needs to be corrected.

## Accessibility Testing
I tested all three pages using WAVE after uploading my updated website to GitHub Pages. The Home, Projects, and About/Contact pages each received a 10/10 AIM score, with zero errors, zero contrast errors, and zero alerts. I also checked my text and background colors using the WebAIM Contrast Checker, and the combinations I tested passed WCAG AA requirements. I manually tested the contact form to confirm that required fields and email validation display error messages when information is missing or incorrect.

## Website Links
- GitHub Repository: https://github.com/khelm95/personal-portfolio
- Live Website: https://khelm95.github.io/personal-portfolio/

## JavaScript Interactivity

### DOM Interaction
I added a Show/Hide Projects button to my Projects page using querySelector and addEventListener. Visitors can show or hide the project list without reloading the page.

### Form Validation
I added JavaScript validation to my contact form. The form displays accessible error messages when required fields are empty or invalid. Errors disappear when the user corrects the information. A confirmation message appears when all required fields pass validation. This is a demonstration form and does not send actual messages.

### API Fetch (Bonus)
I added a Random Fun Fact feature to my Home page using the Useless Facts API and fetch(). The feature displays random facts, includes a loading message, and handles errors if the API cannot be reached.

### Keyboard Accessibility
I tested all JavaScript interactions using keyboard navigation. Buttons have visible focus indicators, and users can interact with the features without using a mouse.

## Final Portfolio Improvements

### Content Updates
- Updated the Home page with a personal introduction and featured projects.
- Replaced placeholder projects with actual projects completed throughout the course.
- Added project descriptions, technologies used, skills demonstrated, and relevant links.
- Updated the About/Contact page with my background, interests, technical skills, and future goals.
- Included information about my design and development process.

### Responsive Design Testing
I tested all three pages using the browser's developer tools to make sure the website adapts to different screen sizes.

- Small mobile: 320px
- Tablet: 768px
- Desktop layout

All three pages displayed correctly during my visual testing. I checked for overlapping content, horizontal scrolling, readable text, and properly displayed images, buttons, and navigation.

### Technologies Used
- HTML5
- CSS3
- JavaScript
- CSS Flexbox and Grid
- Google Fonts (Poppins and Lato)
- Useless Facts API
- GitHub and GitHub Pages
- Visual Studio Code

### Project Reflection
Throughout this course, I learned how to build a website from the initial wireframe to a responsive, accessible, and interactive portfolio. I developed skills in HTML, CSS, JavaScript, accessibility, responsive design, and website deployment. This project helped me understand how important it is to consider both the appearance and functionality of a website, as well as the experience of the people using it.

### Final Accessibility Verification

After completing my final portfolio updates and publishing them to GitHub Pages, I tested all three pages again using the WAVE Accessibility Evaluation Tool.

| Page | Errors | Contrast Errors | Alerts | AIM Score |
|---|---|---|---|---|
| Home | 0 | 0 | 0 | 10/10 |
| Projects | 0 | 0 | 0 | 10/10 |
| About/Contact | 0 | 0 | 0 | 10/10 |

No accessibility errors were detected by WAVE during the final evaluation. I also manually reviewed the responsive layouts to ensure the website remained readable and usable across different screen sizes.
