# Supermetrics Data Activation - Web Tag - Legacy Audience Match

## ⚠️ IMPORTANT
This Google Tag Manager (GTM) template is not the main and complete version of the Supermetrics Data Activation - Web Tag. 
This template only implements the Audience Match capability for the Legacy Audience type.

Please use the official main tag template available here for all the most recent features: [Supermetrics Data Activation - Web Tag 🔗](https://github.com/Supermetrics-Professional-Services/sm-data-activation-web-tag)


## 📋 Prerequisites
Before configuring your tags, you will need:
* **Your Site ID:** A unique number identifying your CDP instance (found in your Data Activation admin panel).
* **A Tracking Identifier (UUID):** A stable identifier for the user. We highly recommend using this template to generate a first-party `_svtri` cookie (see *Tag Types* below).

---

### Audience Match - Custom event (Legacy Audience Match)
**What it does:** Queries the CDP in real-time to check if the current user belongs to specific audiences (segments), allowing you to personalize the website or trigger specific third-party marketing tags.
* **Configuration:** Input a comma-separated list of Audience API IDs (e.g., `1234_1, 1234_2`).
* **The Output:** The tag always pushes a custom event named `smda_audience_match` to the GTM dataLayer, regardless of whether any audience matched. It includes two parameters:
  * `matched_audience_ids` — an array of the IDs of all matched audiences (e.g. `['1234_1', '1234_3']`), or `null` if none matched.
  * `matched_audiences_data` — an object keyed by matched audience ID, each containing the segment payload returned by the CDP (e.g. `{'1234_1': {'lastProduct': 'snowboarding'}}`), or `null` if none matched.
* **Use Case:** Create downstream Custom HTML tags that fire on the `smda_audience_match` event. Use `matched_audience_ids` to identify which audiences matched and `matched_audiences_data` to access segment-specific properties for personalisation or targeting.

#### Setting up downstream activation tags

Before creating any activation tag, you need **two GTM variables** to expose the event parameters:

1. In GTM, go to **Variables → New → Data Layer Variable**.
2. Set **Data Layer Variable Name** to `matched_audience_ids`. Name the variable `dl - matched_audience_ids` and save.
3. Repeat for a second variable: set **Data Layer Variable Name** to `matched_audiences_data`. Name it `dl - matched_audiences_data` and save.

Then, for each activation tag below:

* **Tag type:** Custom HTML
* **Trigger:** Custom Event — Event Name: `smda_audience_match`

---

#### Example A — Meta (Facebook) Pixel: fire a custom event per matched audience

This tag initialises the Meta pixel (if not already present on the page) and fires one `trackCustom` event per matched audience ID. The audience ID is passed as a parameter so you can use it as a custom signal in Facebook Ads Manager.

```html
<script>
(function() {
  // Replace with your Facebook Pixel ID
  var fb_id = '1111111111111111';

  // Matched audiences from the smda_audience_match dataLayer event
  var matched_audiences = {{dl - matched_audience_ids}} || [];

  // Load Facebook pixel stub if not already loaded
  if (!window.fbq) {
    (function(f, b, e, v, n, t, s) {
      if (f.fbq) return;
      n = f.fbq = function() {
        if (!n.callMethod) {
          n.queue.push(arguments);
        } else {
          n.callMethod.apply(n, arguments);
        }
      };
      if (!f._fbq) f._fbq = n;
      n.push = n;
      n.loaded = !0;
      n.version = '2.0';
      n.queue = [];
      t = b.createElement(e);
      t.async = !0;
      t.src = v;
      s = b.getElementsByTagName(e)[0];
      s.parentNode.insertBefore(t, s);
    })(window, document, 'script', 'https://connect.facebook.net/en_US/fbevents.js');
  }

  fbq('init', fb_id);

  // Fire a custom event for each matched audience ID
  for (var i = 0; i < matched_audiences.length; i++) {
    fbq('trackCustom', 'SM_DA_audience', { Audience: matched_audiences[i] });
  }

})();
</script>
```

> **Note:** If you already have a standard Meta base pixel tag firing on all pages, you do not need to include the pixel stub above — just keep the `fbq('init', ...)` and `fbq('trackCustom', ...)` calls.

---

#### Example B — Google Ads: fire a remarketing conversion per matched audience

This tag maps each Data Activation Audience ID to a specific Google Ads conversion label and fires a remarketing-only conversion event for each match. A 4-hour localStorage throttle prevents the same conversion from firing repeatedly on subsequent page views within the same session.

**Prerequisites:** A Google Ads tag or Google Tag (`gtag.js`) must already be loaded on the page, defining `window.gtag`.

```html
<script>
(function() {
  // Map your Data Activation Audience IDs to their Google Ads conversion labels
  var mapping = {
    '1090_1': 'AW-111111111/AxxxxxxxxxADEJ6r38MD',
    '1090_2': 'AW-111111111/BxxxxxxxxxADEJ6r38MD',
    '1090_3': 'AW-111111111/CxxxxxxxxxADEJ6r38MD',
    '1090_4': 'AW-111111111/DxxxxxxxxxADEJ6r38MD'
  };

  // Guard: gtag must be available (loaded by your Google Ads / Google Tag)
  if (typeof window.gtag !== 'function') return;

  // Matched audiences from the smda_audience_match dataLayer event
  var matched_audiences = {{dl - matched_audience_ids}} || [];

  // Throttle: avoid re-firing the same conversion more than once every 4 hours
  var _sm_da_sent = {};
  try {
    _sm_da_sent = JSON.parse(localStorage.getItem('_sm_da_sent')) || {};
  } catch(e) {}

  var now = +new Date();
  var fourHours = 14400000;

  for (var i = 0; i < matched_audiences.length; i++) {
    var cur_audience_id = matched_audiences[i];
    var conversionLabel = mapping[cur_audience_id];

    // Skip if this audience has no Google Ads mapping
    if (!conversionLabel) continue;

    // Skip if this conversion was already fired within the last 4 hours
    if (_sm_da_sent[cur_audience_id] && (_sm_da_sent[cur_audience_id] > now - fourHours)) continue;

    // Fire the Google Ads remarketing conversion
    gtag('event', 'conversion', {
      send_to: conversionLabel,
      aw_remarketing_only: true
    });

    _sm_da_sent[cur_audience_id] = now;
  }

  try {
    localStorage.setItem('_sm_da_sent', JSON.stringify(_sm_da_sent));
  } catch(e) {}

})();
</script>
```

> **How to find your conversion label:** In Google Ads, go to **Goals → Conversions → New conversion action → Website**. The `send_to` value is shown in the tag snippet as `AW-XXXXXXXXX/YYYYYYYYYYY`. Use `aw_remarketing_only: true` to signal that this conversion is for audience targeting only, not bid optimisation.

***

### 💡 A Note for Reviewers & Developers
This template utilizes standard GTM Sandboxed JavaScript APIs. For security and compliance:
* It does **not** use wildcard script injections (`injectScript` is strictly limited to the trusted Audience Match and Orchestration Match endpoints).
