# Family Health Tree

**See which health conditions run in your family, and what to tell your doctor.**

**Live app:** https://maharanariddhi.github.io/family-health-tree/

**Source code:** kept in a private CS 124 course repository; the public `family-health-tree` repository holds the built site.

Doctors ask "Does this run in your family?" and most people can't answer, because the facts are scattered across relatives' memories. Family Health Tree lets you build your family tree as a medical pedigree chart, record the conditions your relatives have had and when they started, and see a family-history risk level for each condition, based on criteria published by the CDC. Then it helps you act on it: which check-ups to ask about and at what age, which kind of specialist to see, real doctors near you, your own health record and doctor visits, and a printable summary with questions to bring to your appointment. You can build the tree together with relatives, and keep their stories, birthplaces, and photos alongside their health. It records and explains; it does not diagnose or give medical advice.

![Welcome page with three steps: build your family tree, add health conditions, see your risk levels](docs/welcome.jpg)

## Features

### Building the tree

- **Pedigree chart.** The family is drawn the way genetic counselors draw it: squares for males, circles for females, a solid center for anyone with a condition, a slash for a relative who has died, and an arrow for you. Dad's side is on the left, mom's on the right, with great-grandparents above and cousins below their parents. Zoom in, zoom out, fit the whole family to the screen, or **find a person** by name.
- **Photos and person icons.** Give anyone a photo (cropped and shrunk on your device) or an emoji person icon in one of five skin tones. It shows inside their shape in the chart, and a condition moves to a small badge in the corner.
- **Family Interview, by voice too.** An Interview tab walks through Mom, Dad, and all four grandparents one question at a time (name, living, age, conditions), for filling in the tree while talking with a relative. Tap **Tap and say it** on any question to answer out loud: "She had diabetes when she was about sixty" ticks the condition and fills in the age, in English or Spanish.
- **Ask a relative.** Send a question about someone ("How old was Grandpa when his heart disease started?") as a link. The relative answers on their phone with no account, sends a link back, and the answer drops into that person's notes. The question and answer travel inside the links; nothing is stored on a server.
- **Call or text a relative in one tap.** Add a phone number to a living relative's profile, and a Call button appears on their profile and their slide in the family story; also, Ask a relative offers "Text Priya" with the question link filled in (you can ask Mom about Grandma), while Questions to ask your family texts each relative their own missing details, worded as "How old were you when…".
- **Questions to ask your family.** Under the Interview, everything still missing turns into a question ("How old was Asha when their diabetes (type 2) started?", "Where was Daniel born?"), grouped by person, closest relatives first. Tick one off once asked (remembered on the device), copy the rest into a message, or tap Fill in to open that person; a question goes away once its answer is in the tree.
- **Search everything.** A search button in the top bar (or press / or Ctrl/⌘+K) finds people, conditions, family medicines, your medicines, allergies, doctors, visits, lab tests, symptoms, and vaccines, grouped by kind. Picking a result opens that person's profile, the condition's page, or jumps to that part of My health. Matches ignore capitals and accents, and condition names match in English or Spanish.
- **Search and a "Still missing" checklist.** Search the tree by name, condition, or medicine; matches stay bright and everyone else fades. Each relative's editor lists the details still missing (age, year born, when each condition started, birthplace), and tapping one jumps to it.
- **Notes** on each person and each condition, marked with a note icon in the chart.
- **Any condition.** Pick from common conditions or type your own.
- **Undo.** Removing a relative, or a condition in their editor, shows "Removed Leo. Undo" for 8 seconds; Undo puts them back in the same place with everything they had.
- **Save the tree as a picture.** One button downloads the chart as a sharp PNG with a title, the date, and the legend, always on a white background so it prints and texts well, even in dark mode.
- **Light or dark pictures.** Save the tree or the timeline as a picture in light or dark colors, whatever mode the device is in.

### Understanding the risk

