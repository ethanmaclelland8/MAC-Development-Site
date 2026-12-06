# mac-dev.co

Website for MAC Development Co. — plain HTML/CSS, published to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`. No build step.

## Edit
Everything is in `index.html`, in order: header → hero → homes → residents (pay rent) → about → contact → footer. Each section starts with a `<!-- ===== NAME ===== -->` comment.

- **A home's status:** in the Homes section, change `Leased` to e.g. `Available June 2027` and remove the word `leased` from that line's `class="status leased"`.
- **Payment details:** Residents section. Tenants send money to exactly what's shown — double-check after any change.
- **Colors and fonts:** the `:root` block at the top of `styles.css`.
- **Photos:** put a page-size copy in `images/thumb/` and a large copy in `images/`.

## Contact form
Sends to ethan@mac-dev.co through [FormSubmit](https://formsubmit.co). The first message triggers a one-time "Activate" email to that address — click it once.

## Resident portal
The earlier React resident portal (logins, Stripe ACH) is kept on the `site-rebuild` branch if it's ever needed again.
