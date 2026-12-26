# Girnar Ayurvedic – Login Page

## Files (keep all in one folder)
- `login.html` – page structure and sign-in script
- `style.css` – layout, colours and animations
- `girnar-word.png`, `girnar-lines.png`, `girnar-leaf.png`, `girnar-sub.png`, `girnar-reg.png` – logo layers

## Run
Open `login.html` in a web browser. No installation is needed.

## Demo sign-in
- Username: `****`
- Password: `****`

After sign-in, the page opens `../index.html` (one folder above). Add your own page there.

**Not for live use.** The password is visible in the page source and the check can be skipped. Before going live, verify sign-in on a server, protect the pages behind it on the server too, and use HTTPS.

## Customise
| What | Where |
|---|---|
| Colours | `:root` at the top of `style.css` |
| Heading, tagline, three points, copyright | `login.html` |
| Logo animation timing | "Exact logo" section of `style.css` |
| Falling leaves | `<div class="leaves">` in `login.html` |

## Layout
- Desktop: two panels in a 1.4 : 1 ratio
- 960px wide and below: panels stack; points, rings, leaves and copyright are hidden

## No animation?
Animations are turned off when the system's reduced-motion setting is on.
