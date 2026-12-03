# Accessibility

I want everyone preparing for GH-600 to be able to read and get around these notes, including people who use a
keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This
statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me
about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of
> conformance. The site has been checked against it by me, as described under [Latest Check](#-latest-check), not
> audited by a third party.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a clear focus outline. A **Skip to content**
  link comes first on every page. On small screens the navigation drawer moves focus inside when it opens and back to
  the menu button when it closes, and **Esc** closes both the drawer and search. Controls that are hidden, such as the
  closed drawer or the **Back to top** button before you scroll, can't take focus. Wide tables and diagrams that
  scroll sideways can take keyboard focus, so you can scroll them with the arrow keys, and so can code samples.
- **Search:** open it with **Ctrl+K** (**Cmd+K** on a Mac) or **/**. It uses a native dialog, the number of results is
  announced as you type, and the arrow keys move through the results while focus stays in the search box.
- **Screen readers:** each page declares its language and uses landmarks for the header, navigation, main content and
  footer. The sidebar, the breadcrumb, the **On this page** outline and the floating **Home** and **Back to top**
  buttons sit in labelled regions, the sidebar marks the page you're on, and icon-only buttons have text labels, also
  when the sidebar is folded to its icon rail. Headings follow in order without skipping levels.
- **Images and diagrams:** every image has alt text, or is marked as decorative. Each diagram sits in a figure with a
  caption that sums up what it shows, and a screen reader announces that caption as the diagram's name. If JavaScript
  is off, you see the diagram's text definition instead of an empty box.
- **Colour and contrast:** all text, including code highlighting, meets the WCAG AA contrast ratio of 4.5:1 in both the
  light and dark themes. Links in running text are underlined, and callouts carry an icon and a title as well as a
  colour, so colour is never the only signal. The site follows your operating system's light or dark setting until you
  choose one with the switcher in the bottom-left corner.
- **Motion:** if your device asks for reduced motion, animations and smooth scrolling are turned off, and the drifting
  background text isn't drawn at all.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page
  scrolling sideways. The sidebar folds to an icon rail and then to a drawer, and **On this page** folds into a card
  under the page title.
- **Print:** printing drops the navigation, the floating buttons and the background, and keeps boxes, tables and
  diagrams from splitting across pages.

## 🔍 Latest Check

**December 3, 2026.** I checked all ten pages (the home page and the nine note pages) with
[axe-core](https://github.com/dequelabs/axe-core) 4.14.1 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and
axe's best-practice rules, in both themes, at desktop width (1,280 pixels) and at 320 pixels. Each page was loaded fresh
with the theme already saved, and scanned only once every diagram had been drawn. I also ran it with search open and
showing results, with the navigation drawer open, with the sidebar folded to its icon rail, with **On this page** opened
as a card, at 1,440 pixels where the outline sits beside the text, and with **Home** and **Back to top** showing.

Axe can't measure every text, so I measured the rest myself: the step numbers, the tooltips on the floating buttons,
the labels inside all 30 diagrams, the gradient heading on the home page at widths from 320 to 1,600 pixels, the search
placeholder, and every text colour over the faint background clouds at their strongest. By hand, I also checked the
order and visibility of keyboard focus, including tabbing backwards from the top of a page and in search, that nothing
hidden can take focus, that every scrolling table and diagram can be reached by keyboard, reflow at 320 pixels, and the
markup of tables, diagrams, images and headings.

The first pass found these WCAG failures:

- **Contrast (1.4.3):** some code highlighting in both themes, the sidebar's group labels, the search status,
  placeholder and highlighted matches, and, in the light theme, the coloured labels under each page title, the numbers
  in numbered steps and a few coloured words in the footer and the home page disclaimer
- **Use of colour (1.4.1):** links in running text stood out by colour alone
- **Keyboard (2.1.1):** tables and diagrams that scroll sideways on a phone couldn't take keyboard focus
- **Name, role and value (4.1.2):** each search result put a link inside a list option
- **Label in name (2.5.3):** the search close button showed "Esc" but was named "Close search"
- **Focus visible (2.4.7):** the search box had no focus indicator
- **Reflow (1.4.10):** long file names on code samples ran out of their box at 320 pixels and covered the first line of
  code at wider sizes

All of them were fixed, along with axe's best-practice findings (footer headings that skipped a level, empty table
corner cells, the floating buttons sitting outside any landmark) and a few things found by hand, such as focus outlines
clipped by the sidebar's edge. A re-check of the same pages, themes, widths and states found no violations, and every
measured text now reaches at least 4.5:1, or 3:1 for large text.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop
and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology,
treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated, measured or done by keyboard. Nobody has
  yet worked through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the
  next manual check.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name from its caption, plus the explanation in
  the text around it, but it may not be able to follow the diagram's structure box by box.
- **Wide tables and diagrams scroll sideways** on narrow screens rather than shrinking the text. You can scroll them
  with the keyboard, but it can still be awkward with a screen magnifier.
- **The background has faint, slowly drifting clouds and text.** They sit behind the content at a few percent opacity
  and every text colour was checked against the worst case, but if they distract you, turning on your device's
  reduced-motion setting stops them moving.
- **English only.** The notes follow the English version of the exam and GitHub's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please
[open an issue](https://github.com/marcogrimaldi29/gh-600-study-notes/issues/new?template=ISSUE_TEMPLATE.md), mark it
as a **Site bug**, and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub,
send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with
**"Accessibility: GH-600 Study Notes"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content
suggestions. I maintain the site on my own, so fixes are best effort, as the
[contributing guide](https://github.com/marcogrimaldi29/gh-600-study-notes/blob/main/.github/CONTRIBUTING.md) explains.
If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 3, 2026.*
