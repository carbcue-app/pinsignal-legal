# PinSignal site

Static GitHub Pages site for PinSignal: landing page, privacy policy, support, and affiliate pages.

The live site is at https://carbcue-app.github.io/pinsignal-legal/.

## Google tag and conversion tracking

`index.html` has one clearly marked config object, `PINSIGNAL_GOOGLE_TAG`, in the script at the bottom of the file. Leave every ID empty until you are ready to measure ads. With no ID set, the page does not load gtag.js or any other Google tag.

```js
var PINSIGNAL_GOOGLE_TAG = {
  ga4MeasurementId: "",
  googleAdsId: "",
  googleAdsConversionLabel: ""
};
```

To turn measurement on:

1. Open `index.html` and find the comment `Google tag config for Search ads measurement`.
2. Set `ga4MeasurementId` to your GA4 Measurement ID (`G-XXXXXXXXXX`) if you want GA4 events.
3. Set `googleAdsId` to your Google Ads tag ID (`AW-XXXXXXXXX`) if you want Ads conversion tracking.
4. For Google Ads, also set `googleAdsConversionLabel` to the conversion label from the Ads conversion action. The label is the part after the slash in `AW-XXXXXXXXX/CONVERSION_LABEL`.
5. Save, commit, and publish the site.

You can set a GA4 ID, a Google Ads ID, or both. After an ID is set:

- The page loads `gtag.js` for that ID.
- Each **Add to Chrome** click sends a GA4 `add_to_chrome` event and/or a Google Ads `conversion` event.
- Those events include any `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, and `utm_term` values from the visit (or the landing-page defaults when the visit has no UTM parameters).

Google Ads conversion events are sent only when both `googleAdsId` and `googleAdsConversionLabel` are filled in.

## UTM pass-through

Chrome Web Store install links on the landing page keep working without JavaScript. Their default URL includes `utm_source=pinsignal_site&utm_medium=landing`.

When a visitor arrives with any of `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, or `utm_term`, the page copies those same parameters onto every Chrome Web Store link so store install stats can credit the visit.
