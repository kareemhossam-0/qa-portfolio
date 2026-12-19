# Test Cases

## TC-001 — Cart total equals product price plus delivery plus tax

**Product:** noon.com (web)
**Precondition:** logged in with a user account

**Steps**
1. Open noon.com
2. Open a Samsung Galaxy S Ultra product page and note the displayed price
3. Add the product to the cart
4. Open the cart

*Expected:* the total equals the merchant price plus delivery plus tax, and matches the price shown on the product page

*Actual:* the total matched the product price, delivery was free, and no tax was added

*Result:* Pass

---

## TC-002 — Quantity cannot exceed the merchant's stock limit

**Product:** noon.com (web)
**Precondition:** a product is in the cart

**Steps**
1. Open the cart
2. Increase the quantity with the + control past the maximum
3. Repeat on a second product with a different limit

*Expected:* when the maximum is reached, the site shows a message explaining the limit

*Actual:* the quantity silently stops at the limit, with no message

*Result:* Fail — see BUG-001

--- 

## TC-003 - Smartphone filter with Samsung selected

**Product:** noon.com

**Precondition:** The Noon home page is open.

**Steps***
1. Open *Electronics & Mobile* from the home page.
2. Select the *Smartphone* category.
3. Select *Samsung* as the brand.
4. Check the product types in the filtered results.

*Expected:* Only smartphones appear in the filtered results, with no screens or accessories.

*Actual:* Only smartphones appeared. No screens or accessories appeared.

*Result:* Pass

---

## TC-004 - Removing the Samsung filter keeps the Smartphone filter active

**Product:** noon.com

**Precondition:** The Smartphone category and Samsung brand filters are both active.

**Steps**
1. Remove only the **Samsung** brand filter.
2. Check whether the **Smartphone** category filter is still active.
3. Check the product types in the results.

**Expected:** The Smartphone filter stays active, and the results still show smartphones.

**Actual:** After removing Samsung, the Smartphone filter stayed active and the results showed different phone models.

**Result:** Pass

---

## TC-005 - Search for a term with no matching products

**Product:** noon.com (web)

**Precondition:** the noon home page is open

**Steps**
1. Type `zzqvxmptk` in the search box and submit.
2. Read the results heading above the product grid.
3. Check the first row of products against the search term.

**Expected:** If nothing in the catalogue matches the term, the page shows a no-results message. If it shows suggested products instead, they are clearly labelled as suggestions.

**Actual:** The heading read "1K+ Results for zzqvxmptk", and the first row showed two decorative letter-Z keychains and a school backpack, with no clear match to the term in their visible titles. Only the first row was reviewed.

**Result:** Fail - see BUG-002
