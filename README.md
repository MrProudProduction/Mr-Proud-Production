# Mr Proud Production website

A static website for the Mr Proud Production game studio.

## Pages

- `index.html` — studio landing page and games showcase
- `privacy.html` — privacy policy starter template
- `app-ads.txt` — placeholder file for authorized digital sellers

## Games

- Last Battalion — [Google Play testing](https://play.google.com/apps/testing/com.mrproud.lastbattalion)
- Pin & Treasure — [Google Play testing](https://play.google.com/apps/testing/com.mrproud.pin_treasure)

## Before publishing

1. Update `index.html` with each game's title, artwork, description, and genuine store links.
2. Complete `privacy.html` to accurately reflect the data practices and third-party SDKs in each game. Replace all bracketed instructions and verify the policy before publishing.
3. Replace the comments in `app-ads.txt` with the exact seller declaration provided by your ad network. For Google AdMob, use the publisher ID and relationship supplied in your AdMob account; never use the example ID format as a real entry.
4. Publish the site using GitHub Pages or another static host. To serve `app-ads.txt` for an app, the file must be accessible at the root of the developer website associated with that app's store listing (for example, `https://your-domain.example/app-ads.txt`).

No build step or external dependencies are required.
