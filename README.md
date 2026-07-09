# 🎀 Akhanya's Birthday Party Invitation Website

A fully customizable, mobile-friendly birthday party RSVP website with form submission tracking, email notifications, and SMS/WhatsApp alerts.

---

## 📋 Table of Contents

1. [Quick Start](#quick-start)
2. [File Structure](#file-structure)
3. [Customizing Images](#customizing-images)
4. [Local Testing](#local-testing)
5. [Deploying to Netlify](#deploying-to-netlify)
6. [Setting Up Email Notifications](#setting-up-email-notifications)
7. [Setting Up WhatsApp/SMS Alerts](#setting-up-whatsappsms-alerts)
8. [Testing Before Launch](#testing-before-launch)
9. [Sharing the Link](#sharing-the-link)
10. [Troubleshooting](#troubleshooting)

---

## 🚀 Quick Start

### What You Need
- 3 image files (birthday illustration, logo, background pattern)
- The `index.html` file (renamed from `birthday-invite-editable.html`)
- A Netlify account (free at netlify.com)
- A Gmail address to receive RSVPs
- (Optional) Zapier account for SMS/WhatsApp alerts

### What Your Guests Can Do
- ✅ RSVP Yes or No
- 🍷 Choose drinks (Wine, Sparkling Water, Juice)
- 🍽️ Pick dinner (Sushi or Pizza with toppings)
- 🎨 Suggest painting ideas for the Sip & Paint activity
- 🎬 Vote on movie genre (Rom-Com, Rom-Action, Thriller, Sci-Fi)
- 💌 Leave a birthday message
- All responses emailed to you instantly

---

## 📁 File Structure

Your project folder should look like this:

```
akhanya-birthday-party/
│
├── index.html                              ← MAIN FILE (renamed from birthday-invite-editable.html)
├── hello_kitty-_happy_birthday.jpg         ← Image 1 (birthday group illustration)
├── hello-kitty-s-face-on-a-purple-gradient-background.jpg  ← Image 2 (logo)
├── Invitation_background.jpg               ← Image 3 (repeating pattern)
└── README.md                               ← This file
```

**Important:** The HTML file **must be named `index.html`** for Netlify to work properly.

---

## 🖼️ Customizing Images

The HTML file has three image paths defined at the very top inside the `<script>` tag. To use your own images:

### Step 1: Open `index.html` in VS Code

Look for this section (lines 17-21):

```javascript
<script>
  const IMG_BIRTHDAY   = 'hello_kitty-_happy_birthday.jpg';
  const IMG_LOGO       = 'hello-kitty-s-face-on-a-purple-gradient-background.jpg';
  const IMG_BACKGROUND = 'Invitation_background.jpg';
</script>
```

### Step 2: Replace Image Filenames

Change the filenames to match **your** image files:

```javascript
const IMG_BIRTHDAY   = 'your-birthday-image.jpg';
const IMG_LOGO       = 'your-logo-image.jpg';
const IMG_BACKGROUND = 'your-background-image.jpg';
```

### Step 3: Save and Place Images in Folder

1. Save the HTML file
2. Place your three image files in the **same folder** as `index.html`
3. Filenames must match exactly (capitalization matters!)

### Image Specifications

- **Image 1 (Birthday illustration)** — The hero pop-up image guests see when they click
  - Recommended: 400–600px wide, square or landscape
  - Formats: JPG, PNG
  
- **Image 2 (Logo)** — The small icon that bounces at the top
  - Recommended: 150–200px square
  - Works best with transparent background (PNG recommended)
  
- **Image 3 (Background)** — The repeating tiled pattern behind everything
  - Recommended: 300–400px square
  - Will tile across the entire page

---

## 💻 Local Testing

Before deploying, test the site locally on your computer using **Live Server** (no internet required).

### Step 1: Install Live Server Extension

1. Open **VS Code**
2. Click the **Extensions** icon (left sidebar)
3. Search for **"Live Server"** by Ritwick Dey
4. Click **Install**

### Step 2: Start Local Server

1. Right-click your `index.html` file in VS Code
2. Select **"Open with Live Server"**
3. A browser window opens automatically with a link like `http://127.0.0.1:5500`
4. The site is now live **only on your computer** — guests can't see it yet

### Step 3: Test All Features

- ✅ Click images to zoom
- ✅ Fill out every form field
- ✅ Click "Yes" and "No" buttons
- ✅ Check that choices display correctly on thank you page
- ✅ Make sure fonts, colors, and spacing look good on phone (hold F12, click phone icon)

### Step 4: Stop Local Server

- Click the **"Go Live"** button in the bottom bar to toggle off
- Or close the browser tab

---

## 🌐 Deploying to Netlify

This makes your site **live on the internet** so you can share it on social media, email, WhatsApp, etc.

### Step 1: Prepare Your Folder

1. Make sure your folder contains:
   - `index.html` (exactly that name)
   - 3 image files
2. Right-click the **folder** → **Compress** / **Create ZIP** (Windows: right-click → "Send to" → "Compressed folder")
3. A `.zip` file is created in the same location

### Step 2: Sign Up for Netlify

1. Go to **app.netlify.com**
2. Click **"Sign up"** → choose **"Email"**
3. Enter your email, create a password, confirm
4. Check your email and verify the link Netlify sends

### Step 3: Deploy Your Site

1. Log into **app.netlify.com**
2. On the main dashboard, drag your **`.zip` file** onto the area that says *"drag and drop your site folder here"*
3. Wait 10–20 seconds while Netlify processes
4. You see a message like: *"Site is live at `https://fuzzy-xyz.netlify.app`"*
5. Click that link to see your live site! 🎉

### Step 4: Rename Your Link (Optional but Recommended)

The default link (`fuzzy-xyz.netlify.app`) is random. To make it prettier:

1. In Netlify dashboard, click your site
2. Click **"Site configuration"** → **"Site details"**
3. Click **"Change site name"**
4. Type something like: `akhanya-birthday-party`
5. Click **"Save"**
6. Your new link is now: `https://akhanya-birthday-party.netlify.app`

---

## 📧 Setting Up Email Notifications

Every time a guest submits their RSVP, you get an email with all their choices. Here's how to set it up.

### Step 1: Verify Your Netlify Form

Netlify automatically detects the hidden form in your HTML, but you need to verify it's working:

1. In your **Netlify dashboard**, click your site name
2. On the left menu, click **"Forms"**
3. You should see **"rsvp"** listed
4. If it says "0 submissions" that's normal — no one has submitted yet

> If the form doesn't appear, go back and re-deploy. Netlify only scans for forms during the deployment build.

### Step 2: Add Your Email Address

1. In your site's **Forms** section, click **"Form notifications"**
2. Click **"Add notification"** → **"Email notification"**
3. In the field labeled **"Email to notify"** enter:
   ```
   akanyakenene494@gmail.com
   ```
   (Or replace with your own Gmail)
4. Click **"Save"**

### Step 3: Test It

1. Go to your live website (the Netlify link)
2. Fill in a test RSVP:
   - Name: "Test Guest"
   - Dinner: Sushi
   - Movie: Any option
   - Any other fields
3. Click **"Send my RSVP!"**
4. Check your Gmail inbox within 1 minute — you should receive an email from Netlify Forms with all the submission details

### Email Format

You'll receive emails that look like this:

```
Subject: New submission from rsvp

guestName: Test Guest
guestEmail: test@gmail.com
guestCount: 1
drinks: Wine, Sparkling Water
meal: Sushi
dietary: None
paintNote: Love florals
movie: Rom-Com 💕
message: "Sounds amazing!"
```

---

## 📱 Setting Up WhatsApp/SMS Alerts

Get an instant WhatsApp or text message **every time** someone RSVPs (not just email).

### Prerequisites

- Zapier account (free at zapier.com)
- Your WhatsApp Business account **OR** a Twilio account for SMS

---

### Option A: WhatsApp Messages (Recommended)

WhatsApp is more reliable in South Africa and completely free.

#### Step 1: Set Up WhatsApp Business

1. Go to **business.whatsapp.com**
2. Click **"Start Now"** → sign up with your phone number
3. Verify your number via text message
4. Complete setup (name, address, category)
5. Go to **"Settings"** → **"API"** and note your:
   - **Phone Number ID**
   - **Access Token**

#### Step 2: Create a Zapier Automation

1. Go to **zapier.com** → log in/sign up
2. Click **"Create Zap"**
3. Name it: `Akhanya Birthday RSVP → WhatsApp`

#### Step 3: Set Up the Trigger (when form is submitted)

1. Search for and select **"Netlify"** as the trigger app
2. Choose event: **"New Form Submission"**
3. Click **"Sign in to Netlify"** → authorize Zapier
4. Select your site: `akhanya-birthday-party`
5. Select form: `rsvp`
6. Click **"Test trigger"** to confirm it works

#### Step 4: Set Up the Action (send WhatsApp)

1. Click the **"+"** button to add an action
2. Search for **"WhatsApp Business"**
3. Choose: **"Send Message"**
4. Authorize your WhatsApp Business account
5. Fill in:
   - **To Number**: Your phone number with country code (e.g., `+27123456789`)
   - **Message Body**: Build your alert text using fields from the form
   
   Example message:
   ```
   🎀 New RSVP for Akhanya's Party!
   
   👤 From: [guestName]
   🎈 Guests: [guestCount]
   🍽️ Dinner: [meal]
   🎬 Movie vote: [movie]
   ```

6. Click **"Test action"** — you should get a WhatsApp message immediately
7. Click **"Publish Zap"** to turn it on

From now on, every RSVP submission sends you an instant WhatsApp ping plus an email.

---

### Option B: SMS Text Messages (Via Twilio)

If you prefer regular text messages:

1. Sign up at **twilio.com** (free trial gives ~$15 credit)
2. Get a Twilio phone number
3. In Zapier, instead of WhatsApp, choose **"Twilio"** → **"Send SMS"**
4. Authorize Twilio
5. Set destination: your cell number
6. Publish the Zap

Cost: ~$0.01–0.02 per text after free trial.

---

## ✅ Testing Before Launch

Before sending the link to guests, do a complete end-to-end test:

### Checklist

- [ ] Visit your live Netlify link
- [ ] Test "No" button → page shows sad face
- [ ] Test "Yes" button → form loads
- [ ] Fill in Name
- [ ] Fill in Email
- [ ] Select Drinks
- [ ] Select Dinner (Sushi)
- [ ] Select Dinner (Pizza) → topping options appear
- [ ] Fill in Paint ideas
- [ ] Select Movie genre
- [ ] Add a birthday message
- [ ] Click "Send my RSVP!"
- [ ] Thank you page appears
- [ ] Check your email within 1 minute — RSVP email arrives
- [ ] Check WhatsApp (if set up) — message appears
- [ ] Go back to Netlify dashboard → Forms → see "1 submission"

If any step fails, see **Troubleshooting** below.

---

## 🔗 Sharing the Link

Once you've tested everything, share your invitation link wherever you'd like!

### Copy the Link

Your Netlify link looks like:
```
https://akhanya-birthday-party.netlify.app
```

### Share On Social Media

**WhatsApp:**
```
🎀 You're invited! 🎀

Help me plan the perfect party! RSVP here:
https://akhanya-birthday-party.netlify.app

(Click the link → fill in your choices → we'll confirm!)
```

**Instagram Caption:**
```
🎀 You're invited to Akhanya's birthday! 🎉

Sip 🍷 • Paint 🎨 • Dine 🍽️ • Movie Night 🎬

RSVP link in bio! ✨
```

**Email:**
```
Subject: You're Invited to Akhanya's Birthday! 🎀

Dear Friend,

We'd love to have you join us for a magical evening!

Click here to RSVP and tell us your food & movie preferences:
https://akhanya-birthday-party.netlify.app

Hope to see you there!
```

### Link Durability

Your Netlify link is **permanent** — the site stays live as long as your Netlify account is active (free accounts never expire). If you ever want to take it down, just delete the site from your Netlify dashboard.

---

## 🔧 Troubleshooting

### "The site shows but no images appear"

**Cause:** Image filenames don't match the HTML.

**Fix:**
1. Check the image filenames in your folder (must match exactly what's at the top of `index.html`)
2. Make sure all 3 images are in the **same folder** as `index.html`
3. Re-zip and re-deploy

### "Form notifications aren't working"

**Cause:** Netlify didn't detect the form.

**Fix:**
1. Make sure the hidden form is in your HTML (right after `<body>` tag)
2. Make sure it has the attribute `netlify` — not `netlify="true"` or anything else
3. Delete the Netlify site and re-deploy (forces Netlify to re-scan)

### "Emails aren't arriving"

**Cause:** Email was filtered as spam or the address is wrong.

**Fix:**
1. Check your **Spam/Promotions** folder in Gmail
2. Verify the email address in Netlify notification settings is correct
3. Add `noreply@netlify.app` to your Gmail contacts
4. Test with a new form submission

### "WhatsApp messages aren't coming through"

**Cause:** Zapier Zap is paused or WhatsApp account isn't connected.

**Fix:**
1. Log into Zapier → go to your Zap
2. Make sure it says **"Published"** (not "Draft" or "Paused")
3. Click into the Zap → check that WhatsApp is still authorized
4. Test the trigger again (Zapier has a test button)

### "I want to change something after deployment"

**Super easy:**
1. Edit your `index.html` file in VS Code (change text, colors, party details, whatever)
2. **Re-zip** and re-deploy to Netlify (drag and drop again)
3. Netlify updates the site within seconds
4. No need to change the link — guests just refresh their browser

---

## 📝 Customizing Party Details

Want to change the party date, time, or location? Edit these lines in your HTML:

Search for:
```html
<div class="detail-row">
  <span class="detail-icon">📅</span>
  <div><span class="lbl">Date &amp; Time</span>Saturday, July 12 · 6:00 PM – Late</div>
</div>
```

Change to your actual party details, then re-deploy.

---

## 🎓 Learning Resources

- **Netlify Documentation:** https://docs.netlify.com
- **Zapier Documentation:** https://zapier.com/help
- **HTML/CSS Basics:** https://developer.mozilla.org/en-US/docs/Web/HTML

---

## 🆘 Support

If something doesn't work:

1. Check the **Troubleshooting** section above
2. Clear your browser cache (Ctrl+Shift+Delete or Cmd+Shift+Delete)
3. Try in an **incognito/private** browser window
4. Check Netlify's dashboard → **Deploys** → look for any error messages in red
5. Try re-deploying from scratch

---

## ✨ Next Steps

**After the party:**
- Download your RSVP submissions from Netlify dashboard
- Export as CSV for records/thank-you notes
- You can delete the site from Netlify if you no longer need it

**For future projects:**
- Reuse this same template for weddings, corporate events, product launches
- Just swap the images and change the form fields
- Netlify free tier allows **500 sites** — you've got plenty to work with!

---

## 🎀 Credits

Built with:
- **HTML/CSS/JavaScript** — responsive, mobile-first design
- **Netlify Forms** — serverless form handling
- **Zapier** — automation & SMS/WhatsApp integration
- **Customizable images** — use any images you want

---

**Happy party planning! 🎉**

Questions? Issues? Suggestions? Feel free to reach out.

---

*Last updated: July 2026*
