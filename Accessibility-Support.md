# Accessibility Support

*A good museum should be comfortable to wander for everyone—no squinting required, no secret handshakes, and no tiny velvet plaques pinned at ankle height.*

We believe in being **both thoughtful and strictly honest** about what works well today and what we are still building.

---

## What Works Well Today

- **Two High-Contrast Themes:**
  - **Exhibition Dark** (`#151412` charcoal canvas with warm blush-sand `#E6CBB7` plaques) for low-glare reading.
  - **Archival Parchment** (`#EFE8DA` warm gallery paper with deep ink) for daylight clarity.
- **Archival B&W vs. Full Color Toggle:** Prefer full-color photographic cues over monochrome styling? Switch modes effortlessly.
- **Touch-First Design:** No hover-only controls, no hidden right-clicks, and no timed gestures required to catalog or browse exhibits.
- **VoiceOver Foundations:** Key toolbar actions, icon controls, and exhibit images include descriptive VoiceOver labels.
- **Zero Audio/Video Barriers:** The app has no uncaptioned video or audio-only workflows.
- **Adaptive Layouts Across Devices:** Tailored for compact one-handed use on standard iPhones and closed iPhone Duo cover screens, and spacious open/landscape/tabletop layouts on iPhone Duo Open and iPad.
- **No Unnecessary Permission Hurdles:** No GPS prompts or complex camera overlays—standard system `PhotosPicker` and clear buttons throughout.

---

## Honest Current Limitations & Roadmap

We are actively improving accessibility and don't over-claim features that aren't finished yet:

1. **Dynamic Type (Planned):** Our custom exhibition typography (Oswald, IBM Plex Sans, and IBM Plex Mono) currently uses fixed point sizes to preserve placard proportions. We plan to add `@ScaledMetric` / Dynamic Type scaling so text grows gracefully with your iOS text-size settings.
2. **Full VoiceOver Rotor Audit (Planned):** While core controls and images are labeled, we are scheduling a full end-to-end VoiceOver navigation pass across the dense **Index Wall**, **Item Editor**, and **Add in Bulk** sheets.
3. **Reduce Motion Audit (Planned):** We plan to verify and honor iOS **Reduce Motion** preferences across sheet, theme, and posture transitions.
4. **WCAG Contrast Audit (Ongoing):** We plan to double-check smaller mono accession labels in both themes to ensure every caption comfortably clears WCAG AA 4.5:1 contrast.

---

## Need Help or Spotted a Barrier?

If an element is hard to read, unlabeled in VoiceOver, awkward to reach, or behaving unexpectedly with an assistive technology, please tell us—it directly moves up our roadmap:

- **GitHub Issues (Accessibility tag welcome):** [github.com/shriansh/themuseumofme/issues](https://github.com/shriansh/themuseumofme/issues)
- **Email:** `themuseumofme-support@shriansh.com`

When writing in, let us know your **iOS version**, **device**, and which **assistive setting** (e.g., VoiceOver, Larger Text, Reduce Motion, Bold Text) you're using. Thank you for helping make the museum better for every visitor!