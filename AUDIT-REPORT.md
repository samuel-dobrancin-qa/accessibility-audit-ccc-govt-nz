# Accessibility & Best Practices Audit
## Christchurch City Council — ccc.govt.nz
**Auditor:** Samuel Dobrančin  
**Date:** March 2026  
**Tools:** Google Lighthouse 13.0.2 · Axe DevTools  
**Page audited:** Homepage — https://ccc.govt.nz  
**Standards reference:** WCAG 2.1 · Web Content Accessibility Guidelines

---

## Executive Summary

An automated accessibility and best practices audit was conducted 
on the Christchurch City Council homepage using Google Lighthouse 
and Axe DevTools. The audit identified 8 accessibility violations 
and 5 critical best practices failures including 4 high-severity 
security header gaps and aggressive third-party ad tracking on a 
public government website.

| Category | Score | Status |
|---|---|---|
| Accessibility | 76 / 100 | Needs improvement |
| Best Practices | 54 / 100 | Poor |
| WCAG 2.1 Compliance | Partial | Fails on multiple criteria |

---

## Methodology

Two industry-standard automated tools were used in combination:

**Google Lighthouse** — broad automated scanning across 
accessibility, best practices, SEO and performance. Flags 
technical violations and scores the page against web standards.

**Axe DevTools by Deque Systems** — deep accessibility scanner 
used by professional auditors worldwide. Provides precise WCAG 
violation mapping, affected element counts, and remediation 
guidance.

> Note: Automated tools detect approximately 30–40% of 
> accessibility issues. Manual testing with assistive technology 
> (screen readers, keyboard-only navigation) would surface 
> additional findings not captured here.

---

## Accessibility Violations

### 1. Images missing alternative text
**Severity:** Critical  
**WCAG criterion:** 1.1.1 Non-text Content (Level A)  
**Detected by:** Lighthouse + Axe  
**Axe instances found:** 1 element

Images without alt attributes are completely invisible to screen 
reader users. A screen reader will either skip the image entirely 
or announce the filename, which provides no useful context.

**Impact:** Blind and low-vision users cannot access visual 
information conveyed by these images.

**Recommendation:** Add descriptive alt text to all informative 
images. Decorative images should use `alt=""` to be explicitly 
ignored by screen readers.

---

### 2. Insufficient colour contrast
**Severity:** Serious  
**WCAG criterion:** 1.4.3 Contrast Minimum (Level AA)  
**Detected by:** Lighthouse + Axe  
**Axe instances found:** 1 element

Text elements do not meet the minimum contrast ratio of 4.5:1 
for normal text or 3:1 for large text against their background 
colour. Low contrast text is difficult or impossible to read for 
users with low vision, colour blindness, or in bright light 
conditions.

**Impact:** Users with visual impairments cannot reliably read 
affected content.

**Recommendation:** Use a contrast checker tool to verify all 
text/background combinations meet WCAG AA minimums. Adjust 
colour values accordingly.

---

### 3. Links without discernible text
**Severity:** Serious  
**WCAG criterion:** 2.4.4 Link Purpose (Level A)  
**Detected by:** Lighthouse + Axe  
**Axe instances found:** 6 elements

Six links on the page have no readable text — either empty anchor 
tags or links containing only images without alt text. Screen 
reader users hear these announced as "link" with no context, 
making navigation impossible.

**Impact:** Screen reader users cannot determine where these 
links lead or whether to follow them.

**Recommendation:** Ensure every link contains descriptive text, 
or use `aria-label` to provide a text equivalent for icon-only 
or image links.

---

### 4. ARIA hidden elements containing focusable content
**Severity:** Serious  
**WCAG criterion:** 4.1.2 Name, Role, Value (Level A)  
**Detected by:** Lighthouse + Axe  
**Axe instances found:** 5 elements

Elements marked `aria-hidden="true"` are intended to be invisible 
to assistive technology. However, these elements contain 
interactive children (links, buttons) that are still reachable 
via keyboard. This creates a confusing experience where a keyboard 
user can focus on elements that a screen reader cannot announce.

**Impact:** Keyboard and screen reader users encounter phantom 
interactive elements that are announced incorrectly or not at all.

**Recommendation:** Either remove `aria-hidden` from these 
containers, or ensure all focusable children are also removed 
from the tab order using `tabindex="-1"`.

---

### 5. Missing main landmark
**Severity:** Moderate  
**WCAG criterion:** 1.3.6 Identify Purpose (Level AAA) /  
Best Practice  
**Detected by:** Lighthouse

The page does not contain a `<main>` landmark element. Landmarks 
allow screen reader users to jump directly to key page regions 
without navigating through every element.

**Impact:** Screen reader users must tab through all navigation 
and header content to reach the main page content on every visit.

**Recommendation:** Wrap the primary page content in a `<main>` 
element. Ensure all page regions use appropriate landmark elements 
(`<nav>`, `<header>`, `<footer>`, `<aside>`).

---

### 6. Heading hierarchy out of order
**Severity:** Moderate  
**WCAG criterion:** 1.3.1 Info and Relationships (Level A)  
**Detected by:** Lighthouse

Heading levels skip or repeat without following a logical 
descending order (H1 → H2 → H3). Screen readers use heading 
structure to build a mental map of the page. Skipped heading 
levels break this map.

**Impact:** Screen reader users relying on heading navigation 
cannot accurately understand the page structure.

**Recommendation:** Audit all heading elements and ensure they 
follow a sequential descending hierarchy. Do not use heading 
levels for visual styling — use CSS instead.

---

