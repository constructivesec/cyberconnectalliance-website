# cyberconnectalliance.org

Static multi-page website for CyberConnect Alliance, Inc. (CyCA).

## Structure

- `index.html` - home page
- `about/index.html` - About Us: legal name, EIN, 501(c)(3) status, address, leadership
- `mission/index.html` - mission and programs
- `events/index.html` - events
- `contact/index.html` - contact details and address
- `styles.css` - shared styles for every page (no build step)

The header, footer and address are repeated in each page; update all five when they change.
- `logo.png` - header logo and favicon (CyCA logo without tagline)
- `logo-full.png` - full logo with tagline, used for link previews

## Deploying

Hosted on Cloudflare (Workers & Pages), connected to this repository.
Every push to `main` redeploys the site automatically.

Cloudflare settings:
- Framework preset: None
- Build command: (blank)
- Output directory: `/`
- Custom domains: `cyberconnectalliance.org`, `www.cyberconnectalliance.org`

## Editing

Edit the HTML files directly on GitHub or locally, then commit to `main`.
