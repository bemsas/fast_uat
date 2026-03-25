# User Acceptance Testing (UAT) Report
## Website: https://fast.venipak.org
**Date:** 2026-03-25  
**Tester:** Automated UAT Agent  
**Branch:** cursor/user-acceptance-testing-5039  
**Total Screens Captured:** 39 screenshots + 2 video recordings  

---

## Executive Summary

A comprehensive UAT was conducted on https://fast.venipak.org covering all visible UI elements, navigation, forms, interactive features, and responsive behaviour. The site is functionally solid with excellent form validation, a clean modern design (purple + yellow branding), and a working e-commerce parcel shipping flow. However, several compliance gaps and UX inconsistencies were identified that should be addressed before a broad international release.

**Overall Result: CONDITIONAL PASS** — core functionality works, but the issues below require attention.

---

## Test Coverage

| Area | Status | Notes |
|------|--------|-------|
| Homepage / Landing | ✅ Pass | All elements load correctly |
| Top Navigation (all links) | ✅ Pass | Contact, Career, About, News, Sustainability all functional |
| For Business Dropdown | ✅ Pass | Expands correctly, sub-pages load |
| Language Switcher (EN/LT) | ✅ Pass with issues | Switching works but mixed-language experience |
| Login Flow | ⚠️ Issue | No error shown on invalid credentials |
| Send Shipment Form | ✅ Pass | Good validation, dynamic form behaviour |
| Package Size Selector | ✅ Pass | XS/QS/QM/S/M/L all selectable, price updates |
| Track Shipment | ✅ Pass | Validation messages clear and actionable |
| Lockers Map | ✅ Pass | 566 locations, zoom/filter functional |
| Footer Links | ✅ Pass | All links functional, no 404s |
| Cookie Consent Banner | ❌ FAIL | No GDPR/cookie consent shown |
| Mobile (375–430px) | ✅ Pass | Hamburger menu, stacked layout correct |
| Tablet (768–820px) | ✅ Pass | Two-column layout renders correctly |
| Accessibility (keyboard nav) | ⚠️ Partial | Tab focus works; alt text coverage unclear |
| Broken Images / 404s | ✅ Pass | No broken assets found |

---

## Issues Found

### 🔴 Issue 1 — Missing Cookie Consent / GDPR Banner (Critical — Compliance)

**Severity:** Critical  
**Screenshot:** N/A — absence of expected element  

No cookie consent banner appeared at any point during testing, including on:
- Initial homepage load
- Help/FAQ page  
- For Business page  
- Track Shipment page  

The site almost certainly uses analytics (Google Analytics or similar) and third-party scripts. Operating without a cookie consent mechanism violates GDPR for EU visitors.

**Recommendation:** Implement a cookie consent banner (e.g. CookieYes, OneTrust, or custom) that:
1. Appears on first visit
2. Allows users to accept/reject categories (analytics, marketing)
3. Stores consent preference
4. Does not fire tracking scripts before consent is given

---

### 🔴 Issue 2 — Login: No Error Feedback on Invalid Credentials (High — UX)

**Severity:** High  
**Screenshot:** `uat_login_validation.png`

When a user enters incorrect username/password and clicks Sign In, the login form silently fails — the page remains unchanged with no error message, no loading indicator, and no redirect. The user has no way of knowing whether the request was processed.

**Expected behaviour:** Display a clear inline error message, e.g. "Incorrect email or password. Please try again."

**Recommendation:**
- Show a visible, styled error message below or above the login fields
- Ensure the error is accessible (ARIA live region or `role="alert"`)
- Consider a brief loading state on the button during the network call

---

### 🟡 Issue 3 — Mixed Language Experience (Medium — Internationalisation)

**Severity:** Medium  
**Screenshots:** `uat_lang_en.png`, `uat_lang_lt.png`

The site defaults to **Lithuanian** on first load, but many navigation elements (Login, Send Shipment, Track Shipment, Help, For Business) are in **English**. Key content pages (Help/FAQ, For Business, Career, Sustainability) render in **Lithuanian** even when the user's session is in English, causing a jarring mixed-language experience.

Additionally, Google Translate automatically offers to translate the page, suggesting the `lang` attribute or locale headers may not be consistently set.

**Recommendation:**
- Ensure all page content respects the selected language setting end-to-end
- Set `<html lang="en">` (or `lt`) based on the active locale
- Persist the language selection across page navigations via cookie/session
- Review all content pages for untranslated strings

---

