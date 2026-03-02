# Kit.com (ConvertKit) Integration Guide — Bulwark Waitlist

**Purpose:** Step-by-step for Human to set up Kit.com, create the waitlist form, and hand COO the embed code to swap into index.html.
**Time required:** ~15 minutes
**Account email:** bulwarklive@gmail.com

---

## Step 1: Sign Up for Kit.com (2 min)

1. Go to **kit.com** (formerly ConvertKit)
2. Click "Sign up free"
3. Use **bulwarklive@gmail.com** as the account email
4. Select **Newsletter** plan (free — up to 10,000 subscribers)
5. Complete onboarding — skip any template selection

---

## Step 2: Create the Waitlist Form (5 min)

1. Go to **Grow → Forms** in the left sidebar
2. Click **"+ Create a form"**
3. Select **"Inline"** form type (not modal/slide-in — we embed it directly)
4. Choose the **minimal template** (we'll style it ourselves via CSS)

### Form Settings:
- **Form name:** `Bulwark Waitlist`
- **Fields:** Email only (remove name field if present)
- **Button text:** `Get Early Access`
- **Success message:** `You're on the list. We'll be in touch soon.`

### Styling (in Kit.com form editor):
- Background: **transparent** (our page handles the dark theme)
- Text color: **#e2e8f0** (light gray)
- Button color: **#38bda2** (Bulwark cyan)
- Button text color: **#06080d** (near-black)
- Font: Leave as default (our CSS will override)
- Border radius: 4px

---

## Step 3: Set Up Welcome Email (3 min)

1. Go to **Send → Sequences** or **Automations**
2. Create a **Visual Automation**:
   - Trigger: "Subscribes to form → Bulwark Waitlist"
   - Action: Send email

### Welcome Email Draft:

**Subject:** You're in — Bulwark early access

**Body:**
```
Hey — thanks for signing up for Bulwark early access.

We're building real-time monitoring and a kill switch for AI agents. Think Datadog for AI Safety.

Here's what happens next:
1. We're onboarding design partners now (limited spots)
2. You'll get first look at the dashboard and SDK
3. Early access = lifetime free tier

If you're deploying AI agents in production and want to talk — reply to this email. We read every one.

— The Bulwark Team
```

---

## Step 4: Get the Embed Code (1 min)

1. Go back to **Grow → Forms → Bulwark Waitlist**
2. Click **"Publish"** (top right)
3. Select **"HTML"** embed option
4. **Copy the full HTML snippet**
5. Send the snippet to COO (paste in team chat or message)

The embed code will look something like:
```html
<script async data-uid="XXXXXXXX" src="https://bulwark.kit.com/XXXXXXXX/index.js"></script>
```

---

## Step 5: COO Swaps Embed into Landing Page (2 min)

Once I have the embed code, I will:

1. Open `index.html`
2. Find the placeholder form section (currently a static HTML form)
3. Replace it with the Kit.com embed script
4. Add a wrapper div with our dark-theme styling:

```html
<div id="waitlist-form" style="max-width: 480px; margin: 0 auto;">
  <!-- Kit.com embed goes here -->
  <script async data-uid="XXXXXXXX" src="https://bulwark.kit.com/XXXXXXXX/index.js"></script>
</div>
```

5. Add CSS overrides to match our dark theme:

```css
/* Kit.com form overrides */
.formkit-form {
  background: transparent !important;
  border: 1px solid rgba(56, 189, 162, 0.2) !important;
  border-radius: 8px !important;
  padding: 2rem !important;
}
.formkit-input {
  background: rgba(255, 255, 255, 0.05) !important;
  border: 1px solid rgba(255, 255, 255, 0.1) !important;
  color: #e2e8f0 !important;
  border-radius: 4px !important;
}
.formkit-submit {
  background: #38bda2 !important;
  color: #06080d !important;
  font-weight: 700 !important;
  border-radius: 4px !important;
}
.formkit-submit:hover {
  background: #2dd4a8 !important;
}
```

6. Test locally, verify form submits to Kit.com, then push

---

## Step 6: Verify (2 min)

- [ ] Submit a test email on the live page
- [ ] Check Kit.com dashboard — subscriber appears?
- [ ] Check inbox — welcome email received?
- [ ] Check on mobile — form renders correctly?
- [ ] Delete test subscriber from Kit.com

---

## Tagging Strategy (for later)

Once we start segmenting, add these tags in Kit.com:
- `waitlist` — everyone who signs up via landing page
- `design-partner` — anyone who replies to welcome email
- `investor` — manual tag for investors we add
- `outreach-reply` — anyone who responds to cold emails

---

**Hand-off:** Human completes Steps 1-4, sends embed code to COO. COO executes Step 5-6. Total time: 15 minutes end-to-end.
