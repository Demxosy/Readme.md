Act as an expert Full-Stack Developer, Senior UI/UX Designer, Supabase Database Architect, Cybersecurity Specialist, and Modern Frontend Engineer.

Build a complete, dynamic, responsive, database-integrated website based on the topic provided below.

1. PROJECT TOPIC

Website / Project Name: [ENTER PROJECT NAME]

Assigned Topic: [ENTER HACKATHON TOPIC HERE]

Problem Statement: [ENTER TOPIC OR PROBLEM STATEMENT HERE]

Additional Requirements: [ENTER ANY ADDITIONAL REQUIREMENTS HERE]

Build the entire website according to the entered topic. All website pages, features, content, navigation, database tables, and functionalities must be relevant to the topic.

Do not add generic placeholder content or unnecessary sections.

2. TECHNOLOGY STACK

Use the following technologies:

Frontend:

- HTML5
- CSS3 (modern CSS)
- JavaScript (ES6+)
- Vue.js 3
- Vue Router
- Bootstrap 5
- Tailwind CSS (optional, only when beneficial)

Backend:

- Supabase Authentication
- Supabase PostgreSQL Database
- Supabase Row Level Security (RLS)
- Supabase Storage
- Supabase Edge Functions when required.

Development:

- Vite
- Modular and reusable components
- Clean and maintainable architecture.

Integrate Supabase properly. Do not create a frontend-only demonstration or fake authentication system.

3. PREMIUM UI/UX DESIGN SYSTEM

Create a sophisticated interface combining:

Pure Liquid Glass + Claymorphism + Organic Glassmorphism.

The design must feel premium, futuristic, elegant, interactive, and visually distinctive.

A. Liquid Glass Design

Implement:

- High transparency.
- Thick glass-like depth.
- Realistic backdrop blur.
- Saturation and brightness enhancement.
- Specular highlights.
- Layered glass reflections.
- Chromatic aberration.
- Rainbow-refraction-inspired edges.
- Subtle light distortion.
- Smooth translucent surfaces.
- Organic glass shapes.
- Fluid hover interactions.
- Layered depth and realistic shadows.

B. Claymorphism Integration

Blend claymorphism into liquid glass through:

- Soft extruded surfaces.
- Rounded organic shapes.
- Multi-layered shadows.
- Soft inner highlights.
- Tactile-looking buttons.
- Elevated cards.
- Subtle 3D depth.
- Smooth pressed states.

Maintain a consistent balance between transparent glass and soft clay surfaces.

C. Reusable CSS Classes

Create reusable classes:

- ".liquid-glass"
- ".glass-card"
- ".glass-navbar"
- ".glass-button"
- ".glass-modal"
- ".glass-panel"
- ".clay-card"
- ".clay-button"
- ".liquid-highlight"
- ".glass-background"

Use modern CSS features:

- "backdrop-filter"
- "-webkit-backdrop-filter"
- "filter"
- "box-shadow"
- "mix-blend-mode"
- "isolation"
- "mask-image"
- CSS gradients
- CSS custom properties
- SVG filters
- "feDisplacementMap" where appropriate.

Implement realistic-looking edge lighting using inset and outer shadows.

Use layered gradients or SVG filters to simulate chromatic aberration.

Do not rely on backdrop blur alone to imitate physical refraction.

D. Liquid Animations

Implement:

- Organic border-radius morphing.
- Subtle floating effects.
- Smooth hover transitions.
- Glass ripple-inspired effects.
- Interactive button animations.
- Animated gradients.
- Scroll-based reveal animations.
- Subtle 3D card interactions.
- Smooth navigation transitions.

Respect "prefers-reduced-motion".

E. Colour Theme

Follow this exact colour distribution:

- 50% Grey
- 30% Blue
- 10% Maroon
- 10% Reddish Pink

Use the colours intelligently throughout the website.

Grey should form the primary neutral foundation, blue should establish the main visual identity, and maroon and reddish pink should provide selective accents.

Create a consistent CSS colour-variable system.

Ensure proper readability, contrast, and accessibility.

F. Performance Optimization

- Optimize backdrop-filter usage.
- Avoid excessive blur layers.
- Use lightweight animations.
- Compress images.
- Lazy-load images where appropriate.
- Reduce unnecessary JavaScript.
- Provide mobile-friendly glass effects.
- Avoid excessive DOM elements.
- Use simpler effects on low-powered devices.

4. WEBSITE PAGES

Create a complete multi-page website.

Main Website

