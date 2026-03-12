# ARInventory Static Site Brief

Rebuild arinventory.app as a clean, self-contained static HTML site (no WordPress, no Elementor).

## Site Structure
- `index.html` — Home page
- `features/index.html` — Features page  
- `contact-us/index.html` — Contact/Beta signup page
- `blog/index.html` — Blog listing page
- `amplify.yml` — Amplify build config

## Assets (already downloaded to assets/)
- `assets/images/logo.png` — Main logo
- `assets/images/white-logo.png` — White logo (footer)
- `assets/images/fav.png` — Favicon
- `assets/images/banner-ob-img.png` — Hero banner image (AR device)
- `assets/images/ob-banner.png` — Secondary banner image
- `assets/images/3d-view.png` — 3D AR visualization
- `assets/images/gred-bg.png` — Grid background
- `assets/images/Rectangle-165.jpg` — Warehouse photo
- `assets/images/image-9.jpg` — Another warehouse image
- `assets/images/Frame-247.jpg`, `Frame-53.jpg`, `Frame-54.jpg` — Compatible device frames
- `assets/images/Vector-32.png` — Compatible with text/logo
- `assets/images/Rectangle-171.jpg`, `Rectangle-174.jpg`, `Rectangle-175.jpg`, `Rectangle-176.jpg` — Features page images
- `assets/images/Rectangle-170.jpg`, `Rectangle-173.jpg` — More feature images
- `assets/images/Explainer-with-Sound.mp4` — Explainer video
- `assets/custom.css` — Original theme CSS (use as reference for colors/styles)

