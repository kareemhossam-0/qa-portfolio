# Bug Reports

## BUG-001 — Quantity stops at the maximum with no message

**Environment:** Web, Chrome on desktop
**Precondition:** logged in to noon.com

**Steps to reproduce**
1. Log in to noon.com
2. Open any product and add it to the cart
3. Open the cart and increase the quantity with the + control
4. Repeat the same steps on a different product with a different limit

**Expected:** when the quantity reaches the maximum, the site shows a message explaining the limit, for example "Only 3 available"

**Actual:** the quantity silently stops at the limit. The limit differs by product (3 for a phone, 10 for a hair mask), and in both cases no message or alert appears.

**Severity:** Low — nothing is broken and the order can still be placed

**Priority:** High — it affects every product on the site, not one item

---

## BUG-002 - Search shows products with no clear match to the query

**Environment:** Noon Egypt, English site, desktop web

**Steps to reproduce**
1. Open the Noon Egypt website.
2. Enter `zzqvxmptk` in the search box and submit the search.
3. Check the results heading and the first row of products.

**Expected:** If no products match the query, the page shows a no-results message. Any suggested products are clearly labeled as suggestions.

**Actual:** The page displayed `1K+ Results for "zzqvxmptk"`. The first row included two decorative letter-Z keychains and a school backpack, with no clear match to the query in their visible titles. This observation is limited to the first row; the full result set was not reviewed.

**Suggested severity:** Low. The results page loads, but the heading can make shoppers think unrelated-looking items match their search.

**Priority:** Medium - the search page is where every search lands, so a misleading heading reaches more users than one product page




<img width="1600" height="900" alt="WhatsApp Image 2026-12-16 at 9 39 13 PM" src="https://github.com/user-attachments/assets/33a540e2-f121-4de5-9735-0bb8bf27f4f2" />


**Tracked in Jira: KAN-5**

---