1. Home Page
2. About Page
3. [CUSTOM PAGE 1]
4. [CUSTOM PAGE 2]
5. [CUSTOM PAGE 3]
6. [CUSTOM PAGE 4]
7. [CUSTOM PAGE 5]
8. [CUSTOM PAGE 6]
9. [CUSTOM PAGE 7]
10. [CUSTOM PAGE 8]
11. Support Page
12. Contact Page
13. Public Login and Registration Page
14. Custom 404 Error Page

Customize the pages according to the assigned hackathon topic.

Do not leave blank pages or unfinished navigation links.

5. PUBLIC USER AUTHENTICATION

Create a dedicated public login and registration system using Supabase Authentication.

Public User Features

- User registration.
- Email and password login.
- Email verification.
- Forgot password.
- Password reset.
- Session persistence.
- Logout.
- Profile management.

Public User Permissions

Unauthenticated visitors can browse permitted public pages.

Authenticated users can:

- Comment on content.
- Use protected support functionality.
- Submit contact requests.
- Access their permitted account features.

Require public authentication before allowing comments and protected support/contact submissions.

Validate all inputs and provide appropriate success and error messages.

6. SEPARATE ADMIN PANEL

Create an entirely separate admin panel independent of the main public-facing website.

Suggested routes:

"/admin/login"

"/admin/dashboard"

The admin login must not appear in public navigation, public registration, or the public account interface.

Admin Authentication and Security

Implement:

- Dedicated admin login.
- Secure administrator account creation.
- Admin role verification.
- Protected admin routes.
- Secure session handling.
- Administrator logout.
- Unauthorized access handling.

Critical security requirements:

1. Public users must never be able to register themselves as administrators.
2. Public registration must never assign administrator privileges.
3. Admin account creation must use a trusted server-side setup process or secure Edge Function.
4. Use Supabase RLS policies for database-level access control.
5. Verify administrator permissions for protected operations.
6. Do not rely only on hidden URLs or frontend route guards.
7. Never expose Supabase service-role keys in frontend JavaScript.
8. Public users must not read, modify, or delete administrator-only records.
9. Protect administrator operations against unauthorized requests.

Admin Dashboard Features

Include the following management capabilities:

- Dashboard overview.
- Website analytics.
- User management.
- Content management.
- Create, edit and delete content.
- Publish and unpublish content.
- Page management.
- Image and media management.
- Supabase Storage integration.
- Comment moderation.
- Support request management.
- Contact message management.
- Announcement management.
- Website settings.
- Admin profile management.
- Activity logs.
- Secure logout.

Every admin dashboard feature must be functional and connected to the appropriate backend operations.

7. SUPABASE DATABASE INTEGRATION

Configure genuine Supabase integration.

Create appropriate PostgreSQL tables according to the website's functionality.

Suggested tables:

- "profiles"
- "user_roles"
- "posts"
- "comments"
- "support_requests"
- "contact_messages"
- "announcements"
- "site_settings"
- "activity_logs"

Modify the database structure according to the actual topic.

Implement:

- Primary keys.
- Foreign keys.
- Appropriate relationships.
- Timestamps.
- Constraints.
- Indexes.
- Row Level Security.
- Secure access policies.
- Input validation.

Provide complete SQL setup scripts or migrations.

Use Supabase Storage for images and other required media.

Create an ".env.example" file containing:

"VITE_SUPABASE_URL"

"VITE_SUPABASE_ANON_KEY"

Use the appropriate Supabase publishable key if applicable.

Never expose private keys, database passwords, or service-role credentials.

8. TEAM LOGO AND BRANDING

Create an original, professional logo for:

TEAM BScIT

Design requirements:

- Modern technology-inspired identity.
- Professional appearance.
- Grey, blue, maroon and reddish-pink colour palette.
- Suitable for website navbar.
- Suitable for favicon.
- Suitable for admin dashboard.
- Responsive logo sizing.
- Clickable logo linking to the homepage.

Team Information

Team Name: Team BScIT

Members:

- Sonali
- Aparna
- Subhojeet
- Shubhankar
- Tarun

Contact Information

Instagram 1:
https://www.instagram.com/team.bscit?evlk=ZG56M3JhcXdjcTh1

Instagram 2:
https://www.instagram.com/demxosy?jplx=Z29pM2QxaGdtNWQ0

Email:
demxosy@gmail.com

Make all social media links clickable and use a functional "mailto:" link for email.

9. CONTACT AND SUPPORT SYSTEM

Create dedicated Contact and Support pages.

Contact Page

- Contact form.
- Name and email fields.
- Subject and message fields.
- Input validation.
- Supabase database integration.
- Success and error notifications.
- Admin-side message management.

