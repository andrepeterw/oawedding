This project is a bilingual (English and Portuguese) wedding website for
Oghenekevwe and Andre Peter. There are two linked celebrations: the Nigerian
Ceremony (Urhobo traditional and white wedding, same day) on June 12, 2027, in
Lagos, Nigeria, followed by the Brazilian Reception on June 19, 2027, in
Salvador, Bahia (a smaller gathering at a beach house, venue still to be
chosen, Espaco Tropicalia is no longer the plan). The full content and design
brief lives in content-briefing.md, read that first in every session. The site
should read as one love story told in two homes. Tone: elegant and timeless,
warm and intimate. The couple is Christian, evangelical, and wants faith
visibly at the center of the site without excluding guests of other
backgrounds. Guests are Brazilian, Nigerian (mostly Urhobo), American, and
Namibian. Build mobile first, static, fast, and simple. The public site has no
database of its own. RSVP answers go through one small function, api/rsvp.js,
into the planner's Redis record (see RSVP to planner below), so no Tally or
Formspree is used. Photo uploads use shared Google Photos albums, one per city. There is also a planner page at /planner for the couple only,
specified in CLAUDE_CODE_add_planner_page.md, never link to it from the public
site.

Site map: Home (a paper cut shadow box hero on a dark teal band, the one dark place on Home: an arched window with a moon, a tree, two figures and rising lanterns, full screen with the header appearing only after scrolling, a CSS entrance of about 15 seconds that rests afterwards, "Our Alliance" handwritten, the names, the Lagos date, the monogram and small RSVP buttons as real text; below it kraft paper fixed behind the page and paper cards, countdown to the
nearer date), Our Story, Our Alliance (couple, wedding party, family, in loving
memory), Our Faith, Our Ceremony (Lagos), Our Reception (Salvador), Registry,
Gallery (one album per city), FAQ, Contact. The navigation is flat, no dropdowns.
Subpages that are not in the navigation: Getting to Salvador and RSVP Salvador
(linked from Our Reception), and RSVP Lagos (linked from Our Ceremony). Getting to
Lagos was deleted. The old Meet the Couple, Wedding Party and Family, Traditions and Menu,
Schedule, Event Details and Travel pages, and the old file names nigerian-ceremony,
brazilian-reception, getting-to-lagos and rsvp, are retired and redirect through
vercel.json. A footer of small flowers in the bottom right corner appears on every
page.

Naming: Andre Peter goes by "Peter" to Brazilian family and friends and
"Andre" to Nigerian family and friends. The couple has chosen to display
his full name, "Andre Peter," everywhere on the site rather than picking
one, so it reads as one name to everyone rather than favoring either side. Where the names are displayed (header, Home heading, footer) "& Andre Peter" is wrapped in a span.name-pair (no wrapping inside), so on a narrow screen the line breaks before the ampersand: "Oghenekevwe" then "& Andre Peter".

Writing style: no em dashes, en dashes, or hyphens used as punctuation in
any site copy or in chat responses. Rewrite around them with commas,
periods, or "and"/"including" instead. The one exception is a citation
attribution (e.g. a Bible verse reference). Hyphens inside HTML/CSS/JS
identifiers (class names, attributes) are unaffected, that's code, not
prose. Proper names that happen to contain a hyphen (a person's given
name, an established term like "aso ebi" if spelled with one) are also
left alone rather than respelled.

