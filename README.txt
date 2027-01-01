# New Year Gift Demo Website — Monetag-ready

## Files
- `index.html` — the mobile-friendly demo gift website.
- `README.txt` — setup and publishing instructions.

## Run locally
Open `index.html` in a modern browser. The demo works without an ad account.

## Monetag integration (safe setup)
The project intentionally contains **no fake Monetag zone ID or fabricated ad script**. Ads stay OFF until you add the exact code generated for your own publisher account.

1. Create/sign in to your publisher account at https://monetag.com/ .
2. In Monetag, open **Websites → Add website** and enter the final website domain.
3. Verify ownership using one of the methods Monetag offers (verification file in the site root or verification meta tag in the HTML `<head>`).
4. After verification, create an ad zone and choose an appropriate format. For this simple demo, prefer a less disruptive format such as a banner/vignette only if it fits the site's UX. Avoid intrusive OnClick/popunder ads for this gift flow.
5. Copy the **exact JavaScript ad tag** from your Monetag dashboard.
6. Open `index.html` and paste the exact tag between `MONETAG_AD_TAG_START` and `MONETAG_AD_TAG_END` comments inside the `<head>` section.
7. Commit/push the updated file to GitHub and wait for GitHub Pages to redeploy. Then use Monetag's Installation Check.

Official Monetag guides:
- Add and verify a website: https://help.monetag.com/en/articles/6726312-how-do-i-get-started-as-a-publisher-add-and-verify-your-website-s
- Paste the ad tag: https://help.monetag.com/en/articles/6726318-how-do-i-get-started-as-a-publisher-paste-the-ad-tag-into-your-website
- Multitag details: https://help.monetag.com/en/articles/6726670-multitag-all-in-one

## GitHub Pages
1. Sign in to https://github.com/ and create a new **Public** repository, e.g. `new-year-gift-demo`.
2. Upload `index.html` and `README.txt` to the repository root (not inside another folder).
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for the published URL shown in the Pages section.
6. Add that final URL/domain to Monetag. If Monetag requires a custom domain or verification file, follow the exact method shown in your Monetag dashboard.

## Important prototype limitations
- The gift is illustrative/demo-only; it is not a real prize.
- WhatsApp sharing opens a pre-filled share message.
- This front-end does NOT verify shares or count unique referrals. The progress display is intentionally illustrative.
- A real 10-unique-referral unlock needs a backend, unique referral tokens, server-side validation, abuse prevention, and a privacy notice.
- Do not tell users that sharing is verified when it is not. Do not reward or pressure users to click ads, and do not count ad clicks as referrals.
- Monetag approval, ad serving, and earnings are not guaranteed. Follow the current publisher terms and ad-format policies.
