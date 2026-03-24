# ReceiptCheck — Embeddables.co Prompts

Copy and paste these prompts into Embeddables.co to build your full site. You'll need TWO separate embeddables (or pages): one for the main report form, and one for the dispute form. If Embeddables lets you build a full multi-section page, use Prompt 1 for the whole thing. If it only does forms, use Prompts 2 and 3 separately.

---

## PROMPT 1: Full Landing Page (paste this into Embeddables.co)

```
Build me a complete landing page website called "ReceiptCheck" for anonymous scam reporting in a community. The site needs to look professional but feel personal and grassroots — not corporate. Use a warm off-white background, dark text, and red as the accent color. Here's everything I need:

SECTION 1 — NAVIGATION BAR (sticky at top)
- Brand name "ReceiptCheck" on the left in red
- Navigation links on the right: How It Works, Submit Report, The Receipts, Dispute a Report, Rules
- All links scroll to their sections

SECTION 2 — ANNOUNCEMENT BANNER
- A subtle yellow/warm banner below the nav
- Text: "New: Follow the conversation on X (Twitter) — Community thread dropping soon."
- Make the Twitter link clickable — I need to be able to edit this link and text myself later

SECTION 3 — HERO / INTRO
- Big headline: "I Got Scammed Twice This Year. Never Again." (make "Never Again." red)
- Three paragraphs in my voice (this is personal, not corporate):

Paragraph 1: "I know what it feels like. You pay someone, they block you. Or you deliver a service and the buyer hits you with a chargeback. It eats at you. This year it happened to me — twice. And I know I'm not the only one sitting on receipts, too afraid or too tired to say something."

Paragraph 2: "That's why I built ReceiptCheck. This isn't about me — it's about everybody. Submit your proof anonymously. You never have to come forward, you never get put in the middle. Just drop your receipts and let the community see the truth."

Paragraph 3: "I'll be sharing my own receipts once we get this community going. Right now, it's your turn."

- Three buttons below:
  1. "Submit a Report" (red, links to the form section)
  2. "See the Receipts" (dark blue/slate, links to the receipts wall)
  3. "Dispute a Report" (outlined red, links to dispute section)

SECTION 4 — HOW IT WORKS (3 steps in a row, stack on mobile)
- Step 1: "Submit your report" — "Tell us who scammed you, what happened, and whether you're reporting a seller or a buyer. One form covers both."
- Step 2: "Attach your proof" — "Upload screenshots, payment receipts, or conversation logs. No proof, no report — every submission requires receipts."
- Step 3: "Community sees it" — "Your anonymous report goes live. The named person can dispute it with their own proof. The community decides."
- Below the steps, add a green badge/pill that says: "Your identity is NEVER collected or revealed" with a lock icon

SECTION 5 — SUBMIT A REPORT FORM (this is the main form)
- Heading: "Submit a Report"
- Intro text: "Are you a buyer who got scammed by a seller? Or a seller who got scammed by a buyer? Either way, you're in the right place. Pick your situation in the form below, fill in the details, and attach your proof. Your identity stays 100% anonymous."

The form needs these fields:

1. "I am reporting a..." (REQUIRED, dropdown):
   - "Seller (I paid them and got scammed)"
   - "Buyer (They bought from me and scammed me)"
   This is the FIRST field. It clarifies who the person filling out the form is.

2. "Their username or display name" (REQUIRED, text field)
   - Placeholder: "The name they go by online"

3. "What platform?" (REQUIRED, dropdown):
   - Twitter/X, Instagram, Telegram, Discord, Facebook, TikTok, Reddit, Other

4. "Their @ handle or profile link" (optional, text field)
   - Placeholder: "@handle or paste their profile URL"

5. IF reporting a SELLER: "What were you buying?" (REQUIRED, text)
   - Placeholder: "Service, product, content, etc."
   IF reporting a BUYER: "What did you sell them?" (REQUIRED, text)
   - Placeholder: "Service, product, content, etc."
   (If conditional fields aren't possible, include both and label them clearly)

6. "How much money was involved?" (REQUIRED, text)
   - Placeholder: "$0.00"

7. "Payment method" (REQUIRED, dropdown):
   - Cash App, Zelle, Venmo, PayPal, Crypto, Apple Pay, Wire Transfer, Other

8. IF reporting a BUYER, additional field — "Type of scam" (REQUIRED, dropdown):
   - Chargeback, False "item not received" claim, Refund scam, Refused to pay, Other
   (If conditional fields aren't possible, make this optional for seller reports)

9. "When did this happen?" (REQUIRED, date picker)

10. "What happened?" (REQUIRED, long text / textarea)
    - Placeholder: "Describe what happened. Be specific — dates, what was promised, what actually happened. Stick to facts."
    - Minimum 50 characters

11. "Upload your proof" (REQUIRED, file upload)
    - Accept images (JPG, PNG, WEBP) and PDF files
    - Allow MULTIPLE file uploads (at least 5)
    - Label: "Screenshots, payment receipts, conversations, or any evidence. You MUST attach proof."

12. "Any additional links?" (optional, text)
    - Placeholder: "Links to their profile, listing, or related posts"

- Submit button text: "Submit Report Anonymously"
- After submission, show a message: "Your report has been submitted. We'll review it and post it with your receipts. Your identity is completely anonymous — we never see who you are."

SECTION 6 — THE RECEIPTS (public reports wall)
- Heading: "The Receipts"
- Intro: "Every report below is backed by proof. Browse by category or search for names. If you see your name and want to dispute it, submit your side through the dispute form."
- Category filter buttons at the top: All, Sellers, Buyers
  (I want to be able to add more categories later like: Services, Products, Crypto, etc.)
- Below the filters, show a placeholder message for now:
  "Reports are coming soon. Once we start getting submissions, approved reports with receipts will appear here. Be the first to submit a report."
- When I have real reports, I need to be able to add cards that show:
  - The reported person's username
  - A tag showing "Seller" (red) or "Buyer" (orange)
  - Platform and date
  - A short summary of what happened
  - Thumbnail images of the proof/receipts
- I need to be able to add and edit these report cards myself without coding

SECTION 7 — DISPUTE A REPORT (separate form for the accused)
- Heading: "Your Name Got Called Out?"
- Intro: "If you've been named in a report and you have your side of the story — this is where you tell it. Submit your own proof, your own receipts, your own screenshots. We'll review it and post your response alongside the original report. Fair is fair."
- Second paragraph: "This doesn't automatically remove the report. It adds your side so the community can see both perspectives. If your proof shows the report was false, we'll take it down."

Dispute form fields:
1. "Your username or display name" (REQUIRED, text)
2. "Which report are you disputing?" (REQUIRED, long text)
   - Placeholder: "Describe which report you're responding to — include the username that reported you, the date, or any details that help us find it"
3. "Your side of the story" (REQUIRED, long text)
   - Placeholder: "Explain what actually happened. Include dates, details, and context."
4. "Upload your proof" (REQUIRED, file upload, multiple files)
   - Label: "Your receipts, screenshots, conversations, or evidence supporting your side"
5. "Any additional links?" (optional, text)
- Submit button: "Submit My Response"
- After submission message: "Your dispute has been submitted. We'll review your proof and add your response to the report. Fair is fair."

SECTION 8 — COMMUNITY RULES (dark background, white text)
- Heading: "Community Rules"
- Bullet points:
  - "Receipts are required. Every report must include proof — screenshots, payment records, or conversation logs. No proof, no post."
  - "It goes both ways. Buyers report sellers. Sellers report buyers. Nobody gets a free pass."
  - "You can defend yourself. If your name shows up in a report, you have the right to respond with your own receipts through the dispute form."
  - "False reports get flagged. If a dispute proves a report was false, we take it down. Abuse the system and your reports lose credibility."
  - "No doxxing, no harassment. Reports are about transactions and receipts — not personal attacks. Keep it about the money and the proof."
  - "Anonymous means anonymous. We don't collect your name, email, IP, or any identifying information. No accounts, no logins, no cookies."
- Link at the bottom: "Follow the thread on X (Twitter)" — I need to edit this link myself

SECTION 9 — FOOTER
- Left side: "© 2026 ReceiptCheck — Built by the community, for the community."
- Right side: Twitter/X link (editable by me) + "We never collect your identity. Submissions are 100% anonymous."

DESIGN REQUIREMENTS:
- Warm off-white background (#faf9f7), NOT pure white
- Dark near-black text (#1a1a1a)
- Red accent color (#c0392b) for buttons and highlights
- Dark slate (#2c3e50) for secondary elements
- Red (#e74c3c) for seller-related tags/borders
- Orange (#e67e22) for buyer-related tags/borders
- Blue (#2980b9) for dispute section accents
- Mobile responsive — everything stacks on phone screens
- Left-aligned text, NOT centered (avoid the generic AI look)
- No purple gradients, no stock photos, no generic icons
- Typography: use a serif font for headings (like DM Serif Display) and a clean sans-serif for body text (like DM Sans)
- The overall vibe should feel personal and grassroots, like a community project — NOT a corporate product

IMPORTANT — THINGS I NEED TO EDIT MYSELF (without coding):
- The Twitter/X link in the banner, rules section, and footer
- The announcement banner text
- Adding report cards to "The Receipts" wall section
- Adding new category filter buttons as the community grows
```