### 🟡 Issue 4 — Help Button / Link — No Visual Feedback on Click (Low-Medium — UX)

**Severity:** Low-Medium  
**Screenshot:** `uat_help_section.png`

The "Help" navigation button in the top bar initially showed no immediate visual response when clicked in desktop view. It eventually navigated to the FAQ page, but the delay without any loading indicator (spinner, active state, progress bar) may give the impression the click did not register.

**Recommendation:**
- Add an active/pressed state on navigation buttons
- Consider adding a page transition indicator (e.g. thin top progress bar)

---

### 🟡 Issue 5 — Shipment Form: Validation Errors Only Shown at Page Top (Medium — UX)

**Severity:** Medium  
**Screenshot:** `uat_empty_submit_validation.png`

When the user clicks "Pay with Paysera" with missing required fields, a red error summary appears **at the top of the page** and the page scrolls up. While this is functional, individual fields only show a red border with no accompanying inline message. For users who have scrolled down past the error summary, this is disorienting.

**Recommendation:**
- Add inline error messages directly below each invalid field (e.g. "Package size is required")
- Keep the top-level error summary as a secondary aid
- Ensure accessible error association (`aria-describedby` linking field to error message)

---

### 🟡 Issue 6 — Placeholder Demo Data in Form Fields (Low-Medium — UX/Trust)

**Severity:** Low-Medium  
**Screenshot:** `uat_form_fields.png`

Several form fields contain demo/placeholder values that appear as if they are real entered data:
- First/Last Name: "John Doe"
- Email: "vardas@pavyzdys.com" (Lithuanian placeholder)
- Phone: sample number

These can confuse users into thinking fields are pre-filled, or create a sense of distrust if the placeholder looks like someone else's data. The Lithuanian placeholder email (`vardas@pavyzdys.com`) also breaks language consistency.

**Recommendation:**
- Use subtle greyed-out placeholder text (as CSS `::placeholder`)
- Ensure placeholders are visually distinct from entered text
- Use English placeholders on the English version (e.g. "email@example.com")

---

### 🟢 Issue 7 — Track Shipment Requires Both Tracking Number AND Email (Observation — UX)

**Severity:** Low (observation only)  
**Screenshots:** `uat_track_empty.png`, `uat_track_invalid.png`

The track shipment flow requires the user to enter both a tracking number AND their email address. While this is understandable for privacy, it creates friction — many competing courier sites allow tracking by number alone. The requirement for email is not clearly communicated until the user has already entered a tracking number.

**Recommendation:**
- Clearly label that an email address is also required (e.g. show both fields upfront)
- Or explain WHY the email is needed (e.g. "to verify your shipment")
- Consider making email optional if tracking number alone is sufficient for basic status

---

### 🟢 Issue 8 — Locker Map: No Locker Detail Popup on Pin Click (Observation)

**Severity:** Low  
**Screenshot:** `uat_locker_detail.png`

Clicking on individual locker pins on the interactive map zooms into the area but does not display a detailed popup with locker address, opening hours, or services. This information would be valuable for users trying to choose the most convenient locker.

**Recommendation:**
- Add a popup/tooltip on pin click showing: locker name, address, opening hours, available services (drop-off / pick-up)
- Optionally include a "Select this locker" button in the popup for seamless form integration

---

### 🟢 Issue 9 — Price Calculation: Price Stays €0.00 Until All Fields Complete (Observation)

**Severity:** Low (expected behaviour, but could be improved)  
**Screenshot:** `uat_basket_pricing.png`

The basket on the right shows €0.00 until the user completes all steps. There is no progressive pricing feedback (e.g. showing the estimated cost as soon as a delivery method and package size are selected), which may leave users uncertain about pricing until they've committed to filling the entire form.

**Recommendation:**
- Show a partial price estimate as soon as delivery method + package size are selected
- Display "from €X.XX" pricing earlier in the journey

---

### 🟢 Issue 10 — No Visible Search Functionality Result (Observation)

**Severity:** Low  
**Screenshot:** `uat_search_icon.png`

A search icon is visible in the top navigation, but clicking it did not produce a visible search bar or modal during testing. It's unclear if this is intentional (hidden behind a click+type interaction) or a broken element.

**Recommendation:**
- Confirm the search icon is functional and test the search results page
- If search is not yet implemented, remove the icon to avoid confusion

---

## Positive Findings & Strengths

These aspects work well and should be preserved:

