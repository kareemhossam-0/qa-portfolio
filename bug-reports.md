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
