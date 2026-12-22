# Privacy Policy

**Effective Date:** `22 December 2026`  
**App:** The Museum of Me (iOS & Web Companion)  
**Operator:** `Shriansh Shrivastava`  
**Contact:** `themuseumofme-support@shriansh.com`

*Short version: Your museum is yours. We store the exhibits you ask us to store, we never ask for your GPS, we run zero ads, we run zero analytics trackers, and if you want to close your museum and turn out the lights, the delete button actually deletes everything.*

---

## 1. What We Collect (and Why)

We only collect what is needed to run your account and save your collection:

- **Account Information:** Your **email address** (from Email/Password, Google Sign-In, or Sign in with Apple), your **display name**, a unique **Firebase User ID**, and your chosen **`@username` handle**.
- **Your Museum Content:** Wing titles, icons, privacy settings, exhibit titles, notes, tags, fuzzy dates, and any place addresses or coordinates you manually search and save.
- **Photos You Upload:** If you choose a photo from your Photo Library or take one with your camera, the app compresses it to a JPEG image and stores it as part of your exhibit entry in Cloud Firestore.

## 2. What We Do NOT Collect

- **No Device Location / GPS:** We do not request or access `CoreLocation` or your device's GPS. Place lookups only send the text you type when searching.
- **No Analytics or Telemetry:** Firebase Analytics is disabled. We do not track your taps, session length, or browsing habits.
- **No Advertising or Third-Party Tracking:** Zero ad SDKs, zero cross-app tracking, zero data brokers. We do not sell, rent, or trade your personal information.

## 3. Private vs. Public Wings

- Every wing is **private by default**, visible only to you when signed in.
- If you explicitly toggle a wing to **Public**, its contents—along with your display name and `@username`—become viewable by anyone with the read-only web link (`https://www.shriansh.com/apps/museum-of-me/u/{username}/{slug}`).
- **Curator's caution:** Do not toggle a wing Public if it contains your home address, private photos, or anything you wouldn't want hung on a literal billboard.

## 4. Third-Party Services We Rely On

To keep the museum lights on, the app communicates with:

- **Google Firebase (Authentication & Cloud Firestore):** Hosts user accounts and syncs your collections between iOS and the web companion.
- **Sign in with Apple / Google Sign-In:** Used solely when you choose those login options.
- **Wikipedia, Wikidata & Wikimedia Commons APIs:** When you search for an exhibit, look up details, or browse archival photos, the app sends your search query directly from your device with a standard User-Agent header (`MuseumOfMe-iOS/1.0 (https://www.shriansh.com)`). Your email and user ID are never sent to Wikimedia.
- **Apple MapKit:** When you search for places or view embedded maps, search terms and map tile requests are handled by Apple under Apple's Privacy Policy.
- **Google Maps Links (Optional External Handoff):** Place entries store a standard `mapsUrl` link for cross-platform compatibility; tapping it opens Google Maps or your browser outside our app.

## 5. Permissions on Your Device

- **Camera (Optional):** Only requested if you tap to photograph an object. Images are used solely inside the exhibit you attach them to.
- **Photo Library (Optional):** Handled via Apple's system `PhotosPicker`, which only shares the specific photo(s) you select.

## 6. Data Retention & Account Deletion

We retain your data for as long as your account remains active. You can permanently delete your account at any time inside the app via **Settings → Delete Account**. Account deletion removes:
1. All of your wings (collections) and exhibits (including embedded compressed photos).
2. Your user profile document.
3. Your reserved `@username` handle (releasing it).
4. Your Firebase Authentication login.

Some routine infrastructure backups maintained by our hosting provider (Google Firebase) may persist temporarily before automatic expiration in accordance with Firebase's standard retention schedules.

## 7. Children's Privacy

The Museum of Me is not directed at children under 13 (or the equivalent minimum age in your jurisdiction), and we do not knowingly collect personal information from children. If you believe a child has created an account, please email `themuseumofme-support@shriansh.com` so we can promptly remove it.

## 8. Security

All traffic between the app, Firebase, Wikimedia, and Apple MapKit uses standard HTTPS/TLS encryption in transit. Cloud Firestore security rules restrict private data access to the authenticated owner.

## 9. Changes to This Policy

If we meaningfully update how we handle data (for example, adding a new optional feature), we will update this page and change the **Effective Date** above.

## 10. Contact Us

Questions, privacy requests, or data inquiries? Email **`themuseumofme-support@shriansh.com`** or visit [github.com/shriansh/themuseumofme](https://github.com/shriansh/themuseumofme).