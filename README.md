# Intanga Manager

Offline-first, mobile-friendly progressive web app to record semen requests, forward requests to the right Zipline stock, and prepare daily reports. It uses HTML, CSS, vanilla JavaScript, and this browser's `localStorage`; no server or account is used.

## Publish with GitHub Pages

1. Create a GitHub repository and upload all files and the `icons` folder, preserving the folder structure.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and `/ (root)`, then save.
4. Open the published HTTPS address after deployment. Visit once online so the app files can be cached.

## Install on Android

1. Open the published HTTPS address in Chrome while online and let it load fully.
2. If Chrome does not show an **Install app** prompt, open its menu (⋮) and choose **Install app** or **Add to Home screen**.
3. Launch it from the new home-screen icon. After its first successful load, the app shell is available offline.

Calling and WhatsApp forwarding need connectivity and the relevant phone apps. Forwarding prepares a WhatsApp message; select the correct Zipline group manually. Records are stored on this device and do not sync to another phone.

## Paste a client request

On **New request**, paste the full message into the request-message box and choose **Parse message into fields**. It recognizes common labels including `Farmer name` (also `Fatmer name`), `Phone number`, `District`, `Sector`, `Cell`, `Village`, `Breed`, `Vet name`, `Vet telphone`, `Aho ufatira`, `Isaha`, and `Amaherena`. A breed line such as `dose 1 ya large white` fills both dose count and breed; `07h30 PM` is converted to 19:30. It can reuse saved client details when the phone number or name matches an existing record. A client phone may be left blank. Review the filled form, add any missing required details, and tap **Save request**; parsing does not save until you confirm. The needed date defaults to today, and the request card's **Copy Zipline message**, WhatsApp forward, reports, and CSV export include pig ear tags.

The night report shows current semen inventory by Zipline location and breed (stock-in, delivered stock-out, and remaining) plus money collected on the selected date. It does not show client/request details, pending totals, or request dose summaries. Marking a request paid sets its amount to a fixed 6,500 RWF.

In **Settings → Zipline semen stock**, choose the Zipline location and breed. Enter the starting count and select **Set opening stock** once to record the opening balance. For each later shipment, enter its dose count and select **Add new delivery**. A request subtracts its dose quantity from that location and breed when its status changes to **Delivered**. Changing its status away from Delivered restores that quantity. The app prevents marking a request Delivered if the remaining stock is too low. Stock data is saved in this device's backup JSON.

After an app update, open the site while online and reload it once to refresh the offline app cache.

## Change districts and breeds

In the app, open **Settings**:

- In **Districts and stock mapping**, enter one mapping per line as `District,Muhanga` or `District,Kayonza`, then save. For example, `Muhanga,Muhanga` routes to Zipline Muhanga.
- In **Breeds**, enter one breed per line, then save.
- New requests use the saved mapping and breed list. Existing requests keep the stock assignment recorded when they were made.

The starting values are also in `index.html` near the top of the JavaScript: `defaultStockMap` and `defaultBreeds`. Edit those defaults before first use if you are changing the initial setup.

## Backups and data

Go to **Settings → Data backup** and choose **Export backup JSON** regularly. To move records to another phone, open the app there and choose **Import backup JSON**. Import replaces that browser's current data after confirmation. **Export CSV for Excel** downloads request rows in a spreadsheet-friendly format.

- The storage key is `intanga_v1`; keep it unchanged when updating the app to preserve existing local data.
- Clearing browser data or switching browsers/devices may remove access to records. Backups are manual.
- Use the app over HTTPS (GitHub Pages does this); service workers do not run from `file://`.
- **Clear old data** removes requests older than 365 days after confirmation.
