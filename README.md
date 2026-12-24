# open links in app: how to make YouTube, Amazon, and Spotify links open the right app, plus when LinkTwin is worth paying for

If a link keeps opening a website, the fix depends on **where you tap it**:

- **In Safari or Chrome:** the app must be installed and allowed to handle that website’s links. On Android, check “Open supported links.” On iPhone, long-press the link and choose the app.
- **Inside Instagram, TikTok, or Facebook:** the link often opens in that platform’s built-in browser first. Changing your phone’s default-app settings frequently does nothing because the operating system may never receive the tap.
- **When you are sharing the link, rather than tapping it:** a smart-link service such as LinkTwin can route visitors toward the native app and provide an alternative when the app cannot open.

For most people troubleshooting their own phone, start with the free settings below. If you are a creator or affiliate marketer whose audience taps links from social media, [👉 try LinkTwin’s free plan and make your first smart links](https://linktw.in/?ref=647817) before paying for anything.

**Disclosure:** the LinkTwin links in this article are affiliate links. If you subscribe through them, I may earn a commission at no extra cost to you.

## LinkTwin pricing, limits, and the links to buy

| Plan | Price and billing | What you get, and the main catches | Buy or start |
| --- | --- | --- | --- |
| **Free** | $0; no credit card | 10 links, 500 clicks per month, 5 bio pages, opens 100+ supported apps. Once you reach 500 clicks, links stop redirecting until the next cycle or an upgrade. | [ Start with LinkTwin Free](https://linktw.in/?ref=647817) |
| **Small** | $14/month when billed yearly; $168 for the year | Paid plans include unlimited clicks and the full routing feature set, click analytics, QR codes, affiliate and UTM parameter support, and other tools listed below. Branded custom domains are not included at this level. | [ Choose LinkTwin’s entry paid plan](https://linktw.in/?ref=647817) |
| **Medium** | Shown as $36/month and $432 billed annually | Adds custom domains, so links can use an address such as `go.yourbrand.com`, along with removing the LinkTwin badge. Confirm the billing selector on the live card if you want monthly rather than annual billing. | [ Get LinkTwin Medium with a custom domain](https://linktw.in/?ref=647817) |

LinkTwin’s pricing material also refers to three paid plans, but the name and price of the remaining higher tier cannot be verified from the official pricing text available to me. Rather than invent a figure, check the live plan cards for anything above Medium. You can [👉 open LinkTwin and compare the current plan cards](https://linktw.in/?ref=647817) before checkout.

### The terms worth reading before you pay

- **Paid clicks are unlimited.** A post going viral will not push you into a per-click overage bill. That is a meaningful difference from services that charge per click, although “unlimited clicks” does not mean every routing scenario is guaranteed to open an app.
- **The refund guarantee has a usage condition.** To get the advertised 100% refund, ask within **7 days of purchase** and use **no more than 2,000 clicks**. Test on your real channels during that window, not after you have run a large campaign for a month.
- **Cancellation does not delete your links.** Your account moves to Free, and existing links remain online within Free’s limits. In particular, their behavior can change once they are subject to Free’s 10-link and 500-click allowances.
- **Custom domains start at Medium.** If `go.yourbrand.com` matters to your brand, Small will not be the final tier you want.

## First, why links open the browser

A normal web address does not automatically belong to an app. On iPhone, an app claims particular web addresses through **Universal Links**. On Android, it uses verified **App Links**, with additional user controls for domains.

That produces two common surprises:

1. If the app is not installed, the website is usually the only sensible destination.
2. Since Android 12, a web link generally opens an app only when that app is approved for the specific domain—through verification or through your settings. Otherwise, Android uses the default browser.

There are also cases where your phone remembers an earlier preference, the link points to a subdomain or path the app never registered, or the website’s verification file is misconfigured. Reinstalling the app sometimes helps on iOS because it can prompt the system to fetch the association again, but it will not fix a link the developer never configured.

Typing a URL into Safari’s address bar is a poor test. Apple’s documented behavior says a URL entered directly there does not open the app. Tapping it from Notes, Messages, email, or another website is a better test.

## Make links open in an app on your own phone

### iPhone and iPad

There is no general per-app “open supported links” switch like Android’s. Try these steps in order:

1. **Install the app and open it once.** Universal Links only launch an installed app.
2. **Long-press a link from the website.** If the menu offers the app, select it. Apple’s documentation says this preference becomes the default for that domain, and you can change it later by making a different choice.
3. **Have no tappable link? Use Notes.** Paste the address into a new note, then long-press it there.
4. **Look for the website’s “Open” banner in Safari.** Some sites provide one when their app is installed, but not every site does.
5. **If a domain consistently opens in Safari, try reinstalling the app.** This can cause iOS to retrieve its association information again. It is a troubleshooting step, not a guaranteed fix.

Also consider where the link is sitting. Apple documents that a link to the site you are already browsing can remain in Safari. A link from Notes or another domain is therefore a more informative test than tapping a same-site link at the bottom of that site.

If you specifically want links to open from Safari while also removing tracking parameters, a dedicated Safari extension is a better fit than a link generator. **Open Links in Apps** is one example: it is a separate utility, not LinkTwin, and offers a free starting tier with one active preset and a $2.99 lifetime Premium upgrade. Its Premium option unlocks unlimited active presets and profiles. It requires iOS/iPadOS 18 or later, and its role is cleaning and redirecting links on your own device—not converting URLs for an audience on social media.

### Android

Android gives you much more direct control:

1. Open **Settings → Apps**.
2. Choose the app you want to open the links, such as YouTube or Amazon. You may need **See all apps** first.
3. Tap **Open by default**.
4. Enable **Open supported links**.
5. Under **Links to open in this app**, tick the relevant domains, or use **Add link** where that option appears.

Menu labels differ between Pixel, Samsung, Xiaomi, and other versions of Android, so look for the meaning of the setting rather than exact wording.

If a different app keeps taking over, open that app’s **Open by default** page and clear its defaults or switch off its supported-link handling. Android generally allows only one app at a time to be associated with a particular domain. You can also long-press some links and choose an “Open in [app]” option when it appears.

For Firefox on Android, there is a separate browser setting. It is off by default; open Firefox’s menu, go to **Settings**, find **Open links in external apps** under Advanced settings, and choose **Always**, **Ask before opening**, or **Never**. If Firefox is where your links open, fixing this setting can matter just as much as the Android app setting.

## Why Instagram and TikTok ignore those settings

A link tapped in Instagram or TikTok commonly loads in that app’s embedded browser. The social platform controls whether a tap is handed to the operating system, so Universal Links and App Links may never get a clean opportunity to run.

That creates practical problems beyond inconvenience. An Amazon link opening in Instagram’s browser may not be signed into your Amazon app. A YouTube link may load a web page where subscribing is less immediate. These are web sessions, even when you are logged into the same account in the native app.

Two manual workarounds often help when you are the person tapping:

- Use the social app’s menu to open the page in **Safari or Chrome**, then tap the destination link there.
- Copy the link and paste it into **Notes** on iPhone, or another app where it becomes tappable, then long-press or tap it.

Creators cannot ask every follower to do that reliably. This is the problem LinkTwin is designed to solve.

## What LinkTwin actually adds

LinkTwin turns a destination into its own smart link. Its core pitch is that links shared in Instagram, TikTok, Facebook, Stories, bios, messages, ads, or QR codes should lead people into destinations such as YouTube, Amazon, and Spotify rather than leaving them in a social app’s browser.

The useful parts depend on how you work:

- **Fast creation:** paste a link and create a smart link, use the mobile Share sheet, or paste an entire caption and replace the links inside it. Chrome and Firefox extensions and an API are also part of the wider product.
- **Fallback-oriented routing:** LinkTwin positions its links around getting visitors out of in-app browsers and into apps. Its official TikTok explanation says TikTok takes **two taps** and that the link shows people which ones—an important qualification to LinkTwin’s simple marketing phrase “every link opens in the app.”
- **QR codes:** you can create and download a QR code, with scanning intended to follow the same routing as tapping.
- **Analytics:** paid features cover clicks by country, device, source, and related dimensions. Its mobile app also lists click and unique-click views over custom periods, plus cities, referrers, browsers, devices, languages, and busiest hours.
- **Amazon and affiliate support:** UTM and affiliate parameters pass through. LinkTwin also offers Amazon Associates tag handling and geographic routing, so a German visitor can go to Amazon.de while a UK visitor goes to Amazon.co.uk.
- **Targeting and testing:** device, country, and browser-language destinations, A/B tests, expiration dates, password protection, custom aliases, and custom social previews are listed among its capabilities. Some are aimed at advanced campaigns rather than someone sharing one YouTube URL.

If those features match your work, [👉 create a LinkTwin link free and test it on your own audience channels](https://linktw.in/?ref=647817). Keep the refund clock in mind only if you move to a paid plan; free testing is the cleaner first step.

## The TikTok limitation you should take seriously

LinkTwin is not a magic override for platform policy. Its own pricing FAQ describes a guided two-tap flow on TikTok, while independent plan analysis reports that organic TikTok posts can block deep linking even though paid TikTok ads behave differently.

Those observations are compatible: a link can help a visitor escape or reach the destination without delivering a one-tap, automatic app launch in every TikTok context.

Treat TikTok organic traffic as a channel to test, not a channel where an app open is guaranteed. Instagram’s built-in browser can also change behavior after an app or OS update. No web service receives a completely reliable signal from the destination app confirming that your link caused a successful app launch.

LinkTwin itself reports a **200% conversion uplift** compared with standard links trapped in in-app browsers. Treat that as the company’s marketing figure, not a universal benchmark. Your result depends on the destination, audience, offer, traffic source, and whether people already have the app. Test against your ordinary link and judge completed actions—subscriptions, purchases, or other downstream conversions—rather than clicks alone.

## LinkTwin versus other ways to open links in apps

These tools solve related but different problems. Buying a link-in-bio deep-link service will not repair link handling on your own Android phone, and a phone setting will not help your Instagram followers.

| Option | Best for | Cost and main limitation |
| --- | --- | --- |
| **Phone settings, long-press menus, and external-browser options** | Fixing links you tap yourself | Free. Does not solve most links shared with an audience inside social apps. |
| **LinkTwin** | Creators, affiliates, marketers, and shops sharing links across social platforms | Free tier for testing; paid plans start at $14/month billed yearly. TikTok organic behavior can still require extra steps. Built for app routing and link management; don’t buy it solely as a general-purpose website builder. |
| **OpenInApp on Android** | Someone who wants a simple personal link converter and QR codes | Free and ad-supported. Supports 70 apps, including 58 shopping apps, converts links on the device, and offers web fallback. Its Google Play data-safety declaration says it may collect and share location and app-activity data categories with third parties, so read that alongside its “links are not stored on our servers” claim. |
| **Open Links in Apps on iOS** | Safari users who want app routing, tracking-parameter removal, per-site rules, and presets | Free with one active preset; $2.99 lifetime Premium. Requires iOS/iPadOS 18+; lifetime unlock is specific to this separate product, not LinkTwin. |
| **OpenOut** | Creators who want a link-in-bio page plus app-attempt routing and help leaving restricted in-app browsers | Free page includes one page with up to three links; its breakout flow has monthly limits on Free. Its app-opening behavior is explicitly a best-effort attempt with web fallback, not a guaranteed launch. |

If your need is simply “my YouTube links open Safari on my phone,” LinkTwin is probably unnecessary. Change the device settings first. If your need is “people tap my Amazon link from Instagram and land in a logged-out browser,” LinkTwin is addressing the actual bottleneck.

## A 10-minute test before you spend a dollar

Run this test with the free plan, using a destination you genuinely promote:

1. Create one LinkTwin link and keep your ordinary URL for comparison.
2. Send it to yourself through **Instagram messages, WhatsApp, email, and TikTok**, not just your phone’s browser.
3. Test on both an iPhone and an Android device if you can, with the destination app installed.
4. Check that it opens the **specific content**, such as the correct video or product, rather than merely the app’s home screen.
5. Test again with the destination app uninstalled or on desktop. Confirm that visitors still have a usable web destination.
6. For TikTok, count the taps and watch for any browser-escape instruction. Decide whether that friction is acceptable for your audience.
7. Put the link in the real placement you use—a bio, Story, caption, DM, or QR code—and test there. Routing can differ by placement.
8. Record downstream results. A click is not an app open, and an app open is not a sale.

Repeat the important tests after major app or OS updates. Embedded browsers are controlled by the platform you post on, so yesterday’s behavior is not a permanent contract.

## Which option should you choose?

Choose **Free** if you publish a modest number of links, can stay under 500 clicks a month, or want to validate the idea. Do not start on Free for a campaign whose launch-day traffic matters: hitting the monthly click limit stops redirections until the next cycle or an upgrade.

Choose **Small** if fixed pricing and unlimited clicks appeal to you, you do not need a custom domain, and your tests show a real improvement over ordinary URLs. At $14/month billed yearly, it is easy to budget for, and a viral post does not turn into a click-based invoice.

Choose **Medium** when your own domain and removing the LinkTwin badge are worth the higher price. Do not pay for Medium just to get basic deep linking; the core routing features are not the main reason to step up.

For everyone else, change the settings on your phone first. For creators and affiliates who have now confirmed that social in-app browsers are the leak, [👉 start free with LinkTwin and test it on your real traffic](https://linktw.in/?ref=647817) is the sensible next move. Upgrade only after the link survives your Instagram and TikTok tests—and, if you buy a paid plan, complete your broader testing within the seven-day, 2,000-click refund conditions.
