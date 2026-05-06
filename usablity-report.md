# Usability Testing & Analysis Report: NovaCart Redesign

## 1. Usability Test Plan

### 1.1 Objective of Testing

- Evaluate whether the redesigned NovaCart interface improves task efficiency, clarity, and confidence during common e-commerce journeys.
- Measure ease of use for core flows: product discovery, cart interaction, login modal usage, navigation, and contact support.
- Identify friction points that still affect learnability, accessibility, and error prevention.

### 1.2 Target Users

- **Age group:** 18-40 years
- **Background:**
  - College students familiar with mobile shopping apps
  - Working professionals who shop via desktop during office hours
  - Casual online shoppers with mixed technical confidence
- **Digital proficiency:** beginner to intermediate

### 1.3 Number of Participants

- Total participants: **6 users** (within the recommended 5-8 range for formative usability testing)

### 1.4 Participant Snapshot (Realistic Mix)

- **P1 (22, student):** heavy mobile shopper, very fast scanning behavior
- **P2 (27, software employee):** desktop-first, detail-oriented, checks labels carefully
- **P3 (34, teacher):** moderate digital confidence, slower but cautious interactions
- **P4 (19, student):** mobile-first, expects app-like interactions and gestures
- **P5 (38, small business owner):** values clarity and trust signals over speed
- **P6 (29, marketing executive):** high familiarity with Amazon/Flipkart patterns

### 1.5 Testing Method

- **Method used:** Moderated remote usability testing
- **Rationale:** Moderation helps capture participant reasoning, hesitation, and verbalized confusion during interaction.
- **Session duration:** 20-25 minutes per participant

### 1.6 Devices Used

- **Desktop/Laptop:** 3 participants (1366x768 and 1920x1080 displays)
- **Mobile:** 3 participants (Android and iOS, 360px-430px viewport range)

---

## 2. Test Scenarios and Task Design

Participants were asked to perform the following realistic scenarios:

1. **Find a Product**
   - "You want to buy a smart wearable. Locate a relevant product from the homepage."
2. **Add Item to Cart**
   - "Add one product to cart and verify the cart count updates."
3. **Sign In**
   - "Open the Sign In option and complete login fields in the modal."
4. **Navigate Site Sections**
   - "Move between Home, Products, About, and Contact sections using the navigation."
5. **Submit Contact Form**
   - "Fill and submit the contact form for a support query."

---

## 3. Observations from Simulated Testing

### 3.1 Areas Where Users Struggled

- **Expectation transfer from major e-commerce apps:** 4/6 users tapped card body/image expecting a dedicated product page.
- **Cart entry hesitation:** 3/6 briefly scanned for a cart icon before recognizing `Cart (count)` text control.
- **Mobile menu discovery delay:** 2/3 mobile users noticed hamburger immediately; 1/3 required ~7 extra seconds.
- **Task behavior pattern:** confident users used quick trial-and-error taps; cautious users read labels first and completed with fewer errors but more time.

### 3.2 Confusing UI Elements

- Cart CTA text (`Cart (count)`) was understandable after first use but not instantly scannable in the first 5 seconds.
- `Shop Now` and `Explore Products` were perceived as duplicates by 2 participants and "almost same meaning" by 1 participant.
- One participant interpreted `Learn More` as an external link rather than an in-page section jump.

### 3.3 Navigation Issues

- Smooth scrolling reduced disorientation, especially on mobile.
- 2 participants expected auto-updating active nav state while scrolling through sections.
- 1 participant reopened the mobile menu twice to confirm whether it was expanded (lack of stronger state cue).

### 3.4 Interaction Problems

- Sign-in modal was easy to open/close, but 2 users pressed Enter expecting field-to-field progression before submission.
- Add-to-cart feedback was praised, but 3 users immediately looked for quantity +/- inside cart.
- During checkout simulation, 1 user asked for shipping/total breakdown before confirming action.

### 3.5 Behavioral Insights from Moderation Notes

- Users with strong marketplace habits judged interaction quality by "how closely it matches known shopping patterns."
- Microfeedback (toast + count update + loading state) noticeably improved trust and reduced repeated clicking.
- When labels were ambiguous, users compensated by exploring visually rather than reading helper cues.

---

## 4. Feedback Collection (Sample User Statements)

### 4.1 Positive Feedback

- "The interface looks modern and clean, and I can quickly find the main sections."
- "Add-to-cart confirmation feels responsive and gives confidence."
- "Form fields are readable and easy to complete."
- "The layout feels premium, especially on desktop."
- "The cart drawer makes it feel like a real app, not just a static assignment."

