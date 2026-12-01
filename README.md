# Friends to Amigos

### Your offline Spanish-learning companion.

Learn practical Spanish from **A1.1 to B2.2**, build confidence with short activities, and revisit
what you have learned through Practice and Review. Start with English support and gradually
use more Spanish, with Spain-first vocabulary and vosotros/as.

**Offline-first · No account · No cloud grading · Your learning data stays on your device**

**Learn something new. Practise it. Remember it later.**

**1.11.0 · A1.1–B2.2 · Android 8.0 or newer**

## Download for Android

**[Get the latest verified Android test build](https://github.com/mmwiza1/Friends-to-Amigos/actions/workflows/android.yml?query=branch%3Amain)**

[View the features](#features) · [Explore screenshots](#screenshots) · [Installation instructions](#installation)

Open the latest **successful main run**, then download **friends-to-amigos-android** under
**Artifacts**. Extract the ZIP to find `app-debug.apk`. GitHub may require you to sign in to download
artifacts.

These are development/test builds for **Android 8.0 (API 26) or newer**. Tagged APK releases,
when published, appear on the [Releases page](https://github.com/mmwiza1/Friends-to-Amigos/releases).
See [build results and testing limits](BUILD_STATUS.md) for verification evidence.

## Features

### Get Started

Begin with useful phrases, clear English support and a gentle introduction to Spanish.
Recognition, supported completion and sentence construction build towards recall and practical
use. Home makes the next lesson easy to find, and Continue takes you straight to the next
required activity.

### Learn Spanish in Context

Explore **576 activities across 64 units**, from greetings and everyday situations to connected
writing and B-level discussion. Short dialogues and **256 stories** bring back familiar language
through practical situations, friendships and misunderstandings.

Specific language targets use choices, cloze passages and sentence tiles. Genuine guided writing
begins at A2.2 and grows through B1/B2, with conservative feedback and model comparison.
Course completion is separate from mastery and is not CEFR certification.

### Practice Your Skills

Choose from **13 optional Practice activities**, with recommendations based on your learning
history and weak areas:

- **Verb in Context and Verb Trainer** — use verb forms in sentences and practise Spain-first tables.
- **Sentence Builder, Spot the Mistake and Numbers & Time** — construct Spanish, understand errors and practise everyday figures.
- **Word Match and Rapid Recall** — strengthen familiar vocabulary.
- **Write from Memory and Listen & Write** — retrieve language from completed lessons.
- **Listening, Speaking and Shadowing** — understand spoken Spanish, say your answer aloud, or listen and repeat.
- **Fix My Mistakes** — work on recent and recurring difficulties.

Listening uses authored audio where available and synthetic Spanish (Spain) speech with an
installed voice. Speaking and Shadowing are self-assessed: the app does not record your voice
or score pronunciation. Practice strengthens learning without completing required course lessons.

### Remember What You Learn

Review brings together due items, weak concepts and earlier material for spaced retrieval.
See what needs practice, open a short grammar refresher, and return to a related activity.
Course progress and evidence of learning remain separate, so finishing a unit does not imply
you will remember it forever.

### Explore Vocabulary and Reference

Tap Spanish words before answering for meaning, pronunciation and useful phrase information.
Search the offline **English ⇄ Spanish dictionary**, save vocabulary, and find it again in
**Profile → Vocabulary → Saved Words**.

Profile also includes Grammar Reference and **Content for Your Level**: curated films/TV,
books, narrated stories, Steam games and YouTube resources. Recommendations are editorial
suggestions, not official CEFR ratings. External resources need internet and may require payment,
registration or regional access.

### Privacy and Data Ownership

Lessons, stories, Practice, Review, dictionary and progress work locally without an account or
backend. Export and import your learning progress from Profile.

Optional beta diagnostics stay on your device and can be paused, reset or exported explicitly.
They exclude learner names, answers, free-writing text, dictionary searches and audio.
Separately submitted answer reports can contain your response so you can export it for editorial
review; nothing is uploaded automatically.

## Installation

1. Download the Android build above and extract `app-debug.apk` from the artifact ZIP.
2. Open the APK on your Android phone. If prompted, allow **Install unknown apps** for the browser or file manager you used.
3. Open Friends to Amigos and choose where to begin. Core learning works offline; an installed Spanish (Spain) voice is needed for synthetic speech.
4. Existing testers: **export a progress backup before upgrading**. Debug-signing keys can differ between builds. If Android reports a signing conflict, verify your backup before uninstalling, then install and restore it.

These are test builds. Physical-device, TalkBack, OEM keyboard and acoustic speech checks remain
separate from automated browser and Android unit tests. See the [testing checklist](docs/release/USER_TESTING.md).

## Screenshots

<!-- app-showcase:start -->
Showcase UI: **1.11.0** · Android versionCode 22. Clean browser-simulated app viewports with illustrative learner data; no Android system UI or physical-device capture is claimed.

| Learn with support | Build and explore | Keep progressing |
| --- | --- | --- |
| <img src="docs/screenshots/home.png" width="180" alt="Continue Learning and Today"><br>Continue Learning and Today | <img src="docs/screenshots/learn.png" width="180" alt="Your current course position and next activity"><br>Your current course position and next activity | <img src="docs/screenshots/beginner.png" width="180" alt="A supported first Spanish lesson"><br>A supported first Spanish lesson |
| <img src="docs/screenshots/cloze.png" width="180" alt="Build a connected message with contextual gaps"><br>Build a connected message with contextual gaps | <img src="docs/screenshots/sentence-building.png" width="180" alt="Construct Spanish with supplied word tiles"><br>Construct Spanish with supplied word tiles | <img src="docs/screenshots/dictionary.png" width="180" alt="Explore a Spanish word before selecting an answer"><br>Explore a Spanish word before selecting an answer |
| <img src="docs/screenshots/story.png" width="180" alt="A standalone reading episode with vocabulary support"><br>A standalone reading episode with vocabulary support | <img src="docs/screenshots/feedback.png" width="180" alt="Understand a mistake and compare natural Spanish"><br>Understand a mistake and compare natural Spanish | <img src="docs/screenshots/games.png" width="180" alt="The Practice hub and optional activities"><br>The Practice hub and optional activities |
| <img src="docs/screenshots/conjugations.png" width="180" alt="Verb in Context with separate answers for each blank"><br>Verb in Context with separate answers for each blank | <img src="docs/screenshots/review.png" width="180" alt="Due Today, Weak Areas and Past Mistakes"><br>Due Today, Weak Areas and Past Mistakes | <img src="docs/screenshots/profile.png" width="180" alt="Your level, streak and Vocabulary tools"><br>Your level, streak and Vocabulary tools |
| <img src="docs/screenshots/saved-words.png" width="180" alt="Your personal saved vocabulary"><br>Your personal saved vocabulary | <img src="docs/screenshots/recommendations.png" width="180" alt="Content for Your Level with editorial guidance"><br>Content for Your Level with editorial guidance | <img src="docs/screenshots/lesson-complete.png" width="180" alt="Continue directly to the next required activity"><br>Continue directly to the next required activity |
<!-- app-showcase:end -->

[Explore the app gallery](docs/screenshots) · [Screenshot policy and integrity](docs/SCREENSHOT_POLICY.md) · [Visual release checklist](docs/RELEASE_SHOWCASE_CHECKLIST.md)

## For contributors and testers

- [Build results and current validation evidence](BUILD_STATUS.md) · [Current release notes](docs/release/V1_11_RELEASE_NOTES.md)
- [Architecture and code placement](docs/ARCHITECTURE.md) · [Design system](docs/DESIGN_SYSTEM.md) · [Branch and PR rules](AGENTS.md)
- [Course design](COURSE_DESIGN.md) · [Dictionary architecture](docs/LEARNER_DICTIONARY.md) · [Writing engine](docs/resources/WRITING_ENGINE.md)
- [Learner testing checklist](docs/release/USER_TESTING.md) · [Manual accessibility checks](docs/MANUAL_ACCESSIBILITY.md)
- [Private beta diagnostics](docs/BETA_DIAGNOSTICS.md) · [Content review policy](docs/CONTENT_REVIEW_POLICY.md)
- [Earlier project overview, release history and technical details](docs/README_1_11_ARCHIVE.md)

For local development, install the pinned development tools with `npm ci`, then use `npm start`
for the web app. Run `npm run check:release` for the web release gate and
`gradle -p android assembleDebug lintDebug testDebugUnitTest` for Android.
See the architecture and repository instructions before changing learning or saved-data contracts.