- **Family-history risk levels.** Each condition gets a **High**, **Moderate**, or **Average** level, in red, yellow, and green, with a plain-language reason ("Grandpa S. had it at 52, which counts as early"). Clicking a condition highlights the relatives who have it.
- **Why it's High.** Pick a condition and the box under the tree explains the level: which relatives set it, and what that means for your own chance, in plain words.
- **How it's passed down.** Click a condition and colored lines trace each relative who has it down to you, with a note saying which side of the family it comes from.
- **Patterns in your family.** For any condition two or more people share, the tree page points out what stands out ("2 on Mom's side", "In 3 generations", "Started younger in each generation: 55 → 45 → 30") and can light those people up in the chart. Observations only, never a diagnosis.
- **Compare two relatives.** On the Conditions page, pick any two people to see their conditions side by side with the age each started; the ones they share come first, highlighted and marked "Both" ("They share 2 conditions: Diabetes (type 2), High blood pressure.").
- **When it started.** A chart of the age each relative's condition began, one row per condition, colored by side of the family, with your own age marked, so a pattern like "heart disease in the early 50s" stands out.
- **Your children's view.** A Me / My children switch on Risk overview runs the same CDC rules one generation down (you're their parent, your parents their grandparents), shows each condition's level for your children next to yours, why it's lower or higher, and who it comes through. It counts your side only and says their other parent's family matters just as much.
- **Screening timeline.** A third tab on Risk overview lists the check-ups worth asking a doctor about because of what runs in your family, each worded as a question with its usual starting age (from USPSTF, American Cancer Society, ADA, and AHA guidelines) and moved earlier when a close relative was diagnosed young. Split into "Now" and "Coming up" by your age.
- **Conditions.** A menu page listing every condition in the family. Each opens its own Questions & answers page: what it is, with a three-step drawing of how it develops, the signs, who in the family has it and when it started, why family history matters (BRCA genes, Lynch syndrome, and more), what else raises the chance, how doctors check for it, who to see, and what to ask. Written from public CDC and NIH information, in English and Spanish.
- **What each disease is,** with a link to the official CDC or NIH page.
- **Health terms.** A glossary of 20 health words in plain language. On condition pages, tap a dotted-underlined word like "insulin" or "screening" to see what it means.
- **Relatives' medicines.** Record what a relative took for a condition, with a note like "helped a lot". It shows on the Doctor summary and on that condition's page, as a family record rather than a recommendation.

### Taking it to a doctor

