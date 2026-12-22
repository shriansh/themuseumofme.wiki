# Support & FAQ

*Every great museum has a friendly desk by the lobby. Welcome to ours.*

If something looks crooked on the gallery wall—or refuses to hang on the wall altogether—check the quick answers below or reach out:

- **Bug Reports & Feature Requests:** [Open a GitHub Issue](https://github.com/shriansh/themuseumofme/issues)
- **Email Support:** `themuseumofme-support@shriansh.com`

When reporting a bug, it helps enormously to include your **iOS version**, **device model** (e.g., iPhone, iPad, iPhone Duo open/closed), and what you were trying to curate.

---

## Frequently Asked Questions

### Does the iOS app sync with the web app?
Yes! Both the iOS app and the web app at [shriansh.com/apps/museum-of-me](https://www.shriansh.com/apps/museum-of-me) share the exact same Firebase backend and data schema. Sign in with the same account on either side and your wings, exhibits, photos, and settings travel with you.

### Are my wings public?
**No—every wing is private by default.** If you want to show off your collection, open the wing settings and flip **Public** on. That unlocks a read-only share link (`https://www.shriansh.com/apps/museum-of-me/u/{username}/{slug}`) that anyone can browse on the web without installing the app. Flip it back off anytime to close the doors.

### Why didn't `Find Photo` return images for my item?
`Find Photo` searches Wikipedia and Wikimedia Commons directly. Occasionally, Wikimedia's search servers briefly throttle busy queries (the app automatically retries for you), or a very niche item simply doesn't have a Commons photo yet. You can always:
1. Tweak the search wording (e.g., brand + model name).
2. Paste a direct image URL.
3. Pick a photo from your **Photo Library** or snap one with the **Camera**.

### Why doesn't my home address auto-pull a photo?
By design! For privacy, when a Place entry resolves to a private residential, street, or postcode type, the app deliberately skips fetching random Wikimedia photos. You can still attach your own photo manually if you want a picture of that iconic radiator.

### Does The Museum of Me track my GPS location?
No. The app **never** requests device location permissions (`CoreLocation` is not used). All place lookups happen only when you manually type a query into Apple MapKit search.

### How does Add in Bulk work?
Paste up to **100 item names** (one per line) into **Add in Bulk**. The app looks them up three at a time via Wikipedia and Wikidata, sorts the results by release date, and presents a summary list where you can tap any item to tweak its dates, photo, or notes before calling it officially exhibited.

### How big can uploaded photos be?
To keep your museum snappy and synced across devices, uploaded photos are automatically compressed to a JPEG target of **≤ 320 KB** (450 KB hard cap) and saved securely inside your Firestore exhibit record.

### Can I keep the original colors instead of black & white?
Yes! Use the **Archival B&W / Full Color** toggle to decide whether your exhibits look like a museum monograph or full-spectrum reality.

### How do I switch themes?
Open **Settings** and choose between **Exhibition Dark** (charcoal vault with blush-sand plaques) and **Archival Parchment** (warm gallery paper).

### How do I sign out or delete my account?
- **Sign Out:** Open **Settings → Sign Out**.
- **Delete Account:** Open **Settings → Delete Account**. This permanently removes your wings, exhibits, uploaded photos, profile record, releases your `@username` handle for future use, and deletes your Firebase Authentication login. *(Because there is no secret attic backup, deletion cannot be undone.)*

### I signed up with Google/Apple on the web—how do I sign in on iOS?
Use the same sign-in method (Google, Apple, or Email & Password). Apple Sign-In works across both platforms using our shared Firebase auth handler.