---

## PROMPT 2: Report Form Only (if Embeddables only does forms)

Use this if Embeddables.co only builds forms, not full pages.

```
Build a scam report form called "ReceiptCheck — Submit a Report" with the following fields. This form is for anonymous scam reporting — we never collect the submitter's identity.

Header text: "Submit a Report Anonymously"
Subtext: "Are you a buyer who got scammed by a seller? Or a seller who got scammed by a buyer? Pick your situation, fill in the details, and attach your proof."

Fields:

1. "I am reporting a..." (REQUIRED, dropdown)
   Options: "Seller (I paid them and got scammed)" / "Buyer (They bought from me and scammed me)"

2. "Their username or display name" (REQUIRED, short text)
   Placeholder: "The name they go by online"

3. "What platform?" (REQUIRED, dropdown)
   Options: Twitter/X, Instagram, Telegram, Discord, Facebook, TikTok, Reddit, Other

4. "Their @ handle or profile link" (OPTIONAL, short text)
   Placeholder: "@handle or paste their profile URL"

5. "What was the transaction about?" (REQUIRED, short text)
   Placeholder: "What were you buying/selling? Service, product, content, etc."

6. "How much money was involved?" (REQUIRED, short text)
   Placeholder: "$0.00"

7. "Payment method" (REQUIRED, dropdown)
   Options: Cash App, Zelle, Venmo, PayPal, Crypto, Apple Pay, Wire Transfer, Other

8. "Type of scam" (REQUIRED, dropdown)
   Options: Ghosted/blocked after payment, Service never delivered, Chargeback, False "not received" claim, Refund scam, Refused to pay, Product not as described, Other

9. "When did this happen?" (REQUIRED, date picker)

10. "What happened?" (REQUIRED, long text, minimum 50 characters)
    Placeholder: "Describe what happened. Be specific — dates, what was promised, what actually happened. Stick to facts."

11. "Upload your proof" (REQUIRED, file upload, allow multiple files up to 5)
    Accept: images (JPG, PNG, WEBP) and PDF
    Label: "Screenshots, payment receipts, conversations — you MUST attach proof"

12. "Any additional links?" (OPTIONAL, short text)
    Placeholder: "Links to their profile, listing, or related posts"

Submit button: "Submit Report Anonymously"

Success message: "Your report has been submitted. We'll review it and post it with your receipts. Your identity is completely anonymous."

Design: warm off-white background, red (#c0392b) submit button, clean sans-serif font, mobile friendly. Do NOT collect the submitter's name or email.
```

