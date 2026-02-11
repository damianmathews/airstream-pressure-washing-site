# Airstream Pressure Washing Site

Static multi-page site designed for Netlify deployment.

## Pages

- `index.html`
- `fleet.html`
- `commercial.html`
- `residential.html`
- `deepclean.html`
- `janitorial.html`
- `contact.html`
- `thank-you.html`

## Netlify Form

The quote form is in `contact.html` and includes all required attributes for Netlify form detection:

- `name="job-quote"`
- `method="POST"`
- `data-netlify="true"`
- hidden input: `form-name`
- honeypot: `netlify-honeypot="bot-field"`

## Deploy to Netlify

1. Push this repository to GitHub.
2. In Netlify, choose **Add new site** -> **Import from Git**.
3. Select this repo.
4. Build settings:
   - Build command: (leave empty)
   - Publish directory: `airstream-site`
5. Deploy.

`netlify.toml` is already configured with the publish directory.
