# Neighborly home services prototype

Neighborly is a responsive front-end prototype for finding local home-service professionals. The entry page lets visitors choose Customer or Service Agent; the Admin portal has its own sign-in.

## Run the prototype

Serve this folder from one local web address so pages share browser storage. In PowerShell, from this folder run:

```powershell
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) for the role chooser. Other pages: [Customer marketplace](http://localhost:8000/customer.html), [Service Agent sign-up/login](http://localhost:8000/service-agent.html), and [Admin portal](http://localhost:8000/admin.html). Opening pages separately as `file://` files can isolate local browser storage.

## Customer preview

Customers can create a local demo account or sign in. For a quick customer preview, use `demo.customer@neighborly.demo` with password `demo123`, or press Continue with demo account. Service Agent profiles are hidden until a customer signs in. Customers can save several named locations (for example, Home and Office) in their local account and select or remove them during a request. The location step offers browser GPS with an explicit permission prompt. If GPS is unavailable or times out, typing an area updates the confirmation and lets the customer continue. Coordinates or the confirmed area are saved with the request. Admins can open the map pin, and the assigned Service Agent can open the precise customer pin after accepting the request. Customer requests and account details stay in the browser. Do not use a real password or sensitive personal information.

The prototype booking flow covers service selection, issue details, location consent, preferred visit time, provider selection, inspection, itemized quote approval, work progress, customer review, and payment handoff. Photos/videos selected for a request are not uploaded.

## Service Agent preview

Use **Sign up** to submit a local application. It appears in Admin → Providers as **Pending review**. Admin can approve it; then the Service Agent can sign in with the credentials created in this browser. Sample account:

- **Email:** `pro@neighborly.demo`
- **Password:** `demo123`

## Admin portal

Open `admin.html` and sign in with:

- **Email:** `admin@neighborly.demo`
- **Password:** `demo123`

Admin can manage requests, service providers and customer access; review applications; inspect payment records; and export CSV files. **Website studio** lets the Admin edit the homepage headline and copy, select an image/video URL, choose the Diwali theme, and add/edit/remove customer-facing services or tasks. A small local hero image upload works only in this browser; public assets need a hosted storage service. **Customers** lists local demo accounts and can suspend or restore them.

Admin → Settings also configures a demo UPI handoff. The customer payment screen creates a UPI intent with the bill amount and booking reference. This is most useful on a phone with a compatible UPI app. Returning from the UPI app is not payment verification and does not mark a bill as settled. See [NPCI’s BHIM-UPI guidelines](https://www.npci.org.in/uploads/BHIM_UPI_Guidelines_2026_012a0b1bce.pdf).

## Prototype limits and going public

This is a front-end preview. Authentication, roles, records, and website edits are stored in local browser storage and are not secure or shared across devices. It has no server/database, real dispatch or location matching, notifications, upload service, identity checks, or confirmed payment integration. A public URL can host the static preview, but it is not ready to safely serve real customers or providers.

Before accepting real bookings, connect server-side authentication and authorization, a shared database, consent-based secure location handling, provider dispatch and notifications, hosted media storage, and a payment provider that verifies UPI transactions. Never rely on browser-only role checks for Admin permissions.
The Service Agent preview shows an in-portal alert when a new matching customer request arrives. Agents can accept requests and either send an itemised estimate with a bill of items (description, quantity and rate) or tell the customer that an inspection is needed before pricing. The estimate and item lines appear in the customer booking and review screens for approval. After the customer approves an estimate and work is marked in progress, the agent can share an estimated work duration; it appears in the customer booking view. Agents can enable browser alerts from the matching-request banner. Browser notifications work only while the Service Agent portal is open; this preview has no background push service. These updates use local browser storage.
