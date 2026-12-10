# Content Briefing: Kev & Andre Peter's Wedding Website

This is the working source of truth for the site. It started from Wedding_Website_Content_Briefing.md (November 9, 2026, the two celebration version) and then folds in every decision made since in conversation with Andre Peter. Where the two disagree, the later decision wins, and the list at the end ("Where this overrides the November 9 briefing") says exactly where.

## The structure in one paragraph

The wedding is two linked celebrations one week apart. The **Nigerian Ceremony** (church wedding and Urhobo traditional ceremony, same day) is on **June 12, 2027 in Lagos, Nigeria**. The **Brazilian Reception**, a smaller gathering at a beach house, is on **June 19, 2027 in Salvador, Bahia**. Espaco Tropicalia is no longer the venue. The site reads as one love story told in two homes, with God at the center, and every guest treated as part of the story.

## Names and tone

- Andre Peter goes by "Peter" to Brazilian family and friends and "Andre" to Nigerian family and friends, so the site always shows "Andre Peter".
- Her name: "Oghenekevwe" only in page `<title>` tags and on the Home page, "Kev" everywhere else in the body, the footer and calendar entries.
- Hashtag: #OurAlliance2027 (a play on "aliança", the Portuguese word for wedding ring and covenant). Confirm with Kev before it goes on signage.
- Tone: elegant and timeless, warm and intimate. Bilingual, English and Portuguese as full parallel languages, Urhobo and Pidgin phrases kept as they are in both.
- Writing style: no em dashes, en dashes or hyphens used as punctuation, in the site, in chat replies and in these notes. The one exception is a citation attribution, such as the Bible verse reference. Established terms such as "aso-ebi" and given names are left alone.

## Site map

1. **Home.** (Dec 2026) The first screen is a paper cut shadow box, the one dark place on Home: on a deep teal band, an arched window framed in the site's teal with a thin gold line, looking onto a cream sky, a glowing moon, muted teal hills, a deep teal knoll with a rounded tree, two small seated figures and lights in the branches, and eight copper lanterns. The hero fills the whole screen, and the header only slides in once the visitor scrolls (it hides again back at the top). Over the scene, as real text: "Our Alliance" ("Nossa Aliança") in a script hand (Pinyon Script) that is written out left to right, the names, "Lagos · June 12, 2027", and the OA monogram. At the bottom of the window, small outlined RSVP Lagos and RSVP Salvador buttons ("Confirmar Lagos", "Confirmar Salvador"; Salvador is Brazil only). On load a CSS entrance of about 15 seconds plays once: the light reaches the sky and moon, the hills, tree and foreground follow, then the figures, "Our Alliance" written out (from about 3 seconds), the names, date, monogram and RSVP buttons, and the lanterns rise with a sway and settle. Afterwards the lanterns sway slowly and the moon's glow barely flickers, paused while the hero is off screen. Reduced motion shows the scene at rest. Nothing blocks scrolling. The opening seal and lifting veil were retired. Below the hero, grey kraft paper (`images/paper.webp`) is fixed behind the page with small cards of paper that settle in as you reach them: the countdown to June 12 with a note about the reception a week later, "One love story, told in two homes" with the Philippians 1:6 verse, and "Join us in" ("Junte-se a nós em") with three links as teal cards with a gold hairline (Our Story, Our Alliance, Our Faith). The God centered line was removed; the RSVP deadline is on the RSVP pages. The footer is paper too, not dark.
2. **Our Story.** How they met, the journey, a favorite memory, and a painting right below the page title. The long proposal story (July 9, 2026, Porto da Barra) was removed from the page in November 2026 at Andre Peter's request.
3. **Our Alliance.** One page: the couple (two full portraits), the wedding party, the family, and a tribute to Kev's father.
4. **Our Faith.** Both faith stories, the verse, the ceremony songs, a welcome for guests of every background.
5. **Our Ceremony** (Lagos, the Nigerian Ceremony). Links to RSVP Lagos. **Our Reception** (Salvador, the Brazilian Reception). Links to Getting to Salvador and RSVP Salvador. The navigation is flat, no dropdowns.
6. **Getting to Salvador** is a subpage of Our Reception, not in the navigation. Getting to Lagos was deleted in November 2026 and redirects to Our Ceremony.
7. **RSVP, two pages.** **RSVP Lagos** (a subpage of Our Ceremony): "Will you join Our Ceremony?" Yes or No, number of guests, a dietary dropdown, a travel or visa help flag. **RSVP Salvador** (a subpage of Our Reception): the celebration choice (Lagos, Salvador, both, or cannot come), number of guests, a dietary dropdown, a travel or visa help flag. Neither page is in the navigation, the old /rsvp.html redirects to RSVP Lagos, and the Home page has an RSVP Lagos and an RSVP Salvador button.
8. **Registry.** Honeymoon or cash fund. Pix key live, an international option pending.
9. **Gallery.** One shared album per city.
10. **FAQ.** Answered per city where it matters.
11. **Contact.** A form placeholder, no personal contact details published.

