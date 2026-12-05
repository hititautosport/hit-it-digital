# Hit It Digital website

digital.hititautosport.com. Plain HTML and CSS, no build step.

## Files
- `index.html` is the whole site. Edit the words there.
- `style.css` holds the look. Colors are at the top.
- `images/` holds the app screenshots as WebP files (smaller and faster than PNG, same sharpness):
  - `wrench-log-mic.webp` and `wrench-log.webp`
  - `finishflow.webp`
  - `garage-know-how.webp`
  - To swap one, send the new phone screenshot to Claude to convert, or export it as WebP and save it over the file with the same name.
- `fonts/` holds the two site fonts (Archivo Black and Source Sans 3), trimmed and served from this site instead of Google Fonts.
- `_headers` tells Cloudflare how long browsers can cache fonts, images and CSS.
- `images/circuit-dark.svg`, `circuit-light.svg` and `circuit-orange.svg` are the circuit-board patterns tiled behind the sections.
- `images/og.png` is the picture that shows when someone texts or posts the link.

## Deploy on Cloudflare Pages
Workers & Pages → Create → **Pages** tab → Import an existing Git repository → this repo.
Framework preset **None**, build command **blank**, output directory **/**.

## Point the subdomain at it
1. Pages project → **Custom domains** → add `digital.hititautosport.com`.
2. While the domain is still at Squarespace: Squarespace → Domains → hititautosport.com → DNS → add a **CNAME** record. Host `digital`, value `<your-project>.pages.dev`.
3. Once hititautosport.com moves to Cloudflare, Cloudflare adds this record for you.

## Contact form
The form on the page sends through FormSubmit (formsubmit.co) to hititautosport@gmail.com. No account needed.
The very first time someone submits it, FormSubmit emails hititautosport@gmail.com an activation link. Click it once and every submission after that arrives as an email.
To send leads to a different address, change the email in two places in `index.html`: the form's `action` and the `fetch` line near the bottom.
