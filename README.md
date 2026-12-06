# MBA 8208 Practice Centre

A static, deployment-ready study app for **MBA 8208 – Marketing Management and Strategy**.

## What is included

- Exactly **1,000 practice questions** generated from 161 course-grounded concepts
- 20 mock examinations × 50 questions
- Study mode with immediate explanations
- Weak-area retry mode
- Bookmarks
- Concept Review across all six study sessions
- Formula Lab for CAC, conversion rate, market share, profit margin, elasticity and Marketing ROI
- Marketing ROI calculator
- Performance dashboard and session mastery tracking
- Search (`Ctrl/Cmd + K`)
- Dark mode
- Responsive desktop/mobile layout
- Local progress storage — no account required

## Course structure used

1. Strategic Marketing Foundations
2. Corporate and Business-Level Strategy
3. Marketing Strategy Implementation and Performance Management
4. Global Marketing Strategy
5. Digital Marketing Strategy
6. Marketing Ethics, Sustainability and Future Trends

The app follows the uploaded Miva Open University MBA 8208 course material, including its Nigeria-specific examples and terminology.

## Files

- `index.html` — app shell
- `styles.css` — responsive UI
- `data.js` — course map, 161 concept records and formula definitions
- `app.js` — question generation, practice engine, mocks, progress and calculators
- `manifest.webmanifest` — installable metadata
- `assets/icon.svg` — app icon

## Deploy to Vercel

This is a fully static site. Upload the folder to a Git repository and import it into Vercel, or deploy the folder as a static project. No build command or framework is required.

## Notes

The two reference Vercel URLs supplied by the user could not be fetched from the research environment, so this version was designed independently after a deep review of the MBA 8208 source material rather than copying their implementation.