Retired pages and where their content went: Meet the Couple and Wedding Party and Family became Our Alliance. Traditions and Menu moved into the Nigerian Ceremony (traditions, glossary, Nigerian dishes) and the Brazilian Reception (Brazilian dishes). Schedule moved into the Brazilian Reception as a draft order of the day. Event Details became the Brazilian Reception. Travel became Getting to Salvador. Old addresses redirect through vercel.json.

Links to Our Reception, Getting to Salvador and RSVP Salvador are shown only to visitors detected in Brazil (the pages stay open by direct address, and country detection is a best guess). A persistent navigation with the English and Portuguese toggle sits on every page, and a footer of small flowers in varying sizes sits in the bottom right corner of every page.

## Page content that is settled

### Our Story and the couple
- How they met: through work, serving a young girl with a vision to organize a hackathon for students at her high school to become problem solvers.
- The journey: an unimaginable collision of two very different worlds that God ordained, built on learning each other's language (emotional, life, safety).
- Fun facts on Our Alliance: Andre Peter asked for Kev's LinkedIn instead of her phone number, they wrote a song together, and they once got lost on a safari in the middle of the desert and almost had to camp with the lions.
- Kev: lifelong learner, raised by pastors who planted churches, worship leader from a young age, learning piano, tennis, swimming and especially hiking, Francine Rivers (*Redeeming Love*, *The Masterpiece*), a heart for repositioning disadvantaged young people.
- Andre Peter: international educator in design and computer science, musician since childhood (keyboards, drums, guitar, still writes songs), surfs (not well, by his own account), serves the Tarkwa Bay community through Tarkwa Tech. The page no longer names his reading or the Tarkwa Tech project in the bio.

### Wedding party and family
- Sister of the Bride: Tejiri Akpokiniovo. Bridesmaids: Jay Jay, Mirabel, Rejoyce, Labake, Oyin, Debbie.
- Brother of the Groom: Anton Andre Wiggins. Groomsmen (first names only): Jeffery, Kleber, Luan, Lucas, Bruno, Rafael.
- Kev's family: mother Dr. Funmi Akpokiniovo, sister Tejiri, brothers Ufuoma and Ruona Akpokiniovo, nephew Nkosinathi Mbulawa.
- Andre Peter's family: father Anton Andre Wiggins (an apostle, no longer officiating), mother Angela Vaz, stepfather Aloísio Vaz (late), stepmother Ide Wiggins, brother Anton Jr, sisters Agatha Vaz and Hadassa Wiggins.
- In loving memory: Kev's father, Mr. Robert Akpokiniovo.

### Faith
- Kev's and Andre Peter's own faith stories are on Our Faith. Verse: Philippians 1:6.
- Ceremony songs: "What a Beautiful Name" (sung in Portuguese as "Quão lindo esse nome é"), "Behold," "Awake My Soul," led live by the couple with acoustic guitar and cajon. Guests take part through a responsive reading and a shared worship moment.
- Welcome note, in Kev's spirit: everyone is welcome without watering down what the couple believes, and the ceremony is a chance to encounter the light of God.

