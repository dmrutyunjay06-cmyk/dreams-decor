# Dreams Decor — architecture and design

## Design direction

Three low-probability directions considered before selecting the one that best suits the brief:
- **Earthbound Editorial** (0.07): Clay, parchment, and restrained serif typography give wedding florals a tactile, thoughtful, printed-journal character.
- **Midnight Atelier** (0.04): Deep ink, ivory, and sculptural contrast frame celebration imagery like a dramatic art gallery.
- **Sage & Sunroom** (0.09): Muted botanical greens and warm apricot create a light, naturally relaxed celebration mood.

**Selected: Earthbound Editorial.**

- **Design movement:** Contemporary marriage-and-party editorial with artisanal celebration cues.
- **Core principles:** Warmly human; photography-led; clear, calm navigation; romantic details without visual clutter.
- **Color philosophy:** Parchment and warm ivory create a soft canvas; muted clay/terracotta is the ownable brand signature; ink-brown text stays legible; restrained olive and antique-gold accents echo foliage and ceremony details.
- **Layout paradigm:** Editorial, asymmetric composition: expansive image-led hero, offset gallery, generous negative space, and horizontal service moments rather than a generic centered-card dashboard.
- **Signature elements:** A small botanical line-art mark; thin terracotta rules and section numbers; quiet flower/leaf details used as dividers, never as noisy decoration.
- **Interaction philosophy:** Clear page-to-page navigation, a prominent “Plan your celebration” action, gently responsive image cards, direct call/WhatsApp actions, and a visible English/Odia switch.
- **Animation:** Brief fade/translate-in on scroll only when reduced motion is not requested; subtle hover zoom and underline transitions; no looping parallax or motion that obscures text.
- **Typography system:** Cormorant Garamond for expressive English display headings, DM Sans for English UI, and Noto Sans Oriya/system fallback for Odia copy and glyph coverage. Keep text comfortable to read in both scripts.
- **Brand essence:** Marriage and party décor, stage design, and flower work for hosts who want a celebration to feel personal and unmistakably theirs; personality: graceful, warm, imaginative.
- **Brand voice:** Romantic but grounded; describe the feeling and details, not generic promises. Examples: “A celebration, dressed in your story.” and “From the first bloom to the last dance.”
- **Wordmark & logo:** A bespoke two-letter “DD” monogram paired with a fine botanical/flower line mark and the full serif wordmark “Dreams Decor”.
- **Signature brand color:** Soft terracotta/clay.

## Implementation architecture
- **Frontend:** Existing React 19 + TypeScript + Vite starter with Wouter routing. Provide distinct routes for Home (`/`), Services (`/services`), Lookbook (`/lookbook`), About (`/about`), and Contact (`/contact`), with a shared site header and footer.
- **Styling:** Existing Tailwind CSS v4 entry remains in place; page-specific responsive CSS in `client/src/index.css` provides the editorial layout and palette.
- **Assets:** Store copied, optimized visual assets under `client/public/images/`. Treat these as illustrative inspiration imagery, not the company's documented project photography.
- **Interactions:** React state controls mobile navigation, English/Odia content, route titles, and the enquiry form. Keep the owner-confirmed service area “Kans, Mitrapur, Baleshwer · 756020” and the call/WhatsApp actions visible across routes. Use `tel:+917735090773` for calls and `wa.me/917735090773` for WhatsApp. Submitting the Contact form opens a WhatsApp draft containing the visitor’s details; the visitor must tap Send in WhatsApp. Customer reviews remain omitted until authentic text is provided.
- **Services:** Static website only; no database, login, server feature, or external integration is needed.
- **Routes:** Keep `client/public/manus-routes.json` synchronized with all five source-declared website routes so each page can be opened directly from Preview.
