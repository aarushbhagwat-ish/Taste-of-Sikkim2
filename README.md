# The Taste of Sikkim - Website

College project: a website for **The Taste of Sikkim**, a Tibetan and Sikkimese cafe on New Shimla Road, BCS, Shimla (Himachal Pradesh).

## Structure
A single scrolling page (`index.html`) with five sections. The navigation buttons jump to each section:
- **Home** - hero, live open/closed badge, price and address strip
- **About** - story of the cafe and highlights
- **Showcase** - food photos and cafe photos
- **Menu** - interactive menu (category filters + search) and the original printed menu
- **Visit Us** - address, hours, map and enquiry form (no phone number shown)

## Tech
HTML5, CSS3 (responsive, mobile-first), vanilla JavaScript. Google Fonts: Cormorant Garamond and Nunito. No frameworks, no build step.

## Contact form
The form is wired for [Formspree](https://formspree.io). Create a free form there and replace `YOUR_FORM_ID` in the `data-endpoint` attribute in `contact.html`.

## Hosting on GitHub Pages
1. Create a new public repository, e.g. `taste-of-sikkim`.
2. Upload all files from this folder (keep `index.html` at the top level).
3. Repository **Settings > Pages > Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`.
4. Your site goes live at `https://<your-username>.github.io/taste-of-sikkim/`.