## Design System (from custom.css)
- **Font:** Manrope (body), IBM Plex Mono (buttons)
- **Primary color:** #43D3DA (cyan/teal)
- **Dark bg:** #30394e
- **Background gradient:** radial-gradient(farthest-corner at 40px 40px, #00f4ff29 0%, #fff 100%)
- **Header bg:** linear-gradient(90deg, #00f4ff30, #fff)
- **Box shadow:** 0 5px 20px 0 rgba(0,0,0,.1)
- **Border radius:** 10px for inputs/buttons

## NAV
- Logo (links to /)
- Home | Features | Blog | Contact Us
- "Find Out More" CTA button (links to /contact-us/)

## HOME PAGE Content
### Hero Section
- Headline: "Revolutionize Your Inventory Management with Augmented Reality"
- Subtext: "Let's make your work more organize and easily using our inventory management solution with many of the latest features in managing work every day"
- Buttons: "Find Out More" → /contact-us/ | "View Concept" (links to video/features)
- Hero image: banner-ob-img.png (AR device mockup)
- Background: gred-bg.png or gradient

### AR Section
- Tag: "Augmented Reality"
- Headline: "Enhance Inventory Management through Augmented Reality"
- Body: "Address the change and scale of your warehouse operations with augmented reality features like: visualize stock, track product movement, provide statistics, Advance Tags Manager"
- CTA: "Know more" → /features/
- Image: 3d-view.png
- Small badge: "Compatible with" + Frame-247.jpg, Frame-53.jpg, Frame-54.jpg device images

### Inventory Management Section
- Tag: "Inventory Management"
- Headline: "How our robust Online Inventory management help to your warehouse"
- Body: "Powered by RFM-1 and trained on the largest multimodal robotics dataset from warehouses around the world, the Covariant Brain enables robots to pick virtually any SKU or item on Day One."
- 3 feature pills: Stock Management | Location Tracking | Low-Stock Alerts
- Image: Rectangle-165.jpg

### Features/Solutions Section
- Tag: "Our Solutions"
- Headline: "Our Features you can get"
- Subtext: "We offer a variety of interesting features..."
- CTA: "Get Started" → /contact-us/
- 3 cards:
  - **Collaboration Teams** — "handle projects together with team virtually"
  - **Cloud Inventory** — "No need to worry about storage because we provide storage"
  - **Daily Analytics** — "We always provide useful information to make it easier for you every day"

### Footer CTA Banner
- Dark background (#30394e or similar dark)
- Text: "Revolutionize Your Inventory Management with Augmented Reality"
- white-logo.png

## FEATURES PAGE Content
### Hero
- AR device mockup with item label overlay: "Item ID 224580000 — Located at warehouse no - 45 — left to the third aisle — ITEM ID: 458569846 — In Stock"
- Headline: "Real-Time Inventory Tracking"
- Body: "Our AR inventory management app, designed to revolutionize the way you track stock levels and item locations in real-time within your warehouse"
- Tags: Scan shelves | Instant data | Augmented Overlay | Real-time updates

### Feature Blocks (alternate left/right)
1. **Real-time tracking** — "Stay informed with live updates..." | image: Rectangle-170.jpg
   - Automated inventory, Augmented reality, Error prevention bullets
2. **AR Visualization** — "The app leverages augmented reality..." | image: Rectangle-171.jpg
   - Scan / Overlay / Access / Update tags; Enhanced Navigation, Space Optimization bullets
3. **Data Analytics & Reporting** — analytics dashboard, Graphs/Trend lines/Heat maps | image: Rectangle-173.jpg
4. **Custom Alerts & Notifications** — 4 benefit cards: Stock-Out, Expiry Alert, Deviation Alert, Compliance Check | image: Rectangle-174.jpg
5. **Seamless Integration** — WMS/ERP/software integration | image: Rectangle-175.jpg or Rectangle-176.jpg

## CONTACT PAGE Content
### Sign Up for BETA Access
- Dark background section
- Form fields:
  - Company Name (text)
  - Contact Name (text)
  - Contact Email (email)
  - Phone Number (tel)
  - Warehouse Size (select: Under 10k sq ft / 10k-50k sq ft / 50k-100k sq ft / Over 100k+ sq ft)
  - Number of Warehouse Locations (select: 1-5 / 6-10 / 11+)
  - Interest in Specific Features (checkboxes: Real-Time Tracking / AR Visualization / Data Analytics / Other)
- Submit button: "Sign Up for Beta"
- Note: form can use Formspree or just show a thank-you message on submit (static)

## BLOG PAGE Content
### Blog listing
- Category filters: All Posts | Basics of Inventory Management | Inventory Optimization Techniques | Uncategorized
- 5 blog posts (static cards):
  1. "5 Essential Inventory Optimization Techniques to Boost Your Business" — Jun 25, 2024 — By Christopher Ramcharran — Category: Inventory Optimization Techniques
  2. "Unpacking the Basics of Inventory Management: Essential Strategies for Success" — Jun 25, 2024 — By Christopher Ramcharran — Category: Basics of Inventory Management
  3. "Stock management" — Jun 19, 2024 — By Christopher Ramcharran — Category: Uncategorized
  4. "Location Tracking" — Jun 19, 2024 — By Christopher Ramcharran — Category: Uncategorized
  5. "Low-Stock Alerts" — Jun 19, 2024 — By Christopher Ramcharran — Category: Uncategorized
- Each card has a "Read More" link (can link to # for now, or individual post pages)
- Sidebar: Recent Posts + Categories

## FOOTER (all pages)
- Dark section with white-logo.png
- Text: "Revolutionize Your Inventory Management with Augmented Reality"
- Quick Support column: Home | Contact Us | Features | Blog
- "Subscribe to Us" (email input + subscribe button)
- Copyright: "Copyright 2025 arinventory.app. All Rights Reserved."

## amplify.yml
```yaml
version: 1
frontend:
  phases:
    build:
      commands:
        - echo "Static site - no build needed"
  artifacts:
    baseDirectory: /
    files:
      - '**/*'
  cache:
    paths: []
```

## Requirements
- Pure HTML/CSS/JS — NO frameworks, NO build tools, NO npm
- Mobile responsive
- Clean, modern look matching the original design
- All internal links work as relative paths
- No WordPress/PHP dependencies
- All images referenced from assets/images/
- Video (Explainer-with-Sound.mp4) embedded on home page
- Contact form: use a simple JS validation + static thank-you message (no backend needed)
