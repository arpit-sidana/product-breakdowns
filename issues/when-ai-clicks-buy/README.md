# How AI Agents Shop

Case A · Article 001 · December 3, 2026

This Product Breakdowns issue follows an agentic purchase from recommendation through merchant quote, buyer approval, payment, and recovery. The research covers the 2026 Black Friday and Cyber Monday shopping period.

- [Substack-ready Word article](2026-12-03%20-%20Case%20A%20-%20Article%20001%20-%20When%20AI%20Clicks%20Buy.docx) includes the protocol guide, reference architecture, purchase preview and buying-rule screenshot.
- [Review a purchase](https://arpit-sidana.github.io/product-breakdowns/issues/when-ai-clicks-buy/prototype.html?case=seller) or [set a buying rule](https://arpit-sidana.github.io/product-breakdowns/issues/when-ai-clicks-buy/prototype.html?case=rule) in the live simulator. [Read the simulator source](prototype.html).
- [Editable protocol, architecture, authorization, and Purchase Preview figures](commerce-architecture.drawio) open in diagrams.net.

## Try the prototype

Choose **Play demo** on either screen to watch the shopping rules and receipt update. The guide highlights the active step and its control or result across five steps. Use **Pause**, **Resume**, or **Stop demo** while watching. When it finishes, choose **Replay demo** or **Try it yourself**. Your previous manual state returns when you exit.

1. Start with Seller changes at the same price. Approve the initial $183 quote and choose Validate and place mock order. Look for the changed seller and return policy, and check that the order and payment counters stay at zero.
2. Try [Merchant response is lost](https://arpit-sidana.github.io/product-breakdowns/issues/when-ai-clicks-buy/prototype.html?case=timeout). Check purchase status and replay the same operation. The receipt should show one order and one captured payment.
3. In [Offers & rules](https://arpit-sidana.github.io/product-breakdowns/issues/when-ai-clicks-buy/prototype.html?case=rule), open **Test an edge case**. Use **Edit rules** beside the disabled simulation to set a Target rule, leaving the $185 cap, mock Rewards card, free returns, and gift receipt selected. Save the permission and choose **Done**. **Simulate merchant update** now runs the original selection. Target’s $15 return fee pauses checkout. Give Best Buy a $195 cap on the mock Household card and choose **Buy with rule** on its $189 offer. The receipt shows $189.00, card ending in 7129, and an included gift receipt. Use **Check status** on Amazon’s $182 offer to verify there is still one order and one payment.

## Run locally and review the behavior

Open `prototype.html` in a browser with its `assets/` folder alongside it. The example uses the black Sony ULT WEAR headphones and a $249.99 reference price. The three retailers are real. Offers, stock, delivery, return terms, cards, orders, and payments are illustrative fixtures. All checks run in the browser. [Sony model](https://electronics.sony.com/audio/headphones/all-headphones/p/whult900n-b) · [Best Buy listing and product photo](https://www.bestbuy.com/product/sony-ult-wear-wireless-noise-cancelling-headphones-black/6576179) · [Target listing](https://www.target.com/p/-/A-1007028982)

The retailer marks are shown to identify the stores in this independent demo. [Amazon mark](https://press.aboutamazon.com/2026/12/amazon-reaches-settlement-with-california-over-disposal-of-household-goods-and-other-waste) · [Best Buy mark](https://corporate.bestbuy.com/best-buy-logo-4/) · [Target mark](https://corporate.target.com/media/collection/b-roll-and-press-materials/target-logos)

The rule check covers SKU, cap, delivery, return fee, gift receipt, expiry, and revocation. The purchase limit is shared across sellers. A checkout retry reuses the original operation ID, and a successful receipt shows the specific seller, total, and payment method. For the responsive review, check the height and baseline of the merchant update controls side by side and the equal-width stack on narrow screens. Change history is tracked in this folder’s Git commits.