Stack: plain HTML, CSS (with variables), and vanilla JS. No build step, no
npm dependencies (this environment's sandbox blocks the npm registry, so
avoid framework scaffolding that requires installing packages). A shared
js/main.js fetches partials/nav.html and partials/footer.html into every
page and handles the EN/PT language toggle (via .lang-en/.lang-pt spans
and html[data-lang]) and the mobile nav. Content-briefing.md lists several
open items (exact date, Andre Peter's bio, hashtag, etc.), leave clearly
marked placeholders for these rather than inventing facts.

Planner (added Nov 2026): a couples planning tool at /planner (planner/index.html,
planner.css, planner.js, tasks.js, sw.js). It is not linked from the public nav or
footer, has noindex, and robots.txt disallows it, but it has no password. Never
commit real figures, guest names or phone numbers: all money amounts stay 0 in
freshState(), real data goes in through the Backup and data panel (restore a
JSON backup). Data lives in the browser only (localStorage key
kp-wedding-planner-v1, keep the key and the mergeState and STATE_VERSION
migration). Every read and write goes through load() and save(), so a shared
store can replace them later. Interface labels are English and Portuguese from
a dictionary in planner.js, task text stays English. Colors and fonts come from
the shared css/tokens.css, and the planner's own stylesheet is separate so the
public page rules do not leak in.

Planner sync (optional): api/planner.js is a Vercel Function that stores one copy
of the planner in a free Upstash Redis database (the REST URL and token are
added to the Vercel project by the Redis integration, the function finds them
by name pattern). The browser sends only a SHA 256 hash of the user's sync code
as the storage address, so there is no login. Writes use compare and set on a
revision number. The client (the SYNC section of planner.js) is local first,
debounced, and merges three ways per record and per field, so both people can
edit at once. The ui section of the state is never synced. Without the database
the planner keeps working on one device and the Sync panel explains why sync is
off. The only npm package is redis (for a Redis Cloud REDIS_URL), keep it that way.

RSVP to planner (added Nov 2026): the public form on rsvp.html (js/rsvp.js) posts to
api/rsvp.js, which writes into the same Redis record as the planner. The record is found
from the PLANNER_KEY environment variable (the couple's sync code, set in Vercel, never in
the repo or in chat), hashed like the planner does. The function can only write: no way to
read the guest list, budget or checklist. An exact name match (trimmed, case and accent
folded, punctuation stripped) to exactly one guest updates that row (RSVP Attending or
Declined, event, diet, plus ones, lastRsvpAt, source "rsvp-form"). No match, or more than
one, adds an entry to data.rsvpInbox, shown as a review queue at the top of the planner's
Guests tab (Match to an existing guest, or Add as new guest, with a badge on the tab).
Declined guests stay on the list. Saves use the same compare and set on the revision, with up
to 5 retries. A hidden "website" honeypot and Redis counters (per name and per visitor)
slow down bots and double clicks, that is a light deterrent, not real security. The
update rules live once in js/rsvp-core.js, used by both the server and the planner. Shared
Redis code lives in api/_lib/store.js (underscore means it is not deployed as a function).
The planner's sync merges rsvpInbox per record like guests. The RSVP deadline is 19th February.
The planner stays the only place that shows who answered, the public page never does.

Two RSVP pages (added Nov 2026): rsvp-lagos.html ("Will you join Our Ceremony?", Yes or No) and
rsvp-salvador.html (the full choice of Lagos, Salvador, both or cannot come). One script,
js/rsvp.js, serves both and tags the answer with the page. A guest row holds one RSVP status
and one event, so a second answer is checked in js/rsvp-core.js (resolve): a first answer
applies, an Attending answer that names the other celebration makes the event Both, a repeat
applies, but a change of status (Attending to Declined or the reverse), or a different event on
a row that was set by hand in the planner, is queued in data.rsvpInbox as a conflict with the
page it came from, the existing answer and the matched guest, and the row is left untouched.
Unknown names are queued once per page.

Brazil only links (added Nov 2026): every link to Our Reception, Getting to Salvador and RSVP
Salvador carries class "brazil-only" and is hidden unless html[data-country="BR"]. js/main.js sets
that from the visitorCountry cookie, or from /api/country (api/country.js reads Vercel's
x-vercel-ip-country header, an IP based best guess) and then stores the cookie for 12 hours.
Unknown counts as not Brazil. This hides links only, the three pages stay open to anyone with
the address. Hidden for non Brazil visitors: the Our Reception menu item, the footer links to
Our Reception and RSVP Salvador, the Home RSVP Salvador buttons and the whole Reception event
card, the FAQ sentences that link to the Salvador pages, and the "Traveling with us" section of Our
Alliance. Locally there is no country header, so set the cookie visitorCountry=BR by hand to see them.
