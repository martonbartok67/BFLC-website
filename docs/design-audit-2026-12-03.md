# Design audit · BFLC website · 2026-12-03

Method: production build (Next 16), all 9 routes measured in a real browser at 375px and 1280px: computed font
sizes, spacing, buttons, form labels, motion, links. Checklist from the "AI tells" and design-tips videos Márton shared.

## Verdict
Technically the tidiest site: it uses Tailwind's own scale, so only 12 font sizes and 4 off-grid values. Visually it
carries the **biggest AI tells** of all the projects. It started as a v0.dev scaffold and still looks like one:
glowing blurred blobs, Geist + shadcn defaults, and fade-in on most blocks.

## Findings, most important first
| # | Finding | Evidence | Fix |
|---|---|---|---|
| 1 | **"Glowing blobs" tell.** Three 480–560px blurred, floating orbs behind every page, plus blurred orbs in each dark navy section. This is the first item on the "AI tells" list. | `components/ambient-background.tsx:16-22` (`blur-[100px] animate-float`); 19 `blur-*` orbs in `app/` + `components/`. | Remove `AmbientBackground` and the section orbs; let the navy gradient and photos carry the dark sections. |
| 2 | **Template defaults.** Geist Sans everywhere + shadcn buttons/badges = the stock v0/Next look. | 1 family (GeistSans) on 1,885 text nodes. | Add one display face for headlines (club identity), keep Geist for body. A design decision, so it's a separate task. |
| 3 | **Fade-in on most blocks.** | 33 `<Reveal>` + 16 `motion.*` uses. | Keep motion on the hero and gallery; render text blocks and lists static. |
| 4 | **Buttons below 44px.** "Elfogadás", "Írj nekünk", "Üzenet küldése", "Feliratkozom", "Követés" are 36px; main CTAs 40px. Meets WCAG AA (24px) but is small on a phone. | Measured heights 36/40px at 375px. | `h-11` (44px) for primary actions. |
| 5 | **Loose headline line-height.** Some 36–48px headings sit at 1.25–1.38. | e.g. H2 48px lh 1.25, H2 36px lh 1.38. | `leading-[1.05]`–`1.15` on all display headings (page H1s already use 1.05). |
| 6 | **Centred long paragraphs** on Home (about intro) and `/collaboration`. | 2 paragraphs > 180 characters, `text-center`. | Left-align body paragraphs; keep short leads centred if wanted. |

## Passed
- 12 font sizes, 4 off-grid values (both from the menu toggle and an icon gap), no horizontal overflow at 375px.
- Contact form: name, email and message fields all have real labels (placeholders are extra hints, fine).
- All 9 internal routes return 200. No emoji. The only italic text is the "Szünet" break marker (fine).

## Not verified
24 external links (socials, Brevo form, Google Calendar, 19 competition/partner sites) are blocked by the cloud
session's network. The competition sites are the most likely to rot. Click through them during the 2026/27 content update.
