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
The form sends through Web3Forms (web3forms.com) to hititautosport@gmail.com. Free plan: 250 messages a month.
The access key in `index.html` (hidden `access_key` field) is meant to be public. It only routes messages to your inbox.
Manage the form, change the email it goes to, or see past messages at app.web3forms.com while signed in as hititautosport@gmail.com.
