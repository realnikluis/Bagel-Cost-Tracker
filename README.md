# Bagel Cost Tracker v9 — Customer profiles + monthly production

The original app with all five recipes, pricing channels, mixed dozens, orders, archive, customers, batch calculator and the Black Market Bagels logo.

## What's new

### Customer profiles
- From **Customers**, choose **+ New customer** or click an existing customer and **Edit contact & delivery**.
- Track contact person, phone, email, delivery street address, apartment/suite, city, state, ZIP, and delivery notes.
- Customers from old orders automatically appear in the directory even if they have no contact fields yet.
- Entering a saved customer name on an order previews that customer's contact and delivery details.
- Export Customers CSV includes contact and delivery fields. Renaming a customer updates customer names in existing orders to keep all the history together.

### Monthly Bagels Made (Dashboard)
- Three counters: **Total**, **Wholesale**, **DTC**, with a month picker and 12-month history.
- Counts bagels on **Completed** orders, regardless of Paid/Unpaid. Pending, Ready and Cancelled are excluded. A mixed dozen counts as 12 DTC bagels.
- When setting an order to **Completed**, you can enter the **Made / completed date**. Historical completed orders without this field use the order date.
- This is a measure of bagels made for completed orders. Extra baked bagels without an order are not counted; no separate production/waste log exists yet.

## Update existing GitHub Pages app

1. **Export a JSON backup in the existing app first**. Keep it private: exports now contain customer names, phone numbers, emails, and addresses.
2. Unzip this ZIP. Go inside `bagel-cost-tracker-v9`, and upload the *contents* to the root of your existing GitHub repository, replacing its existing files. `index.html` must be in the repository root.
3. Commit to `main` and let GitHub Pages publish. Use the same GitHub Pages address; no need to install a second app.
4. Reopen or refresh the existing app. If the older version remains cached, close and reopen again. The service worker cache name was updated to v9.

The local browser data key is still `bagel-cost-tracker-v1`, so recipes, orders, customer history, pricing, and saved production plans should persist on the **same device and same web app URL**. Customers and other data are not stored in the public GitHub repo unless you upload your exported backup yourself (don't upload it). Browser storage is not synced across devices and may be cleared if you delete the installed app.
