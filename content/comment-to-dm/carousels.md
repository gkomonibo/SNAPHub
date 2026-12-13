# Comment to DM: two carousels

Both posts run on one n8n workflow, **IG Comment to DM (Giveaways)**. Each
giveaway is a row in the **IG Giveaways** data table; set it to active when
the post goes up. Someone comments the keyword, Instagram sends them one
private DM, and the comment is logged in the **IG Comment DMs** data table.

| Post | Keyword | What the DM sends | Goal |
|---|---|---|---|
| Faceless page | PROMPTS | Link to the prompt pack (`prompt-pack.md`) on a page that collects an email | Followers and an email list |
| Agency page | RAKIM | 60-second demo video and a booking link | Discovery calls |

---

## Carousel 1: Faceless page (keyword PROMPTS)

**Format:** 7 slides, 4:5 (1080 x 1350). Dark background, large condensed type,
one idea per slide. The cover needs a stop-the-scroll image that matches the
topic (a cluttered content calendar going blank, a phone with 30 drafts), not
a random shock photo.

**Slide 1 (cover)**
> I planned 30 days of faceless content in 10 minutes.
> 7 prompts. Steal them.

**Slide 2**
> PROMPT 1: The Month Planner
> Gives you 30 post ideas sorted into 4 content pillars, with a hook for each.

**Slide 3**
> PROMPT 2: The Hook Doctor
> Rewrites any weak first line 10 ways and tells you which one stops the scroll.

**Slide 4**
> PROMPT 3: The Script Machine
> Turns one idea into a 30-second voiceover script with on-screen text, beat by beat.

**Slide 5**
> PROMPT 4: The Carousel Builder
> One topic in, a 7-slide carousel out. Cover, value slides, CTA.

**Slide 6**
> PROMPTS 5 to 7:
> Caption Writer. Comment Replier. Weekly Review.
> The last one reads your stats and tells you what to post more of.

**Slide 7 (CTA)**
> Want all 7, copy and paste ready?
> Comment PROMPTS
> and I'll DM them to you.

**Caption** (first 125 characters show before "more"):
> Comment PROMPTS and I'll send you the 7 prompts I use to plan a month of faceless content in 10 minutes. Free.
>
> Works with Claude or ChatGPT. Swap in your niche and go.
>
> Save this so you have it when you batch next.

**Hashtags (3 to 5):** pick from your niche, plus #contentcreation #facelesscontent #aitools

**DM (already in the IG Giveaways table):**
> Here's the prompt pack you asked for: [PROMPT PACK LINK]
>
> Start with prompt 1. It plans a full month of posts in about 10 minutes. Reply here and tell me what it made for you.

The reply line matters. When someone answers, the normal 24-hour messaging
window opens and you can talk to them as a real lead.

---

## Carousel 2: Agency page (keyword RAKIM)

**Format:** 8 slides, 4:5. Clean light background, one brand color, phone
mockups for the text thread slides. Audience: owners of dental offices, HVAC
and plumbing companies, med spas, chiropractors, vet clinics, property
managers and injury law firms.

**Slide 1 (cover)**
> You missed a call at 6:40 PM.
> They called the next business on Google.

**Slide 2**
> Every missed call is a customer deciding
> whether to wait for you
> or try someone else.

**Slide 3**
> Meet Rakim.
> An AI front desk that texts back every missed call in seconds.
> Day or night.

**Slide 4 (phone mockup, demo conversation)**
> Rakim: Thanks for calling Northbend Heating and Plumbing, sorry we missed you. I'm the office's automated assistant. How can I help?
>
> Customer: AC stopped blowing cold. Can someone come out this week?
>
> Rakim: Sorry to hear that. What's the service address, and which days work best?

**Slide 5 (phone mockup, continued)**
> Customer: 14 Oak St. Tuesday or Wednesday morning.
>
> Rakim: I have Tuesday 8:30 AM, Tuesday 10:00 AM or Wednesday 8:30 AM. Which works?
>
> Customer: Tuesday 10.
>
> Rakim: I've requested Tuesday at 10:00 AM for you. The office will text to confirm it.

**Slide 6**
> What Rakim handles:
> Booking requests, logged for your team
> Emergencies sent to 911 first
> Reschedules and cancellations
> STOP and opt-outs, automatically
> It never gives prices, diagnoses or legal advice.

**Slide 7**
> Built for:
> Dental. HVAC and plumbing. Med spas.
> Chiro and PT. Vet clinics.
> Property management. Injury law.

**Slide 8 (CTA)**
> Want to see it work on your business?
> Comment RAKIM
> and I'll DM you a 60-second demo.

**Caption:**
> Comment RAKIM and I'll send you a 60-second demo of an AI front desk that texts back every call you miss.
>
> It asks what they need, offers open times, logs the request for your team and sends emergencies to 911. Your staff confirms. Nothing gets booked without you.
>
> Built for dental, HVAC, med spas, chiro, vet clinics, property managers and law firms.

**DM (already in the IG Giveaways table):**
> Here's the 60-second demo of Rakim, the AI front desk that texts back every missed call: [DEMO VIDEO LINK]
>
> Want one set up for your business? Grab 15 minutes here: [BOOKING LINK]

**Demo video idea:** screen record a phone texting one of the live demo agents
(HVAC is the strongest), then cut to the request log showing the new row.
Keep it under 60 seconds.

---

## Before either post goes live

1. **Fill in the links** in the dm_text of the PROMPTS and RAKIM rows in IG Giveaways: prompt pack page, demo video, booking link. Set **active** to true on the row when its post goes up.
2. **Instagram account:** must be a Professional account (Business or Creator).
3. **Meta app:** at developers.facebook.com, create an app using Instagram API
   with Instagram Login and add your Instagram account. It needs these permissions:
   `instagram_business_basic`, `instagram_business_manage_comments`,
   `instagram_business_manage_messages`.
4. **Access token:** generate one for your account in the app dashboard. In
   n8n, open the **Instagram Token: Business** credential on the Send DM: Business
   node and paste it there (not in chat). Long-lived tokens expire after about
   60 days, so set a reminder to refresh it.
5. **Verify token:** make up a random phrase and replace
   `REPLACE_WITH_YOUR_VERIFY_TOKEN` in the "Verify Token Matches?" node with it.
6. **Activate the workflow** (needs your go-ahead), then in the Meta app's
   Webhooks settings use callback URL
   `https://coloredlad92.app.n8n.cloud/webhook/ig-comment-dm`, the same verify
   token, and subscribe to the **comments** field.
7. **Test** from a second Instagram account added to the app as a tester:
   comment PROMPTS, then RAKIM, and check the DM and the log row.
8. **Go public:** while the Meta app is in development mode, only accounts with
   a role on the app trigger it. Comments from the public may require switching
   the app to Live and passing Meta's App Review for those permissions.

**Rules Instagram enforces:** one private reply per comment, sent within 7
days of the comment. The workflow already skips comments it has answered and
ignores your own comments.
