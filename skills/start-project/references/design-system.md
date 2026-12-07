# Design

What the design step asks: first the look, then the design rules. One question at a time, in plain words, with the wording below as a starting point. Each rule is offered with its recommendation; the user keeps or drops each. Kept rules go into `design-system.md`; dropped ones are left out without comment.

These are the things developers rarely think of before the first screen, and the ones that make an app feel careless when they are missing.

## The look

| Topic | Question |
| --- | --- |
| Feeling | "Which apps or websites do you like the look of, and what word describes the feeling you want: calm, playful, serious, bold?" Real apps are the easiest way for a non-designer to say what they want. |
| Main colour | "Do you have a brand colour, or a favourite one?" Note it down; wait until light/dark mode and readable text are settled below before building and showing the full colour list. |
| Font | Recommend the system font of each platform (San Francisco on Apple, Roboto on Android, the system font stack on the web): free, fast and native-looking. A custom font only for a reason the user gives. |

The logo and the app icon are left for later, as a feature of their own.

## Design rules

### Named styles

Recommendation: keep.

> "Should every colour, size, spacing and font come from one shared list of named styles? For example, `color-primary = dark blue` and `spacing-large = 24 pixels`. Screens would use the names, never the raw values, so changing the blue in one place changes it on every screen, and a dark mode is just a second list." (Developers call these design tokens.)

If kept, pick where the list lives once the platforms and prototype tool are settled in step 5 (a CSS file, the Tailwind theme, Swift or Kotlin constants, Figma variables) and fill it into `design-system.md`; do not ask the user to choose file formats.

### The same names in the drawings and in the code

Recommendation: keep.

> "When a screen is drawn, should each piece carry the name it will have in the code? For example, a button drawn in the prototype is labelled 'Button, primary', and the developer builds exactly the component called `PrimaryButton`. Nobody has to guess which drawing matches which piece of code."

### Light and dark mode

Recommendation: both, following the system setting.

> "Should the app have a light and a dark look (dark mode), following the phone's or computer's setting? With named styles, a dark mode is simply a second list of colours. Adding it on day one is cheap; adding it after 50 screens means checking every one of them."

Choices: light only, dark only, both following the system, both with a switch in the app's settings.

### Readable text

Recommendation: keep, at level AA.

> "Should every text be easy to read for everyone, including people with weaker eyesight or a phone in the sun? The usual measure is the contrast between the text and its background: light grey on white fails, dark grey on white passes. The standard minimum is 4.5 to 1 for normal text (WCAG level AA, the accessibility guidelines most laws refer to), checked in every mode."

Choices: AA (4.5 to 1), AAA (7 to 1, stricter), no rule. If kept, check the colour list against it before showing it.

### Red only for problems

Recommendation: keep.

> "In the interface (buttons, labels, alerts), should red be kept for problems only: errors, negative amounts and buttons that delete? If red also decorates a heading or normal button, users stop noticing it when it matters, and cannot tell an error from normal text. The same goes for green, kept for success. (The app's own content — photos, charts, artwork — can still use any colour.)"

Ask it whichever the platform; on iOS, say that Apple's guidelines also reserve red for errors and destructive actions.

### Each platform's official guidelines

Recommendation: follow them. Ask once per platform chosen.

> "Should the app follow its platform's official design guidelines: Apple's Human Interface Guidelines for iOS and macOS, Google's Material Design for Android, the usual conventions on the web? They decide where the back button goes, how lists and menus behave, what red means, and how big a tap target must be (44 points on iOS). Users already know these habits from every other app, so following them makes yours feel natural, and on iOS it also avoids App Store review problems. Your own style (colours, fonts, logo) sits on top."

If kept, every deliberate departure from the guidelines gets a decision record with its reason.

### The app remembers where the user was

Recommendation: keep.

> "Should the app remember where the user was? When they switch tabs and come back, go into a sub-screen and return, or close the app and reopen it, they land where they left off instead of on a reset screen. On iOS and Android this is called state restoration, and on the web it means keeping the place in the page's address so Back and refresh work."

If kept, each feature's specification says what its screens remember.

## Colour list

Once the look and all design rules are settled, build the full list of colours from the user's main colour (both light and dark mode if kept, checked against the readable-text contrast rule if kept) and show it as a table of names and values for approval before writing `design-system.md`.
