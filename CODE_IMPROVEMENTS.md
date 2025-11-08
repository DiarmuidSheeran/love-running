# Code Improvements Suggestions

This document outlines three key improvements that could be made to the Love Running codebase.

## 1. Fix Spelling Errors Throughout the Site

**Issue:** Multiple spelling errors exist across the HTML files that affect the professionalism and accuracy of the content.

**Location:**
- `index.html:95` - "Wednsday" should be "Wednesday"
- `index.html:41` and `index.html:97, 113` - "Pheonix" should be "Phoenix"
- `gallery.html:39` - "joggingr" should be "jogging"
- `gallery.html:42` - "runner" should be "runners"

**Impact:** These spelling mistakes reduce the professional appearance of the site and may confuse users about event locations and schedules.

**Recommendation:** Conduct a thorough spell-check of all content and implement a review process for future content updates.

---

## 2. Fix Duplicate Active Navigation State in Gallery Page

**Issue:** The gallery page has two navigation items marked with the `active` class simultaneously.

**Location:** `gallery.html:23` and `gallery.html:26` both have `class="active"` applied

```html
<li>
    <a href="gallery.html" class="active">Gallery</a>
</li>
<li>
    <a href="index.html" class="active">Home</a>
</li>
```

**Impact:** This creates visual confusion as both the Gallery and Home navigation items will appear active when viewing the gallery page, making it unclear which page the user is currently on.

**Recommendation:** Remove the `active` class from the Home link on `gallery.html:26`, keeping it only on the Gallery link.

---

## 3. Correct Asset Folder Typo and Inconsistent Font Awesome Usage

**Issue:** The assets folder is misspelled as "assests" throughout the project, and there are inconsistent Font Awesome script references across pages.

**Location:**
- Folder name: `/assests/` should be `/assets/`
- All HTML files reference `href="assests/css/style.css"`
- `index.html:144` uses Font Awesome kit `c46f318273.js`
- `sign-up.html:65` uses Font Awesome kit `b83175b9a4.js`
- `gallery.html:64` uses Font Awesome kit `c46f318273.js`

**Impact:**
- The misspelled folder name creates technical debt and confusion for developers
- Using different Font Awesome kits across pages may load unnecessary resources and cause inconsistent icon availability
- The sign-up page is missing `rel="noopener"` and `aria-label` attributes on social media links that exist in the other pages

**Recommendation:**
1. Rename the folder from `/assests/` to `/assets/` and update all references
2. Standardize on a single Font Awesome kit across all pages
3. Ensure consistent accessibility attributes (rel, aria-label) on all external links, particularly in the footer

---

## Summary

These improvements focus on:
1. **Content quality** - fixing spelling errors for professionalism
2. **User experience** - correcting navigation states for clarity
3. **Code quality and consistency** - standardizing asset naming, script references, and accessibility practices

Addressing these issues will improve the overall quality, maintainability, and user experience of the Love Running website.
