# QuickQuote & Bill Estimator

Sample demo tool for local shops and service providers in Jaipur. One HTML file, no build step, no dependencies.

## Features
- Business and customer name, with add/remove item rows
- Live subtotal, optional discount and GST, grand total
- Sends an itemised estimate to WhatsApp
- Reset for a new quote (keeps your business name)

## Run
Open `index.html` in a browser.

## Publish with GitHub Pages
1. Create a repository named `quick-quote-estimator-demo`.
2. Upload `index.html` and `README.md` to its root.
3. Go to Settings → Pages → Deploy from a branch → `main` / `(root)`.

## Change the WhatsApp number
Edit `WHATSAPP_NUMBER` in `index.html`. The default `919800000000` is a placeholder.

## Note
This produces estimates, not GST tax invoices. No data is saved; refreshing the page clears it.
