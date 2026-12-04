# How AI Agents Shop

Case A · Article 001 · December 3, 2026

This Product Breakdowns issue follows an agentic purchase from recommendation through merchant quote, buyer approval, payment, and recovery. The research covers the 2026 Black Friday and Cyber Monday shopping period.

- [Substack-ready Word article](2026-12-03%20-%20Case%20A%20-%20Article%20001%20-%20When%20AI%20Clicks%20Buy.docx) includes the protocol guide, reference architecture, purchase preview and buying-rule screenshot.
- [Review a purchase](https://arpit-sidana.github.io/product-breakdowns/issues/when-ai-clicks-buy/prototype.html?case=seller) or [set a buying rule](https://arpit-sidana.github.io/product-breakdowns/issues/when-ai-clicks-buy/prototype.html?case=rule) in the live simulator. [Read the simulator source](prototype.html).
- [Editable protocol, architecture, authorization, and Purchase Preview figures](commerce-architecture.drawio) open in diagrams.net.

## Try the prototype

1. Start with Seller changes at the same price. Approve the initial $183 quote and choose Validate and place mock order. Look for the changed seller and return policy, and check that the order and payment counters stay at zero.
2. Try [Merchant response is lost](https://arpit-sidana.github.io/product-breakdowns/issues/when-ai-clicks-buy/prototype.html?case=timeout). Check purchase status and replay the same operation. The receipt should show one order and one captured payment.
3. In [Offers & rules](https://arpit-sidana.github.io/product-breakdowns/issues/when-ai-clicks-buy/prototype.html?case=rule), open **Edit rules** and save the $185 North Market rule on the mock rewards card. Give Bay Audio Outlet a $195 cap on the household card, with free returns. The $183 listing pauses when you choose **Check offer**. The $189 listing allows **Buy with rule**. Use **Check status** on another listing to verify there is still one order and one payment. Open **Test an edge case** for delivery, expiry, and other scenarios.

The current simulator uses fixed scenarios and fictional orders. It takes no credentials or payment details and makes no payment or network requests. Change history for the article and simulator is tracked in this folder’s Git commits.