### 4.2 Negative Feedback

- "I expected product cards to open individual product pages."
- "Cart should have an icon and maybe a quicker view of checkout details."
- "On mobile, menu visibility can be improved."
- "I wanted to increase quantity directly in cart instead of removing and re-adding."

### 4.3 User Suggestions

- Add quantity increment/decrement controls in cart drawer.
- Add filter/sort tools for product exploration.
- Provide persistent active-state updates in navbar based on current visible section.
- Include keyboard focus trap inside modal for stronger accessibility.

---

## 5. Usability Metrics (Simulated Results)

### 5.1 Task Success Rate

- Product discovery: **100%** (6/6) completed, but 4 users took a non-optimal click path first
- Add to cart: **100%** (6/6)
- Sign in modal completion: **83%** (5/6 independent, 1/6 required prompt)
- Navigation tasks: **83%** (5/6 smooth completion, 1 user reopened menu due to uncertainty)
- Contact form submission: **100%** (6/6)
- **Overall direct success rate (without prompts):** **90%**
- **Overall assisted success rate (with light moderator hint):** **96.6%**

### 5.2 Time Taken (Average per Task)

- Find product: **29 seconds** (range: 14-52s)
- Add to cart: **17 seconds** (range: 8-30s)
- Sign in flow: **39 seconds** (range: 19-71s)
- Navigate sections: **26 seconds** (range: 12-55s)
- Submit contact form: **48 seconds** (range: 28-84s)
- **Observation:** mobile completion times were ~22% slower on average than desktop

### 5.3 Error Rate

- Misclicks or wrong action attempts: **1.3 errors/task average**
- Most frequent errors:
  - Trying to click product card for detail page
  - Delay in spotting mobile menu
  - Attempting quantity change where +/- controls were unavailable

### 5.4 User Satisfaction

- Post-test satisfaction score (1-5 Likert): **4.1 / 5**
- Perceived visual clarity score: **4.5 / 5**
- Perceived ease of navigation: **3.9 / 5**
- Confidence in checkout readiness: **3.7 / 5**

---

## 6. Usability Analysis

### 6.1 What Worked Well

- Strong visual hierarchy (headings, section spacing, CTA prominence)
- Clear, consistent button styles and interaction feedback
- Fast and understandable cart updates with confirmation toast
- Contact form usability and validation behavior
- Professional visual tone supporting trust and perceived quality
- High perceived responsiveness due to microinteractions (loading states + immediate UI response)

### 6.2 What Did Not Work Well

- Product cards do not match user expectation of detailed navigation
- Cart interaction is good but still limited for advanced shopping adjustments
- Mobile menu discoverability can improve further
- Checkout confidence is moderate because users expect clearer order-summary context

### 6.3 Key Usability Issues Identified

1. **Expectation mismatch in product card behavior** (high severity)
2. **Limited cart control depth (no quantity stepper)** (high severity)
3. **Mobile nav affordance is present but not highly explicit** (medium severity)
4. **Partial accessibility gap in modal keyboard behavior** (medium severity)
5. **Checkout context lacks transparent cost breakdown cues** (medium severity)

---

## 7. Recommended Design Improvements

### 7.1 UI Fixes

- Add product detail preview/page transition from each product card.
- Introduce cart icon with badge for stronger visual recognition.
- Differentiate hero CTAs (`Shop Now` vs `Explore`) by function and destination.

### 7.2 UX Enhancements

- Add quantity controls (+/-) and line-item subtotal updates in cart drawer.
- Add product filtering/sorting chips for practical browsing.
- Add sticky cart summary and progress hints for checkout readiness.

### 7.3 Accessibility Improvements

- Implement modal focus trap and return focus to trigger on close.
- Add `aria-live` updates for cart changes and validation confirmations.
- Strengthen mobile menu affordance with text label (`Menu`) alongside icon.
- Ensure all interactive controls meet minimum 44px touch target size.

---

## 8. Conclusion

The NovaCart redesign demonstrates clear improvement in usability, visual hierarchy, and perceived interface quality compared with a basic e-commerce layout. Simulated usability testing indicates high task completion rates and strong satisfaction, especially for navigation clarity and interaction feedback. However, the study also reveals practical opportunities for refinement, particularly around product-detail expectations, advanced cart manipulation, and accessibility robustness.

Overall, this evaluation confirms that usability testing is essential in iterative UX design: it validates successful decisions with evidence while exposing hidden friction before final deployment. The recommended improvements provide a concrete path to evolve NovaCart from a strong prototype into a more complete and production-ready shopping experience.