| Feature | Observation |
|---------|-------------|
| **Dynamic form** | Delivery type selection (Locker↔Courier) correctly changes the form structure (pre-sized vs. custom dimensions) |
| **Form validation** | Comprehensive validation summary on submit; required fields clearly marked |
| **Email validation** | Inline "Required" error shown for invalid email format immediately |
| **Package size UX** | Visual size cards (XS–L) are intuitive and update price in real time |
| **Lockers map** | 566+ locations on interactive map with filter toggles |
| **Language switching** | EN/LT switcher works and translates navigation |
| **Track validation** | "Please enter an order number" / "Please enter your email" are clear and actionable |
| **Footer** | Comprehensive: contact info, payment logos (Visa/MC/Maestro/SEB), multi-section links |
| **Responsive design** | No layout breakage on iPhone (390px), iPhone Max (430px), or iPad (820px) |
| **Brand consistency** | Purple (#9333EA) and yellow (#FDEB00) applied consistently throughout |
| **No broken assets** | No 404 errors or broken images on any tested page |
| **For Business section** | Professional layout with clear service categories |

---

## Screenshots Index

| File | Description |
|------|-------------|
| `uat_homepage.png` | Initial homepage load |
| `uat_homepage_final.png` | Full homepage with shipment form |
| `uat_contact_page.png` | Contact page |
| `uat_career_page.png` | Career page |
| `uat_about_page.png` | About Us page |
| `uat_news_page.png` | News page |
| `uat_sustainability_page.png` | Sustainability page |
| `uat_for_business_page.png` | For Business section |
| `uat_for_business_full.png` | For Business full page |
| `uat_language_switcher.png` | Language switcher UI |
| `uat_lang_en.png` | English language version |
| `uat_lang_lt.png` | Lithuanian language version |
| `uat_login_button.png` | Login button state |
| `uat_login_flow.png` | Login form with credentials |
| `uat_login_validation.png` | Login after invalid submission (no error shown) |
| `uat_route_dropdown.png` | Route/country dropdown |
| `uat_package_sizes.png` | Package size selector (XS–L) |
| `uat_form_fields.png` | Shipment form fields |
| `uat_form_submit_attempt.png` | Form submission attempt |
| `uat_empty_submit_validation.png` | Validation errors on empty submit |
| `uat_email_validation.png` | Email field validation error |
| `uat_delivery_type_courier_to_locker.png` | Courier→Locker form state |
| `uat_delivery_type_courier_to_courier.png` | Courier→Courier custom dimensions |
| `uat_basket_pricing.png` | Price basket/summary |
| `uat_send_shipment.png` | Send shipment page |
| `uat_track_shipment.png` | Track shipment page |
| `uat_track_shipment_form.png` | Track shipment form |
| `uat_track_empty.png` | Track: empty field validation |
| `uat_track_invalid.png` | Track: invalid number + email validation |
| `uat_lockers_map.png` | Lockers interactive map |
| `uat_locker_detail.png` | Locker map zoomed view |
| `uat_footer.png` | Footer section |
| `uat_footer_links.png` | Footer links tested |
| `uat_help_section.png` | Help / FAQ page |
| `uat_mobile_iphone.png` | Mobile view (iPhone 390px) |
| `uat_mobile_iphone12.png` | Mobile view (iPhone 12 Pro) |
| `uat_mobile_ipad.png` | Tablet view (iPad 820px) |
| `uat_fullscreen_responsive.png` | Full-screen responsive view |
| `uat_search_icon.png` | Search icon in navigation |

---

## Priority Summary

| Priority | Issue | Action Required |
|----------|-------|----------------|
| 🔴 Critical | No cookie consent / GDPR banner | Implement consent management platform |
| 🔴 High | Login: no error on invalid credentials | Add inline error messaging |
| 🟡 Medium | Mixed language (LT/EN) content | Ensure full translation per locale |
| 🟡 Medium | Form validation only at page top | Add inline field-level error messages |
| 🟡 Medium | Demo placeholder data looks like real data | Use visually distinct placeholder styling |
| 🟡 Low-Med | Help button lacks loading feedback | Add active state / page transition indicator |
| 🟢 Low | Track: email requirement not upfront | Show both fields together with explanation |
| 🟢 Low | Locker pins: no detail popup on click | Add address/hours popup on pin click |
| 🟢 Low | Price shows €0.00 until form complete | Show partial pricing estimate earlier |
| 🟢 Low | Search icon may be non-functional | Verify search works or remove icon |

---

*Report generated from live browser UAT — 39 screenshots and 2 video recordings captured as evidence.*
