# Mage2Expert Spin To Wheel – Hyvä Compatibility

Makes [Mage2Expert Spin To Wheel](https://magentoexpert.co.in/extensions/spin-to-wheel.html) work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: campaigns, segments and odds, eligibility, coupon
generation, coupon emails, reports and admin settings. This module only replaces the storefront widget,
which the base module loads through RequireJS and jQuery UI, with a small vanilla script that renders the
same markup, so the base module's stylesheet still applies.

Without it, the "Spin to Win" button never appears on Hyvä, and the campaign preview page stays empty.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Spin To Wheel](https://magentoexpert.co.in/extensions/spin-to-wheel.html) (`mage2expert/module-spin-to-wheel`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-spin-to-wheel
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured in **Marketing → Spin To Wheel** campaigns:

- Trigger button in every position, shown after a delay or a scroll percentage, on the selected pages
- Split view (form and wheel side by side) and full view (form, wheel and result one after another),
  popup and sidebar layouts
- Welcome form with logo, colours, background image, name and email fields and the progress bar
- The wheel with segment colours and labels, pointer, inner circle and centre logo; it lands on the
  segment chosen by the server
- Result form with the coupon code, expiry date and "Shop Now" button; "View My Coupon" button after a win
- Messages from the server, such as "already tried your luck"
- The admin campaign preview page
- Works with Hyvä's Content Security Policy (strict CSP) mode (no template `eval`)

## How it works

On Hyvä themes the base module's trigger and preview templates are replaced by versions that load the
same campaign data from the base module's controllers and build the popup with plain DOM code. Luma
themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
