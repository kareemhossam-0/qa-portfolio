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

**Steps**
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

---

## TC-006 - Registration form rejects malformed email addresses

**Product:** jumia.com.eg (web)

**Precondition:** the sign-in / register form is open

**Steps**
1. Enter `test@` in the email field and submit.
2. Enter `test@test` (no dot and no domain suffix) and submit.
3. Try to type a space before a valid email address.

**Expected:** The form rejects an incomplete or malformed email address, tells the user why, and never accepts a value it cannot use.

**Actual:** Both `test@` and `test@test` were rejected with the message "البريد الإلكتروني أو رقم الهاتف الذي تم إدخاله غير صالح". The field also blocks typing a space, so a leading-space value cannot be entered at all.

**Result:** Pass

---

## TC-007 - Error message clears when the invalid email is corrected

**Product:** jumia.com.eg (web)

**Precondition:** the sign-in / register form is open

**Steps**
1. Enter `test@` in the email field and submit, so the invalid-format error appears.
2. Correct the field to `kareem.test@example.com` without submitting.
3. Look at the error message.

**Expected:** Once the field holds a valid address, the error message clears, so the user is not told the value is invalid while it is valid.

**Actual:** The red error message stayed on screen after the field was corrected, before resubmitting.

**Result:** Fail - UX observation, low severity, not a functional defect

---

## TC-008 - Search for a term with no matching products shows a no-results message

**Product:** jumia.com.eg (web)

**Precondition:** the Jumia home page is open

**Steps**
1. Type `zzqvxmptk` in the search box and submit.
2. Read the message on the results page.

**Expected:** The page tells the user there are no results for the term, and offers a way to continue.

**Actual:** The page showed "لا توجد نتائج بحث عن "zzqvxmptk"" with three short suggestions and a "العودة للصفحة الرئيسية" button. No unrelated products were listed as results.

**Result:** Pass

<img width="1600" height="501" alt="WhatsApp Image 2026-12-19 at 5 28 20 PM" src="https://github.com/user-attachments/assets/7a6a5cdd-2fea-434c-b2db-42ee353f2494" />