Support Page

- Support request submission.
- Query categories.
- Request descriptions.
- Submission status.
- User-specific request history.
- Admin-side support management.

Require login for protected submission features.

10. RESPONSIVE DESIGN

Make every page completely mobile-friendly.

Support:

- Android smartphones.
- iPhones.
- Tablets.
- Laptops.
- Desktop screens.

Implement:

- Responsive navigation.
- Mobile hamburger menu.
- Responsive grids.
- Responsive forms.
- Responsive admin dashboard.
- Touch-friendly controls.
- Proper typography.
- Flexible layouts.
- No horizontal overflow.

Use modern CSS media queries and responsive layouts.

11. WEBSITE OPTIMIZATION AND QUALITY CHECKLIST

Implement and verify all of the following:

[ ] Remove horizontal scrolling.

[ ] Find and fix broken links.

[ ] Add a responsive mobile menu.

[ ] Add a favicon.

[ ] Fix all page titles.

[ ] Add SEO meta descriptions.

[ ] Fix footer links.

[ ] Add a custom 404 page.

[ ] Fix the copyright year dynamically.

[ ] Compress and optimize images.

[ ] Fix broken buttons.

[ ] Add success messages.

[ ] Add error messages.

[ ] Remove placeholder text.

[ ] Remove unused navigation.

[ ] Fix mobile overflow.

[ ] Make the logo clickable.

[ ] Make email addresses clickable.

[ ] Make every page mobile optimized.

[ ] Verify public registration.

[ ] Verify public login and logout.

[ ] Verify password reset.

[ ] Verify administrator login.

[ ] Verify administrator account creation security.

[ ] Verify database RLS policies.

[ ] Verify unauthorized admin access is blocked.

[ ] Verify CRUD operations.

[ ] Verify image uploads.

[ ] Verify contact and support forms.

[ ] Check browser console errors.

[ ] Check accessibility and keyboard navigation.

[ ] Verify no private credentials are exposed.

12. CODE STRUCTURE

Use a professional, modular project structure.

Suggested structure:

project/
│
├── public/
│   ├── favicon.ico
│   ├── logo.svg
│   └── images/
│
├── src/
│   ├── assets/
│   │
│   ├── components/
│   │   ├── Navbar.vue
│   │   ├── Footer.vue
│   │   ├── GlassCard.vue
│   │   └── LoadingSpinner.vue
│   │
│   ├── views/
│   │   ├── Home.vue
│   │   ├── About.vue
│   │   ├── Support.vue
│   │   ├── Contact.vue
│   │   ├── Login.vue
│   │   └── NotFound.vue
│   │
│   ├── admin/
│   │   ├── AdminLogin.vue
│   │   ├── AdminDashboard.vue
│   │   └── AdminLayout.vue
│   │
│   ├── router/
│   │   └── index.js
│   │
│   ├── composables/
│   │
│   ├── services/
│   │   └── supabase.js
│   │
│   ├── styles/
│   │   ├── main.css
│   │   ├── liquid-glass.css
│   │   └── responsive.css
│   │
│   ├── App.vue
│   └── main.js
│
├── supabase/
│   ├── migrations/
│   └── functions/
│
├── .env.example
├── .gitignore
├── index.html
├── package.json
└── README.md

Adapt the structure as necessary.

13. FINAL DEVELOPMENT INSTRUCTIONS

- Generate complete, working source code.
- Do not omit important files.
- Do not provide incomplete functions.
- Do not use fake login systems.
- Do not use hardcoded demo authentication.
- Connect all applicable forms to Supabase.
- Make every navigation link functional.
- Ensure admin and public authentication are separated.
- Implement actual database security policies.
- Keep frontend, backend and database responsibilities separate.
- Include complete SQL scripts.
- Include environment setup instructions.
- Include Supabase configuration instructions.
- Include installation and deployment instructions.
- Include a README explaining the project structure.
- Test all important functionality before considering the implementation complete.
- also follow and add these to mentioned below :-
"Remove horizontal scrolling
Find broken links
Add a mobile menu
Add a favicon
Fix page titles
Add meta descriptions
Fix footer links
Add a custom 404 page
Fix the copyright year
Compress images
Fix broken buttons
Add success messages
Add error messages
Remove placeholder text
Remove unused navigation
Fix mobile overflow
Make the logo clickable
Make the phone number clickable
Make the email clickable
Make every page mobile optimized"


Important: The assigned hackathon topic must determine the actual website content and features. The design system, authentication architecture, security requirements, branding and quality standards should remain consistent across different topics.
