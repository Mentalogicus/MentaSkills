<!--
Template for documentation/specifications/design-system.md: how every screen looks, followed
whenever a screen is drawn or built. Replace every <placeholder>, keep only the rules the user
kept, and delete this comment.
-->
# Design system

How every screen of <App name> looks. Every screen drawn in the prototype and built in an app
follows this document; a change to it is a decision record.

## 1. The look

<The feeling in a few words, and the apps the user pointed at as examples, with what to take
from each.>

## 2. Named styles

<Where the list of named styles lives, and how the prototype and the apps share it.>

### 2.1 Colours

| Name | Light | Dark | Used for |
| --- | --- | --- | --- |
| <`color-primary`> | <#1F5FAD> | <#7FB2F0> | <Main buttons, links> |
| <`color-error`> | <#B3261E> | <#F2B8B5> | <Errors, negative amounts, delete> |

### 2.2 Typography

| Name | Font | Size | Weight | Used for |
| --- | --- | --- | --- | --- |
| <`text-title`> | <System font> | <28> | <Bold> | <Screen titles> |

### 2.3 Spacing and corners

| Name | Value | Used for |
| --- | --- | --- |
| <`spacing-medium`> | <16> | <Space between cards> |

## 3. Rules

<Only the rules kept, each as a short paragraph, for example:>

- **Named styles only.** Screens use the names above, never a raw colour or size.
- **The same names in the drawings and in the code.** <How a drawn piece is labelled.>
- **Light and dark mode**, <following the system setting>.
- **Readable text**: every text passes <WCAG AA, 4.5 to 1> against its background, in every
  mode.
- **Red only for problems**: errors, negative amounts and actions that delete; green for
  success.
- **Platform guidelines**: <Apple's Human Interface Guidelines on iOS, Material Design on
  Android…>. Each deliberate departure has a decision record.
- **The app remembers where the user was**: tabs, sub-screens and the place after a restart;
  each feature's specification says what its screens remember.
