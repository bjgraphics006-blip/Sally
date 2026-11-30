LILY MASSAGE - NOWPAYMENTS + PRINTABLE INVOICE 

FILES
- index.html: booking form, Pay Now, print invoice, and SMS fallback.
- api/create-payment.js: secure Vercel serverless endpoint that creates a NOWPayments invoice.

IMPORTANT SECURITY
Never put the NOWPayments API key inside index.html or any public file.

VERCEL SETUP
1. Upload/replace the website's root index.html with this index.html.
2. Add the api folder and its create-payment.js file to the same project root.
3. In Vercel, open the project -> Settings -> Environment Variables.
4. Add:
   Name: NOWPAYMENTS_API_KEY
   Value: your existing NOWPayments API key
   Environments: Production, Preview, Development (as needed)
5. Save, then redeploy the project.

PAYMENT FLOW
- Pay Now calls /api/create-payment. The server creates a USD invoice at NOWPayments and redirects the client to its hosted checkout page.
- If the API key is missing, NOWPayments is down, or invoice creation fails, the page shows the requested payment-unavailable message and an SMS link containing the invoice details.
- Print Invoice / Save as PDF remains available.
- The server calculates the amount from the service price plus the $50 new-client booking fee; it does not trust a price sent by the browser.

NOTE
This creates a NOWPayments hosted invoice checkout. The currencies/payment methods available to a client are controlled by the NOWPayments merchant account settings. A successful redirect is not proof that payment has completed; confirm payment in NOWPayments before confirming an appointment.