### Nigerian Ceremony (June 12, 2027, Lagos)
- Church, venue and time: to be announced (marked as coming soon on the page). Dress code: to be announced. Officiant: to be announced (Andre Peter's father will no longer officiate).
- A livestream placeholder block at the very top of the page, right under the hero, for guests who cannot travel ("Livestream link coming soon").
- Traditions shown: traditional attire, a family blessing and prayer over the couple. aso-ebi and money spraying are adapted for the day, not done in their fully traditional form. (Kev's original interview also named bringing in the bride, drumming and the prostration of the groom and groomsmen, which Andre Peter later trimmed from the page. They still happen, the site just does not list them.)
- A video placeholder under the livestream, an introduction to the Urhobo traditional ceremony for Brazilian guests (the video itself is still to be made).
- The glossary of Urhobo and Pidgin words and the Nigerian menu section were removed from the page in November 2026.
- Links to RSVP Lagos, add to calendar (Google Calendar and an .ics file).

### Brazilian Reception (June 19, 2027, Salvador)
- Beach house venue: to be announced. Timing: late afternoon into sunset, ending around sunset.
- Dress code: semi formal, not casual, women in spring colors.
- By invitation only: a clear note on the page says this is a simple, intimate gathering with limited space, for invited guests only. Guests who attend the Nigerian Ceremony do not need to come to Brazil. It is mainly for Brazilian family and friends who cannot make it to Nigeria.
- The sections on the sea, Bahia and the table, and on music and dance, were removed in November 2026.
- Community moments: mixed seating in short bursts, a cultural showcase moment, a shared or collaborative activity.
- The order of the day is a placeholder ("coming soon"). The old draft timeline was removed in November 2026.
- A clearly placed link to Getting to Salvador, add to calendar.

### Travel
- **Getting to Salvador:** the Brazilian government visa page (https://www.gov.br/pt-br/servicos/obter-visto-para-viajar-ao-brasil) as the official source, confirm with the nearest consulate. Some guests travel from Nigeria. As of April 2025 Brazil began requiring an online visa from United States, Canadian and Australian passport holders, to be reconfirmed before launch. Six suggested stays (Airbnb) in Salvador, budget and things to do pending, a city map.
- **Getting to Lagos** was deleted in November 2026, so the Nigeria visa guidance is no longer on the site.
- Visa information is shown to everyone, not only to guests who technically need it.

### RSVP, registry, gallery, FAQ, contact
- RSVP deadline: 19th February (2027). The form is a visible but disabled preview until a Tally or Formspree form is connected.
- Registry: Pix key live (the phone number key, under Andre Peter Duque Wiggins), no bank details are published on the page (the GBP Wise card was removed in Nov 2026), and international guests are pending a PayPal.me link that Andre Peter creates himself. No USD details yet.
- Gallery: one Google Photos album per city, links pending. FAQ: twelve entries covering getting there, dates, visas, lodging, dress codes, RSVP, language, livestream, registry and photos.
- Contact: a disabled form preview. No home address, phone number or personal email is published.

## Design

- Palette: spring mood blended into a sunrise and a sunset. Tokens live in css/tokens.css: sand and cream base, deep ocean teal, sunset coral (a darker coral for text and buttons so contrast passes), blush, muted gold, plus dawn lavender, dawn rose and sunrise gold for the Home sky.
- Typography: Playfair Display headings, Inter for body and forms.
- Motifs: a small gold diamond motif, a wave shape, the Home shadow box and paper cards, and the footer flowers. The briefing also suggested a light accent color per ceremony page. That is not applied, it was flagged for Andre Peter's approval.
- No photos yet, placeholders are labeled. A photoshoot is planned.

## Where this overrides the November 9 briefing

| Topic | November 9 briefing said | What the site does, and why |
|---|---|---|
| Kev's father | No family member has passed away | A tribute honors Mr. Robert Akpokiniovo, because Andre Peter confirmed in writing that this section should exist. The briefing misread Kev's form answer. |
| Andre Peter's bio, proposal story, wedding party | Still open | Written and on the site. |
| Hashtag | Open | #OurAlliance2027 is live as a working choice. |
| Nigerian ceremony elements | Lists four elements plus the prostration | The page keeps Andre Peter's later trimmed wording (attire and family blessing, aso-ebi and money spraying adapted). |
| Names | Kev and Peter | Oghenekevwe only in titles and on Home, Kev elsewhere, Andre Peter always. |
| Suggested stays | Not mentioned | The six Airbnb links were chosen near the old venue, so they are labeled as general Salvador suggestions until the beach house is chosen. |
| Order of the day | Moves into the ceremony pages | The Brazilian Reception only has a placeholder for the order of the day. The draft timeline was removed in November 2026. |

## Technical checklist

Mobile first. A shadow box hero on Home with a CSS entrance and a reduced motion resting state, then paper cards on kraft paper. Flower footer on every page. Language toggle on every page. Countdown to June 12, 2027 with a dated secondary note for June 19. City maps on both travel pages. RSVP with the event selector. Gallery by city. FAQ per city. Livestream placeholder. Add to calendar for both dates and simple sharing. No private contact details published. Redirects for retired pages in vercel.json. A private planner at /planner (see CLAUDE.md).

## Open items

1. **Lagos:** the church, venue and time for the Nigerian Ceremony.
2. **Salvador:** choose the beach house for the Brazilian Reception (then update the stays, the map and the order of the day).
3. **Dress code** for the Nigerian Ceremony.
4. **Guest lists:** who is invited to which event (the same 170 guests at both, or split by city).
5. **RSVP:** connecting the form (see the RSVP to planner plan). The deadline is set to 19th February.
6. **Contact:** connect a form, choose a way to be reached that does not publish personal details.
7. **Hashtag:** confirm #OurAlliance2027 with Kev.
8. **Adapted traditions:** agree with Kev on the final wording for aso-ebi and money spraying.
9. **Outfit change** between the two celebrations.
10. **Domain name,** RSVP and gallery tools, honeymoon fund (Pix is live, an international link is pending).
11. **Photoshoot** for Home, Our Story and Our Alliance.
12. **Livestream:** who is securing it for Lagos, and the real link.
13. **Order of the day** for the Nigerian Ceremony, to confirm with Andre Peter's father. The Salvador order of the day is a placeholder until the beach house is chosen.
14. **Visa rules:** reconfirm the Brazil rule for United States, Canadian and Australian passports on the gov.br page, and the Nigeria rules and official address, before launch.
15. **Travel content:** lodging, budget and things to do for both cities, plus the Brazil and Nigeria visa step by step guides.
