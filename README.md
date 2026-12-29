# SUNSHIELD SAFETY SOLUTIONS

Next.js 15 + TypeScript + Tailwind CSS, deployable on Vercel.

## Setup
1. `npm install`
2. Copy `.env.example` to `.env.local`.
3. `npm run dev`
4. Configure Vercel environment variables before launch.

## Required launch configuration
- Set `NEXT_PUBLIC_SITE_URL` to your verified live HTTPS domain (used for sitemap).
- Set `RESEND_API_KEY`, `ENQUIRY_TO_EMAIL`, `ENQUIRY_FROM_EMAIL` using a verified sender domain in Resend. The form returns an honest error until configured.
- Set `NEXT_PUBLIC_WHATSAPP_NUMBER` in international format without + to enable floating WhatsApp.
- Add a verified phone number to enable click-to-call. No number was supplied, so no fake phone link is included.
- Add actual business address/map only when verified.
- Add approved genuine customer testimonials and real project images only after permission.
- Confirm service claims, technical specifications, service coverage and legal/privacy policy with the business owner.
- Before launch, replace example domain, verify site ownership in Google Search Console, and test live enquiries.

## Assets
Four AI-generated architectural illustrations are reused across pages; they are not evidence of completed installations. Visual in this file was generated with Microsoft Copilot.

## Limitations
Rate limiting, bot protection and spam filtering should be added at the deployment edge or API before public launch. LocalBusiness structured data intentionally omitted until verified phone/address/business identity is available. No unverified reviews or certifications are published.