---

## PROMPT 3: Dispute Form Only (if Embeddables only does forms)

```
Build a dispute/response form called "ReceiptCheck — Dispute a Report" with the following fields. This is for people who have been named in a scam report and want to submit their side of the story with proof.

Header text: "Dispute a Report"
Subtext: "Been named in a report? Submit your side with your own proof. We'll post your response alongside the original report. If your proof shows the report was false, we'll take it down."

Fields:

1. "Your username or display name" (REQUIRED, short text)
   Placeholder: "The name you go by online"

2. "Which report are you disputing?" (REQUIRED, long text)
   Placeholder: "Describe which report — include the username that reported you, the approximate date, or any details that help us find it"

3. "Your side of the story" (REQUIRED, long text, minimum 50 characters)
   Placeholder: "Explain what actually happened. Include dates, details, and context."

4. "Upload your proof" (REQUIRED, file upload, allow multiple files up to 5)
   Accept: images (JPG, PNG, WEBP) and PDF
   Label: "Your receipts, screenshots, conversations, or evidence"

5. "Any additional links?" (OPTIONAL, short text)
   Placeholder: "Links to proof, conversations, or relevant posts"

Submit button: "Submit My Response"

Success message: "Your dispute has been submitted. We'll review your proof and add your response alongside the original report. Fair is fair."

Design: warm off-white background, blue (#2980b9) submit button, clean sans-serif font, mobile friendly.
```

---

## HOW TO USE THESE PROMPTS

1. Go to embeddables.co and sign up / log in
2. Start a new project
3. If Embeddables can build full websites: Paste PROMPT 1 and it should generate the entire site
4. If Embeddables only builds forms: Create TWO separate embeddables using PROMPT 2 (report form) and PROMPT 3 (dispute form)
5. After it generates, check that file uploads are enabled on both forms
6. Update the Twitter/X links to your real handle
7. Publish and share the link

## THINGS YOU CAN EDIT YOURSELF IN EMBEDDABLES (no coding needed):
- Your Twitter/X link everywhere it appears
- The announcement banner text
- Any of the paragraph text/copy
- Adding new category buttons
- The success messages after form submission
- Colors and fonts if you want to tweak them