- **Who to see.** Each risk names the kind of specialist who treats it, such as a cardiologist for heart disease, and suggests a genetic counselor when a cancer runs strongly in the family.
- **Find a doctor nearby.** Type a ZIP code to see the five closest specialists of that kind, nearest first, with how far away each is, address, map link, and phone number, from the U.S. government's public directory of licensed clinicians. Search a relative's ZIP code too, like where your parents live; ZIP codes searched before stay one tap away. A short guide shows first-time users how, and a clear message explains a mistyped ZIP code or an area with no matches.
- **Female or male doctor.** An Any / Female / Male choice under the ZIP box shows only women or only men (from the directory's listed gender), remembered for next time; changing it redoes the search.
- **Doctor summary.** One printable page with risk levels, who to see, relatives with conditions, your medications and allergies, and **questions for your doctor** with space for the answers. It prints or saves as a PDF.
- **QR code for your doctor.** The doctor scans it and sees your family history on their own phone, read-only. The history is packed into the link itself, listing relatives by relationship rather than name, so nothing is uploaded.
- **QR code on paper.** The printed Doctor summary carries a QR code the doctor can scan for a read-only copy (no names, nothing uploaded).
- **Family packet.** One button prints the doctor summary plus the family tree, Patterns in your family, and the timeline, each on its own page, black on white even in dark mode.
- **Lifestyle and a score card.** Record whether relatives smoked, exercised, and ate well (Yes / No / Not sure), and print a one-page family health score card with a colored box per condition.

### Your own health

- **My health.** Your medications (dose and how often), allergies (and the reaction), blood pressure and weight readings, lab results, the emergency card and its lock-screen picture, the printable medicine list, a symptom log, and vaccinations. It stays private to you, even when the family tree is shared.
- **Your doctors.** Save the doctors you see (with a tap-to-call number) and pick them when adding a visit; doctors from visits are added automatically.
- **Edit a doctor, or start a visit with them.** Change a saved doctor's name, specialty, phone, address, or add a note like "Mom's heart doctor" (renaming keeps their visits with them); "New visit" opens the visit form with that doctor filled in.
- **Visits per doctor, and saving from the search.** Tap a doctor to see every visit with them and what they said; save any doctor from Find nearby doctors to your list in one tap.
- **Emergency card.** Add an emergency contact and blood type, and your conditions, medicines, and allergies fill in the rest: print it as a credit-card-size front and back for your wallet, or save a phone lock-screen picture that can be read without unlocking.
- **Doctor visits.** Log each visit with the doctor, the reason, questions to ask (suggested from your family's risks), notes, and next steps.
- **Before and after a visit.** A "Before you go" checklist for upcoming doctor visits, and afterwards a place to tick which questions the doctor answered and note what they said.
- **Share how it went.** Turn a visit into a short message (each question and the doctor's answer, plus next steps) to send to family by text or copy.
- **Reminders.** "Add to calendar" saves a visit to Apple, Google, or Outlook calendar, and a **Coming up** card lists visits in the next 60 days.
- **Visit prep.** "Prepare for this visit" on an upcoming doctor visit gathers your questions, recent symptoms, latest blood pressure, weight and lab results, medicines, allergies, and what runs in your family onto one page, and prints it with lines for notes.
- **Printable medicine list.** "Print medicine list" on My health prints one page for a pharmacist or a new doctor: allergies boxed at the top, then medicines with dose, how often, and usual time, blank lines for anything else, your doctors with phone numbers, and your emergency contact.
- **Medicine reminders.** Give a medicine a daily time and "Add to calendar" saves a reminder that repeats every day at that time, with an alert, in Apple, Google, or Outlook calendar.
- **Blood pressure & weight.** Log readings (either or both) and see a small chart of each over time: two separate charts, never one with two scales, with the latest value at the end of each line and a readout on hover or with the arrow keys. The newest three appear on the Doctor summary. The app records the numbers; it doesn't judge them.
- **Lab results.** Record cholesterol (total, LDL, HDL, triglycerides), A1C, fasting blood sugar, or any other test with its date; a test done twice or more gets a chart like blood pressure. The Screening timeline adds "Last checked: Nov 2026" to its cholesterol and blood sugar questions, and the Doctor summary lists the latest result of each test.
- **Symptom log.** Jot down what you notice ("Headache, lasted 2 days") with a date; the newest five appear under "Recent symptoms" on the Doctor summary.
- **Vaccinations.** Record your shots and the year of the latest one. Tetanus (every 10 years), flu, and COVID-19 (every season) show when one may be due, and the Doctor summary asks: "Tetanus (Td/Tdap): last one 2016, usually every 10 years. Am I due for one?"

### Your family's story

- **Heritage map.** Record where each relative was born and a few lines of their story; a world map pins every birthplace.
- **Family timeline.** A Timeline tab tells the family's story year by year: births, when each condition started, deaths, your doctor visits, and family moments you add ("1998: Mom moved to Chicago"). Years are worked out from ages (marked "about") or from an optional Year born. Save it as a picture to share.
- **Family album.** An Album page shows everyone's photo in a grid by generation (great-grandparents down to children), with their icon or initials and an "Add a photo" link when there's no photo yet. Tap anyone for a large view with their relationship, birthplace, and story, then step through the family with the arrows, a swipe, or the arrow keys.
- **Family story slideshow.** "Play family story" on the home screen presents each generation, with photos, birthplaces, and stories.
- **On this day.** Add a relative's birthday, and the tree page shows it on the day ("Kamala was born 85 years ago today") along with the week's upcoming birthdays. "Add birthdays to my calendar" saves one calendar file that puts every living relative's birthday on your calendar each year, with a reminder that morning. On the day itself, "Text Priya happy birthday" opens your messages app with a birthday text, and you can tick a box to add a gentle "have you had your yearly checkup?" line.

### Building it together

- **Family sharing.** Sign in with Google (optional) and invite relatives with a link. Everyone sees the same tree, and changes show up for everyone within seconds. Only people you invite can see it.
- **Family activity.** A feed on the tree page shows who changed what ("Mom added Diabetes (type 2) to Grandma · just now"), and green dots show who has the app open.

### Coming back to it

- **Family check-in.** After six months with no changes, the tree page asks "Last updated 6 months ago. Anything new in the family?" and walks through each relative one at a time: "Still the same?" or "Something's new", which opens their editor and moves on when you save. "Check in on everyone" starts it any time.
- **Grow your tree.** A family history score and a "Next:" suggestion for what to add, plus 12 achievements that pop up as you earn them.
- **Your family in numbers.** A link under the score opens a recap card (people, generations, countries, conditions tracked, the most common condition, the oldest relative, the earliest birth year, and where everyone was born) to save as a picture, or share straight to a text on phones.
- **Settings.** A gear button opens one page for language, theme color, backup and restore (download the whole family as a file and load it back on any device), Family sharing, and Start over (erases the tree after asking).
- **Quick tour.** The first time someone taps Start, a small card walks through four stops (the tree, Risk overview, the Doctor summary, then the language and Settings buttons), opening each page and pointing at it with a pulsing ring. Skip or finish it and it never comes back; Settings has "Show the tour again".

### Made for everyone

- **English and Spanish.** Switch anywhere; the doctor summary can be printed in English for the doctor.
- **Light or dark.** Settings offers Match my phone, Light, or Dark; the choice is remembered and applied before the page draws, so it never flashes the wrong color. Saved pictures still offer both color sets.
- **Large text.** A Normal / Large switch in Settings makes every word and button about 20% bigger, for grandparents filling in the tree with you; it's remembered, and every page still fits a phone without scrolling sideways.
- **About & privacy.** A plain-language page, linked from every screen, listing each kind of information the app keeps, where it's kept, who can see it, and how to erase it.
- **Clean, app-like design** in light and dark mode (following the phone or picked in Settings), with the Plus Jakarta Sans font and seven theme colors to choose from.
- **Works on phones,** with a tab bar along the bottom. On an iPhone, open the link in Safari and choose Share → Add to Home Screen to install it like an app.

## Screenshots

| The tree page | Screening timeline |
|---|---|
| ![Family tree page with a pedigree chart of three generations using emoji person icons, a family history score, a Coming up visit, and Patterns in your family](docs/pedigree-chart.jpg) | ![Screening timeline tab on Risk overview with questions for a doctor, split into Now and Coming up, such as colon cancer screening at 39 instead of the usual 45](docs/screening-timeline.jpg) |

| Who to see and nearby doctors | Your children's view |
|---|---|
| ![Risk overview cards with what each disease is, who to see, and the closest endocrinologists for a ZIP code, with an Any / Female / Male choice](docs/risk-cards.jpg) | ![My children view comparing each condition's level for your children with yours, and who in their family has it](docs/children.jpg) |

| A condition's Questions & answers | Doctor summary |
|---|---|
| ![Diabetes page with a three-step drawing of how insulin resistance develops, and sections for signs and who in the family has it](docs/condition-page.jpg) | ![Doctor summary with medications, allergies, and each risk level with the reason and who to see](docs/doctor-summary.jpg) |

| Heritage map | My health |
|---|---|
| ![World map with numbered pins for where relatives were born, and the stories of those born in India](docs/heritage.jpg) | ![My health page with medications, allergies, and saved doctors with a tap-to-call number](docs/my-health.jpg) |

*Screenshots use a made-up example family. The nearby doctors come from the public NPI Registry.*

## How the risk levels work

The levels follow the CDC's family history risk stratification criteria (Scheuner et al., as published in [*Preventing Chronic Disease*, January 2010](https://www.cdc.gov/pcd/issues/2010/Jan/08_0221a.htm)). Those criteria look at **who** has a condition (parents, siblings, and children count more than grandparents, aunts, and uncles), **which side** of the family, **how many** relatives, and whether it started **early** (for example, type 2 diabetes at 50 or younger, or heart disease at 55 or younger in men).

| Level | Example of what sets it |
|---|---|
| High | A parent or sibling had it early, or two or more parents or siblings have it |
| Moderate | One parent or sibling had it later in life, or two grandparents, aunts, or uncles on the same side have it |
| Average | No close relatives have it, or only one more distant relative |

The criteria name eight conditions: coronary heart disease, stroke, type 2 diabetes, and colon, prostate, breast, ovarian, and endometrial cancer. Other conditions get a level from the same family-pattern rules, without the early-onset rules, and are labeled **estimate**. Great-grandparents and cousins appear in the chart but don't change the levels, as in the criteria.

## Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser (GitHub Pages)"]
        UI["React screens<br/>Tree · Interview · Heritage · Timeline · Risks · Conditions · My health · Summary · Sharing"]
        Logic["Plain TypeScript<br/>pedigree layout · CDC risk rules · screening ages · specialists · questions · score · calendar"]
        Text["i18n<br/>English · Spanish"]
        Store[("localStorage")]
        Sync["Family sharing<br/>loaded only when used"]
    end
    subgraph Vercel["Vercel"]
        Api["api/doctors.ts<br/>doctor search"]
    end
    subgraph Firebase["Google Firebase"]
        Auth["Google sign-in"]
        DB[("Firestore<br/>shared tree · activity · private My health")]
    end
    NPI[("NPI Registry<br/>U.S. government")]
    UI --> Logic
    UI --> Text
    UI <-->|"family and records"| Store
    UI -->|"specialist + ZIP"| Api
    Api --> NPI
    UI <--> Sync
    Sync --> Auth
    Sync <-->|"live updates"| DB
```

The app is a static single-page app that works entirely in the browser; without signing in, the family never leaves the device. One small server function on Vercel handles the doctor search, because the NPI Registry doesn't accept requests from web pages. Family sharing uses Firebase: Google sign-in, and a Firestore database that sends every change to everyone in the family live. Its code is downloaded only by people who use sharing, and `firestore.rules` decides who can read and write what (only invited family can see a tree; each person's My health record is readable only by them). The chart layout, risk rules, questions, score, and storage are plain TypeScript functions, kept separate from the React components so each can be tested on its own. All text lives in one English and one Spanish file.

| Part | File |
|---|---|
| Data types (family member, condition, health record) | `src/types.ts` |
| Relationships and form validation | `src/family.ts` |
| Pedigree layout: places each generation, couple, and sibling group without overlaps | `src/pedigree.ts` |
| Family-history risk levels | `src/risk.ts` |
| Specialists for each condition, questions for the doctor, and the screening timeline | `src/specialists.ts`, `src/doctorQuestions.ts`, `src/screening.ts` |
| Patterns, your children's levels, and the family check-in | `src/patterns.ts`, `src/childrenRisk.ts`, `src/checkIn.ts` |
| Disease descriptions and CDC/NIH links | `src/conditionInfo.ts` |
| Nearby doctor search (server, and calling it from the app) | `server/doctors.ts` (deployed as `api/doctors.ts`), `src/doctorSearch.ts` |
| My health, doctor visits, and calendar files | `src/healthRecord.ts`, `src/calendar.ts` |
| Interview, heritage, slideshow, the family album, photos, and person icons | `src/interview.ts`, `src/heritage.ts`, `src/slideshow.ts`, `src/album.ts`, `src/photo.ts`, `src/avatar.ts` |
| Family history score and achievements | `src/progress.ts` |
| Family sharing: invite links and change tracking, Firebase, and the sync hook | `src/sharing.ts`, `src/cloud/`, `firestore.rules` |
| English and Spanish text | `src/i18n/` |
| Saving, loading, and backups | `src/storage.ts` |
| Screens and components | `src/App.tsx`, `src/components/` |
| Styles: shared design tokens, then one file per part of the app | `src/styles/` |

## Key decisions

- **Risk levels, not percentages.** A real percentage chance depends on age, lifestyle, genetics, and disease-specific models, so a number computed from a family tree alone would be misleading. The app uses published CDC criteria instead and says what each level means for a doctor's visit.
- **Questions, never advice.** The doctor summary and the screening timeline suggest questions to ask, not what to do; the doctor decides. The screening timeline's ages come from published guidelines (USPSTF, American Cancer Society, American Diabetes Association, American Heart Association), and the page names them.
- **A pedigree chart instead of a simple list.** It's the standard format in genetic counseling, so the chart is familiar to a doctor. That meant writing a custom layout algorithm rather than using a charting library.
- **Accounts are optional.** Family health history is sensitive, so the app works fully without signing in, and then the family stays in the browser (only a specialist type and ZIP code leave the device, for the doctor search). Signing in is only for sharing with relatives, who join by an invite link that can't be guessed.
- **My health is never shared.** In a shared family, everyone edits the same tree, but each person's medications, allergies, and visits stay in a private space only they can read.
- **A ZIP code instead of location access.** It's more private and works on every device.
- **Built from feedback.** A classmate couldn't find the risk results, which led to the risk sidebar that stays in view; a group critique led to the specialists and nearby-doctor features; a classmate's app (Lock In) inspired the score, reminders, and family sharing that give people a reason to come back.

## Tech stack

React 19 · TypeScript · Vite · SVG · d3-geo (heritage map) · qrcode · Firebase Auth and Firestore (family sharing) · Vitest · Lucide icons · Vercel (doctor search) · GitHub Pages

## Run it locally

Requires [Node.js](https://nodejs.org) (LTS).

```bash
npm install
```

```bash
npm run dev
```

Then open the address it prints (usually http://localhost:5173). The doctor search runs inside the local dev server, so Find nearby works locally too.

Family sharing needs a Firebase project. Put its web settings in a `.env.local` file (kept out of git) as `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, and `VITE_FIREBASE_APP_ID`, and publish `firestore.rules` in the Firebase console. Without the file, everything else works and sharing is simply turned off.

## Test

```bash
npm test
```

516 tests in 94 files cover the chart layout (placement and no overlaps), each CDC risk rule, specialists and doctor questions in both languages, the doctor search (with fake directory answers) and its Female / Male filter, distances and nearest-first order, recent ZIP codes, and its messages, editing a saved doctor, form validation, the interview, heritage, slideshow, the family album, photos and person icons, the score and achievements, calendar files (visits, daily medicine reminders, and yearly birthdays), the symptom log and vaccine intervals, family sharing (invite links, what changed, the activity feed, who's online), the tree and timeline pictures' layout and light or dark colors, the timeline, the About & privacy and Settings pages, pattern finding, your children's risk levels, the screening timeline's ages, undo, comparing two relatives, questions to ask your family and texting them, the quick tour, the text size and light or dark settings, the family-in-numbers card and its picture, blood pressure and weight readings, the family check-in reminder, search (the tree's and search everything), each relative's missing-details checklist, birthdays, the printed family packet, condition pages and their explanations, glossary links, the main screens, and saving, loading, backups, and erasing, including recovering from corrupted saved data.

## Speed and accessibility

Google Lighthouse scores for the welcome screen (Lighthouse 12, on the live site, November 30, 2026):

| | Performance | Accessibility | Best practices | SEO |
|---|---|---|---|---|
| Phone | 99 | 100 | 100 | 100 |
| Laptop | 100 | 100 | 100 | 100 |

To get there, every text and button color was checked to reach at least a 4.5:1 contrast ratio in light and dark mode and in all seven theme colors, and each page besides the tree loads only when it's first opened, so the first screen appears in under 2 seconds on a phone.

## Deploy

The site:

```bash
npm run deploy
```

Builds the site and publishes it to the public repository `maharanariddhi/family-health-tree`, which GitHub Pages serves at https://maharanariddhi.github.io/family-health-tree/.

The doctor search server:

```bash
npx vercel deploy --prod
```

It's served at https://family-health-tree-api.vercel.app and only answers the app's own website.

## What's next

- Telling a ZIP code that doesn't exist apart from an area with no matching doctors.
- More classmates trying it, and a review of the Spanish by a native speaker.

Built by Riddhi for CS 124 at the University of Illinois, working with Claude Code.