### 7. Identical links with different destinations
**Severity:** Moderate  
**WCAG criterion:** 2.4.9 Link Purpose — Link Only (Level AAA)  
**Detected by:** Lighthouse

Multiple links share the same visible text but point to different 
URLs. For example, several "Read more" or "Learn more" links with 
no additional context. Screen reader users navigating by links 
hear identical text repeated and cannot distinguish between them.

**Impact:** Users navigating by links cannot determine the purpose 
or destination of identically-named links.

**Recommendation:** Make link text descriptive and unique, or 
supplement with `aria-label` that provides the full context 
(e.g., `aria-label="Read more about earthquake preparedness"`).

---

### 8. Touch targets too small
**Severity:** Minor  
**WCAG criterion:** 2.5.5 Target Size (Level AAA)  
**Detected by:** Lighthouse

Some interactive elements are smaller than the recommended 
minimum touch target size of 44×44 CSS pixels. This affects 
users with motor impairments and mobile users with larger fingers.

**Impact:** Users with limited dexterity or motor disabilities 
may struggle to accurately activate small controls.

**Recommendation:** Ensure all interactive elements meet the 
44×44px minimum. Use padding rather than changing visual size 
where design constraints exist.

---

## Best Practices Violations

### 9. Missing security headers — 4 high-severity gaps
**Detected by:** Lighthouse  
**Severity:** High (all four)

The site is missing four critical HTTP security headers:

| Header | Risk | Severity |
|---|---|---|
| Content-Security-Policy | Cross-site scripting (XSS) attacks | High |
| HSTS | HTTP downgrade and eavesdropping attacks | High |
| Cross-Origin-Opener-Policy | Cross-origin window isolation | High |
| X-Frame-Options | Clickjacking attacks | High |

For a government website handling citizen data and service 
transactions, the absence of these headers represents a 
significant security posture gap. Any of these could be exploited 
to intercept or manipulate user sessions.

**Recommendation:** Implement all four headers at the server 
level. Start with HSTS (with a low max-age for rollout), then 
CSP in report-only mode before enforcing.

---

### 10. Aggressive third-party ad tracking
**Detected by:** Lighthouse  
**Severity:** High (privacy concern)

The homepage loads 13 third-party tracking cookies from 
advertising networks including:

- Facebook (Meta Pixel)
- Google Ads / DoubleClick
- The Trade Desk
- Index Exchange
- Pubmatic
- Bidswitch

This level of advertising tracking is unexpected and 
inappropriate for a public government service website. Citizens 
visiting ccc.govt.nz to access council services should not have 
their browsing behaviour tracked by multiple advertising networks.

**Recommendation:** Conduct a data privacy review of all 
third-party scripts. Advertising network trackers should be 
removed or gated behind explicit user consent in line with 
New Zealand's Privacy Act 2020.

---

### 11. Logo displayed at incorrect aspect ratio
**Detected by:** Lighthouse

The CCC logo is displayed at 200×133px but its natural dimensions 
are 505×133px — a 3.8:1 ratio being displayed at 1.5:1. This 
distorts the logo and suggests either a missing responsive image 
implementation or a CSS sizing error.

**Recommendation:** Serve the logo at its correct aspect ratio 
using `width: auto` or `height: auto` in CSS, or provide a 
correctly proportioned image file.

---

## Summary of Findings

| # | Issue | Severity | WCAG | Tools |
|---|---|---|---|---|
| 1 | Missing image alt text | Critical | 1.1.1 A | Both |
| 2 | Insufficient colour contrast | Serious | 1.4.3 AA | Both |
| 3 | Links without discernible text | Serious | 2.4.4 A | Both |
| 4 | ARIA hidden with focusable children | Serious | 4.1.2 A | Both |
| 5 | Missing main landmark | Moderate | Best practice | Lighthouse |
| 6 | Heading hierarchy broken | Moderate | 1.3.1 A | Lighthouse |
| 7 | Identical links, different destinations | Moderate | 2.4.9 AAA | Lighthouse |
| 8 | Touch targets too small | Minor | 2.5.5 AAA | Lighthouse |
| 9 | 4 missing security headers | High | — | Lighthouse |
| 10 | 13 ad tracking cookies | High | — | Lighthouse |
| 11 | Logo aspect ratio incorrect | Low | — | Lighthouse |

---

## Recommended Priority Order

**Fix immediately:**
- Missing alt text (blocks screen reader users entirely)
- Links without discernible text (6 broken navigation points)
- Security headers (4 high-severity gaps)
- Ad tracking review (Privacy Act compliance risk)

**Fix next sprint:**
- Colour contrast
- ARIA hidden / focusable children
- Main landmark

**Fix when capacity allows:**
- Heading hierarchy
- Identical links
- Touch targets
- Logo aspect ratio

---

## Tools Used

| Tool | Version | Purpose |
|---|---|---|
| Google Lighthouse | 13.0.2 | Automated scoring and broad scanning |
| Axe DevTools | Latest | Deep WCAG violation mapping |
| Chrome DevTools | 146.0.0.0 | Audit environment |

---

## About This Audit

This audit was conducted as part of a professional QA portfolio 
by Samuel Dobrančin, Quality Engineer.

This report is based on automated tooling only. A full 
professional accessibility audit would additionally include 
manual screen reader testing (NVDA, VoiceOver), keyboard-only 
navigation testing, and cognitive accessibility review.

**Contact:** s.dobrancin@live.com  
**GitHub:** github.com/samuel-dobrancin-qa  
**LinkedIn:** linkedin.com/in/samuel-dobrancin-8a203a273
