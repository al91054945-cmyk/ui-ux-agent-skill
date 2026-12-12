UI Design Guidelines
A set of practical rules for designing and reviewing user interfaces, grouped by topic. Each rule says what to do, what to avoid, and why.

How to Use
Designing: start with sections 1–2 (task, scenario, navigation), then use the sections for the specific screen elements.
Reviewing a mockup: go through the audit checklist below and cite the rule that each problem violates.
Feedback format: what is wrong → which rule it breaks → how to fix it.
Apply the principle behind each rule, not a particular implementation.
Contents
Principles and Methodology
Navigation and Information Architecture
Layout, Grid, and Visual Hierarchy
Controls
Forms, Input, and Validation
States, Feedback, and Errors
Search, Filters, Tables, Lists, and Data
UI Copy and Typography
Icons, Graphics, Color, and Aesthetics
Modals, Popups, and Notifications
Mobile, Responsive, and Tactile Interfaces
Workflows: Sign-In, Purchases, Communication, Settings
Physical and Screenless Interfaces
Tools, Process, and Presentation
Accessibility
Quick Audit Checklist
 Principles and Methodology. Start from the task and context, not from the screen.
 Navigation and Information Architecture. A menu answers “where am I?” and “where can I go?”.
 Layout, Grid, and Visual Hierarchy. Visual hierarchy mirrors semantic hierarchy.
 Controls. A control should look like what it is and be recognizable at a glance.
 Forms, Input, and Validation. Ask only what is necessary, and only when it is needed.
 States, Feedback, and Errors. Every action gets immediate feedback.
 Search, Filters, Tables, Lists, and Data. A table is the main tool for comparison.
 UI Copy and Typography. Interface text is short and concrete.
 Icons, Graphics, Color, and Aesthetics. An icon complements a label; it does not replace it.
 Modals, Popups, and Notifications. A modal blocks work; use it only when the flow cannot continue without an answer.
 Mobile, Responsive, and Tactile Interfaces. Design for the thumb.
 Workflows: Sign-In, Purchases, Communication, Settings. Do not sign people out without reason.
 Physical and Screenless Interfaces. Physical devices obey the same laws.
 Tools, Process, and Presentation. Master tools so they do not get in the way of thinking.
 Accessibility. Accessibility is for everyone.
