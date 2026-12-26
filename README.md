# Borang · WhatsApp forms for small businesses

I built Borang so a business can ask for the details it needs before a customer starts a WhatsApp conversation. The business sets up the form once, then embeds it on its own website or shares a link or QR code.

## A cake order, from website to WhatsApp

A bakery needs a flavour, pickup date and a name for each order. In this example, customers choose those details on the bakery’s website, review a prefilled message and tap **Send** in WhatsApp. They can go back to change their answers before opening the chat.

![A Malay-language cake order form embedded in the Kek Seroja demo storefront](Borang-embed-desktop.png)

[View the mobile layout](Borang-embed-mobile.png) · Kek Seroja is a fictional shop used for testing.

## What the business controls

In Studio, approved clients edit questions, preview the form and set their WhatsApp number. They can save a draft without changing the live form. Publishing an update keeps the same embed code, link and QR code.

![Studio showing the question editor alongside the customer preview](Borang-preview.png)

## Engineering notes

- **React and TypeScript** power the editor and the customer form. The same renderer drives the preview, public link and website embed.
- **Cloudflare Workers and D1** serve the published form separately from drafts. Cloudflare Access verifies email ownership, and Studio checks each client’s access.
- **Responsive embeds** adjust to the form’s height with an optional script. The iframe also works on sites that allow HTML but restrict scripts.
- **Customer answers** stay in the browser while the customer reviews them. Opening WhatsApp passes the prepared message to WhatsApp. Borang does not store responses or track delivery.

I tested the form on a separate demo storefront at widths from 320 to 1,280 pixels, including validation, editing answers and closing a published form.

This showcase uses demo data. The application source and client workspace are private.