1. Principles and Methodology
Task and Scenario
Start by understanding the task and the domain, not the screen: find out who the user is, what they want to achieve, and in what context. A UI designer is not a “Figma operator”; the job is to understand the subject and propose a solution that actually works.
Solve the interface on two levels: first the scenario (the sequence of steps, what the person does and in what order), then the spatial solution of each step (how the screen is laid out). The scenario drives navigation, not the other way round.
Design the “last mile”: take the scenario to the user's real outcome, not just to the formal completion of a function, and think about what happens after the button is pressed.
Use the “For example” method: discuss and test solutions on concrete real data and examples, not on abstract blocks and lorem ipsum.
Clarity Without Training
A good interface works without training or “magic words”. If you have to explain, instruct, or hide information behind a question-mark icon, redesign the interface instead of adding instructions; nobody reads them anyway.
Look at the interface with a newcomer's eyes: forget how it works and check whether it is clear what this is, what can be done here, and what will happen. Non-designers notice a bad interface immediately, even when they cannot articulate why.
Keep the interface closed on itself: every state must make clear how to get out of it and how to get into it. Check that everything can be undone, that the current state is visible, and that it is clear how to change it.
Prefer verbs and direct commands to abstractions: “Send” and “Delete” are clearer than noun-named sections and unlabeled icons.
Modes, Stability, and Predictability
Avoid modes: the same action should always produce the same result. If a mode is unavoidable, make it temporary (active only while a key or gesture is held), clearly visible, and easy to turn off; game modes and airplane modes must show exactly what they switched off.
Keep the interface stable: elements do not jump, run away from the cursor, or change place and meaning on update. The familiar position of a command has value; breaking it for the sake of a redesign is bad.
Correctness beats formal consistency: do not copy a bad solution for the sake of uniformity, and do not force different things to look the same. Consistency matters when it helps people transfer experience.
Allow actions that look “meaningless” to a programmer but are natural to a person instead of blocking them; the interface should not argue with the user.
Turning on and off is part of the interface too: a device or program should be ready to work immediately, without extra startup steps, waiting, or confirmations.
AI and the Interface
AI does not cancel the graphical interface: direct manipulation, visible state, and predictable commands remain faster and more reliable than chatting with a bot. AI works as an accelerator and assistant, not as a replacement for a clear interface.
Designer's Approach
If an interface is bad, the problem is not a lack of ideas but a lack of work on details: finish every decision, check edge cases, and cut the unnecessary.
Humanity: the interface should behave like a polite, attentive assistant. It does not interrupt, does not ask unnecessary questions, remembers context, and does not punish mistakes.
Natural mapping: the placement, direction, and movement of controls should mirror what they control (faucet handles, arrows, dials).
Specific Techniques
Do not hide behind “research” instead of common sense: general studies do not replace thinking about the specific task. Whatever the business depends on (the key button, form conversion), measure on your own data.
When reviewing any interface, check it against these basics: simplify the presentation to what the task needs, remove everything that is identical and equidistant, and judge the logic separately from the visual finish.
2. Navigation and Information Architecture
Menus and Sections
A menu answers “where am I?” and “where can I go?”: the current item has its own state (not a link to itself), and the set of items is the same on every page. A menu item has three states: normal, current, and current section while on a nested page.
Do not multiply levels, cascading menus, and extra “account areas”: a function should live where the need arises, not in a separate section you have to go to on purpose.
Structure catalogs and category trees around how users search, not around the company's internal classification; the classification in a designer's head need not match the user's.
On mobile, the menu must stay complete: do not cut navigation, recompose it.
Links
Make the meaningful part of the text the link — the name of the destination, not “here”, “more”, or “read on”. The user should know where a link leads before clicking.
A link must look clickable (color, underline). Keep the underline neat and not colliding with descenders; use a dashed underline only for in-place actions (no navigation). Style links that trigger on hover differently from ordinary links.
Do not link to the page the person is already on, and do not mix navigation with commands: a navigational “Next” button must not quietly perform an action (payment, sending).
Links in quotation marks: the quotes stay outside the link, and the link covers the text inside.
Step-by-Step Interfaces
A step-by-step wizard only seems simple: split into steps only when the steps are truly independent; otherwise show everything on one screen and let people combine freely. Always allow going back without losing data.
Sites and Pages
The home page immediately says what the site is and what you can do here; the most wanted things are in plain sight, with no intermediate entry pages or splash screens.
Long pages are acceptable and often better than splitting: people scroll. Provide landmarks (headings, anchors, a table of contents) and do not break scrolling.
Do not turn a site into a set of unrelated “pretty” blocks: beautiful but senseless navigation is worse than modest and clear navigation.
Design schedules, catalogs, and classifieds around the user's question (“what do I need today?”): highlight the relevant instead of showing everything alike.
Specific Techniques
URLs: serve the page for any letter case and use readable Latin addresses; non-Latin domains in advertising are awkward to type.
Password recovery: send a link to a password-change page and activate a new password only on first use; sites should recognize a returning user.
Show what exists as a plain list of links instead of playing a guessing game. Redundant paths (by department and alphabetically) are useful; show ranges right in the links rather than in tooltips over tiny numbers; give groups meaningful names instead of numbers.
Do not force a choice when the person has no reason to choose (“for everyone or just me”). App permissions (location, notifications) default to “no” and are switched on by the person in settings, not begged for.
Keep what is related by scenario close: put the archive of job postings right at the point of creating a posting (to republish), not in a separate subsection.
A problem message suggests the next action: “fuel is running low — here are the nearest stations”, not an indifferent statement of fact.
Rare corners of a scenario need not be designed: handling a few hard cases manually is easier than complicating the interface for everyone.
Edit content in WYSIWYG fashion unless there are convincing reasons against; but a non-specialist still cannot lay out complex print-style content.
Typical site mistakes in reviews: unstyled links, a guessing game instead of an explicit list, important things hidden in sliders and tooltips, and company-internal logic instead of the visitor's. The cure is explicit structure and clear links.
3. Layout, Grid, and Visual Hierarchy
Hierarchy and Emphasis
Visual hierarchy mirrors semantic hierarchy: the main thing is larger, higher-contrast, and earlier. Do not “mark secondary as secondary” — simply do not emphasize it. Emphasize what differs, not what repeats.
Data entered by the user and service labels should look different, so it is clear what the person filled in and what the interface supplied.
Alignment, Grid, and Spacing
Align elements to shared lines and a modular grid, but allow for optics: icons and round shapes need compensation. As a general rule, align by visual center of mass.
Padding inside an element is smaller than spacing outside it: button padding is smaller than the gap between groups, and the gap within a group is smaller than between groups.
Place the key button where the eye finishes moving through the form, and always in the same place, following the platform convention (right on macOS, “OK, Cancel” order on Windows).
Grouping and Density
Group by proximity, not by frames and panels: empty space is the ideal separator. Increase density by removing noise, not data.
Specific Techniques
The dropdown arrow sits on the right and does not flip when the list opens.
Labels above fields are easier to adapt between mobile and desktop designs.
Layout should follow the order of use and the logic of relationships: the main thing along the reading path, related things next to each other. Do not rely on mythical “eye trajectories”.
4. Controls
Buttons
A button must be recognizable (depth, border or fill, sufficient size) and labeled with an action verb that is clear without context. If the result of a press is not instantly visible, confirm it with artificial feedback, like the lit button in an elevator.
Do not silently disable a button: a disabled button is barely visible, does not explain what is wrong, and wastes a convenient spot. Better to let people press it and show what is blocking; if you do disable it, explain why nearby.
Do not put “Cancel” or “Reset” in an ordinary form, since it gets pressed by accident; “Stop” and “Cancel” are different commands. Never tell people to press a button that is not on the screen.
Buttons whose meaning changes depending on the situation (refresh/stop in the same spot) are dangerous: people press from memory and get the opposite.
A column of identical row-action buttons in a table turns into noise: show the action for the selected or hovered row, or replace it with a link on the object itself.
A “Save” button in settings is often a bad sign: settings should apply immediately, and drafts should be saved automatically.
Checkboxes, Radio Buttons, and Switches
A checkbox is an independent yes/no; its label is a statement that becomes true when checked. The whole label is clickable; avoid links inside labels. Checkboxes in one row are always independent.
Radio buttons choose one of several visible options. Labels are parallel in form and continue the group heading. Large option buttons with labels inside beat tiny aiming dots.
A switch is syntactically equal to a checkbox but means an immediate action, not part of a form. The “on” state must be unambiguous, not guessed from color.
A segmented control and tabs are different things: tabs are visually tied to the area whose content they switch; if the choice changes a setting rather than a view, use radio buttons.
Lists, Wheels, and Sliders
A dropdown saves space but hides options. Do not write hints like “Select an item” inside it — people expect a value there. With few options, show them as radio buttons or a segmented control.
A wheel picker, slider, and combo box are logically equivalent to a radio group or a text field and follow the same labeling rules. A wheel suits tactile interfaces; a slider suits cases where the relative amount matters more than the exact value.
Do not use an accordion for long lists of sections: it is impossible to remember what is open. Carousels and auto-scrolling galleries hide content and annoy people.
Cursor, Click, Hover, and Drag
Hover is only a hint, never the only way: nothing valuable should appear or trigger only on hover (touch screens have no hover). Do not hide elements until hover. The hover highlight area must match the clickable area.
Fitts's law: frequent targets are large and close; a popup menu has no gap from its button; targets at screen edges benefit from infinite width. Tiny aiming dots detached from their labels are a mistake.
Dragging gives continuous feedback, has an enlarged drop area, can be cancelled with Escape, and should not be modal.
Selection underlies commands on objects: the selection anchor, Shift-extend, and bulk row selection must behave predictably and be covered by undo.
The hand cursor and double-click are crutches of old interfaces: anything clickable should look clickable on its own; do not require a double-click where a single click is expected.
The mouse wheel should scroll, not zoom a map or change field values without clear intent.
Keyboard and Physical Controls
Design key and physical button layout by frequency and danger of actions: dangerous ones are separate and stiffer, leave a free zone for the grip, and label functions on the device itself.
Specific Techniques
Apparent simplicity has a price: if a product looks simpler than it is, people are disappointed during the trial. Present complexity honestly, but package it well.
The absence of an admin panel or other service screens should be the default decision: every service screen is a cost.
Protect against accidental presses of dangerous commands with spacing, undo, and effort, not with one more popup.
5. Forms, Input, and Validation
Form Content and Structure
Ask only what is necessary, and when it is needed; every field is justified by the scenario. Do not ask for a name if you will not address the person by name; a dump of questions in one form is an anti-pattern.
Visual grouping of fields reflects the logical structure of the form; a search field is not part of the form fields; do not put form elements below the main button.
A field label is always visible: do not replace it with a placeholder or an icon. Label position (above or beside) barely affects completion speed — choose by layout and align to the first line of the field.
A field must look like a field (inset, border); a bare rectangle does not read as one. Keep buttons and fields in one row the same height.
Errors and Validation
Show an error when the person has finished the field (left it) or pressed Submit, but validate the correction immediately while typing (asymmetric validation). The message appears next to the field and says how to fix it.
A skipped required field is not an error but incompleteness: highlight it gently and do not scold in advance. Mark optional fields when they are the minority.
Accept data in any reasonable format and normalize it yourself: spaces, brackets, hyphens, keyboard layout, stray characters. Masks and prohibitions annoy people.
Dates, Times, Addresses, Phones, and Passwords
Date and time selection: allow both typing and picking from a calendar, show the day of week and relative dates, and fit the real scenario (nearest days, working hours).
Address and phone: one smart field beats a set of fields; detect the phone's country from the number instead of making people pick from a list; ask for names and addresses the way people write them.
Passwords: let people reveal what they type instead of retyping it, do not demand complex rules without need, offer recovery by link, and do not steal focus or move the field under the cursor.
6. States, Feedback, and Errors
Feedback
Every action gets immediate feedback. If there is no result right away, show that the command was accepted (double feedback: in the control and in the result). Respond to touch first; response matters more than animation beauty.
Waiting: short — no indicator, medium — a spinner, long — a progress bar with an honest estimate. One spinner per screen, not ten; a skeleton beats emptiness. Do not slow the interface down “for solidity”.
Undo and Errors
Instead of “Are you sure?” confirmations, offer undo: an honest undo of both the document and the interface state. Make dangerous actions reversible.
An error message says what happened and what to do, in human language; no meaningless codes and no blaming the user.
When the computer is busy, show it on screen — emptiness and stillness read as a freeze.
Animation and Sound
Animation explains change: where an object came from and where it went. Springy and long animations that get in the way are harmful. Sound should be meaningful, distinguishable, and mutable; unsolicited device beeps irritate.
Review Checks
Every process in the interface needs visible states — start, progress, completion, error — and a clear exit from each.
7. Search, Filters, Tables, Lists, and Data
Tables
A table is the main tool for comparison: denormalize data for reading (what a database forbids, a table allows), repeat values when it eases reading, and put in a cell whatever conveys the message.
Table layout: remove rules and fills and separate with whitespace; right-align numbers or align by digit place, use tabular (monospaced) figures; pack the header densely; show row hierarchy with indents and weight.
Design tournament, sports, and pricing tables around the reader's question (who played whom, what will I pay): highlight the link between rows and columns and avoid cryptic legends.
Complex tables on mobile cannot be split mechanically: preserve comparison, pin the key column, and pack secondary parameters.
Pagination of large tables and lists is worse than scrolling with lazy loading and search; keep position and selected items.
Charts, Diagrams, and Infographics
Choose a chart by its message: dynamics — a line, comparison — bars or a table; a pie chart is almost always worse than a table. Do not distort scale or time; label data directly on the chart instead of in a legend.
An infographic must answer a question and reveal a pattern, not decorate; superfluous decorative elements and 3D hinder comparison.
Maps
A map is appropriate only when geographic position matters. Marker clustering (a “circle with a number”) hides information — solve performance with engineering, not by degrading design.
Search and Filters
Search is a separate element with expected behavior: keep the entered query after searching, match partial words and typos, do not make search modal, and do not move its position without reason.
Filters and sorting show what is selected, allow exclusion (“everything except…”), combine, and reset easily; do not disable the search button until fields are filled.
Lists
A list is a basic way to organize an interface: multiple selection in a list must be visible (checkboxes) and not lose the selection on scroll; pack long lists of people and services by alphabet or group with quick jumping.
Specific Techniques
Do not add a “double-check what you entered” screen — people skim past it; show data so that an error is visible as they go. Saved-for-later items make a handy “shelf” instead of mandatory registration.
Review Checks
Check data presentation with the question “what does the reader want to compare?” and build the table or chart for that comparison.
8. UI Copy and Typography
Wording
Interface text is short and concrete: remove stop words (officialese, filler, “please”, “hereby”), write in the user's terms, and call the same thing the same name.
Element labels follow syntax: buttons are imperative verbs, checkboxes are statements, radio buttons are parallel options continuing the heading; a label is self-contained.
Do not barge in on users with your own noise: promos, surveys, and “did you know?” interrupt work; informativeness matters more than politeness.
Avoid an aggressive imperative in navigation and hints: a verb has three levels of aggression, and an interface needs the calmest. Labels like “push/pull” are unnecessary when the handle's shape suggests the action.
Typography and Numbers
Follow typography: correct quotation marks, dashes, non-breaking spaces between number and unit, the multiplication sign, a real minus; write units properly (“m²”); keep initials with thin spaces.
Truncate text with an ellipsis by meaning and show it in full on request; do not cut names in the middle when the beginning matters.
Numbers: round to the needed precision, use digit grouping, do not overload with extra symbols, and remember that round numbers are perceived differently.
Review Checks
Check interface text for concreteness and absence of kitsch and empty words; text styling must not hide poverty of content.
9. Icons, Graphics, Color, and Aesthetics
Icons
An icon complements a label rather than replacing it unless its meaning is universal. Draw icons in one system and align them optically; simple shapes (do not make stars chubby, a plain person glyph) read better than detailed ones.
Color and Contrast
Color encodes familiar meaning (green is good, red is dangerous) and is never the only carrier of information. Do not fade what matters: disabled and secondary items must remain readable.
Aesthetics
Interface aesthetics is evenness, tidiness, and unity of style: shadows, rounding, glass, and effects must not hinder recognizability of elements. Skeuomorphism and flatness are tools, not goals.
Review Checks
Graphics serve meaning: symbols for an international audience must be understandable without a caption, and expressive means must not manipulate perception.
10. Modals, Popups, and Notifications
Modality
A modal blocks work — use it only when the flow cannot continue without an answer. Modality is often chosen because it is easy to build, not because it helps. Dialogs need clear verb buttons and should not ask more than necessary (“Save draft?”).
Toasts, banners, and notifications must not cover the interface or interrupt work; ask for notification permission at the moment its value is obvious; “Update later or later” is not a choice.
Review Checks
Check every popup for necessity: can you do without interrupting the work?
11. Mobile, Responsive, and Tactile Interfaces
Mobile
Design for the thumb: large targets, the important within thumb reach, gestures as accelerators and never the only way; draw the keyboard in mockups since it takes half the screen.
Mobile and desktop versions should be recognizable in each other; responsive design preserves functionality instead of cutting it.
Scrolling
Scrolling must not jump because of changes outside the viewport; loading history keeps the position; the scrollbar shows both position and volume; paging through content on public displays is a poor substitute for showing everything.
Review Checks
Tactile and household indicators (clocks, timers, displays) should allow direct manipulation and unambiguous reading.
12. Workflows: Sign-In, Purchases, Communication, Settings
Sign-In and Registration
Do not sign people out without reason and do not lock sign-in after three errors without a way to recover; delay registration until it is needed; phone or link sign-in should account for security without sacrificing convenience.
Purchases
Cart and order: make it clear an item was added, change quantity in place, and show the total and delivery right away; “Add to cart” must not be ambiguous; pay-on-delivery and pay-now are equal options; do not hide prices and timing.
Configurators (pizza, windows, tickets) show all options on one screen and allow free combination; false dependencies between fields are not allowed.
Email, Notifications, Settings, and Onboarding
Email and messaging interfaces: incoming and outgoing in one conversation thread; sorting is transparent and reversible.
Settings: sensible defaults, apply immediately, make clear who it affects (“for everyone or just me”); do not offer “turn off if you don't need it”.
Onboarding does not replace a clear interface: teach in context and do not drop a person into content without warning.
Review Checks
Check purchase and connection flows through the eyes of someone who does not know the interface language: every step should be clear without translation.
13. Physical and Screenless Interfaces
Devices
Physical devices obey the same laws: natural mapping, instant distinguishable feedback (checkout scanners beep with different voices), labels right on the object, and a minimum of steps (separate “power” and “start” are needless duplication).
14. Tools, Process, and Presentation
Tools
Master your tools so they do not get in the way of thinking: auto layout, components, plugins, and shortcuts in Figma are for speed, and a design system is for consistency and speed, not for its own sake.
Presenting and Handoff
Present design linearly, by scenario; do not describe mockups in words and do not draw “impossible” states; hand over all states and edge cases to development.
Design is creating an explanation: show solutions on real data and justify them by the user's task.
15. Accessibility
Accessibility
Accessibility is for everyone: good basics (contrast, target size, labels, keyboard support) help everybody, not only people with disabilities.
