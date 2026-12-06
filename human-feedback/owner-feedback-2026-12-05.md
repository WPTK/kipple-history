# Owner feedback, 2026-12-05 (1.8.1)

Rulings are in [DECISIONS.md](../DECISIONS.md) (2026-12-05). His words:

**The problems.** Seven, met while reading on an iPhone in Safari in a normal browser tab, not the installed app:

- Opening Kipple did not show the newest articles without scrolling.
- The floating "N new articles" button was hard to tap, seemed to do nothing, covered articles and was nearly always there.
- Every open showed "A new version of Kipple is available" with a Reload button, which was false.
- There was no easy way from an article to the original page or the site.
- Deleting a feed was buried. On buried options in general: "we've got to think of something else" than huge menus.
- The feed text and web page switch always seemed to be on the wrong setting and did not adapt to the site.
- Some buttons kept a border after a tap that looked like a different shape: "research this and resolve".

**Release and process**

- Name: "I don't want to jump to 1.9.0 yet", so 1.8.1.
- Wide outside design research before decisions; questions before the work started, with a recommendation each; one managing session with other sessions nested under it; CI not to be run over and over.
- End point: all the way to a deployed release without stopping to ask.

**Answers to the questions**

- On tap-to-top: "let's just focus on it starting at the top and not so much on the tap to get to the top".
- The other answers (5 minutes away, a count in the title bar, quiet updates, a linked title, one feed menu, adapt then remember, builds in About, one pull request) are in the 2026-12-05 entry of [DECISIONS.md](../DECISIONS.md).

**During the release evening**

- Asked for a status twice.
- "Can you do any of this simultaneously or deploy more workers?" The merge was brought forward so main's CI ran beside the phone walk; the history update and the README and website pictures ran beside it too.
- Added three items to the plan: update the history repository, update the website with the latest version and any changed screenshots, and get screenshots or GIFs into the README.

**The README, same evening**

- On the two short clips in the README pull request (Kipple #980): "Those readme gifs suck ass, they're pointless. I want some scrolling, theme changing, playing with the starter feed, changing the font, cool stuff. Not deleting a feed, who gives a shit about that?" The clips were dropped; new ones (themes, fonts, layouts, scrolling, starter feeds) were still to be made.
- On the voice: "Also make the readme sound like a human wrote it, not AI. It doesn't have to be in my voice. Just a human voice". The text was rewritten.
- On the install section: "Yeah no .env mention or anything, just how to download and install it (like a normal human would, grabbing teh docker, etc etc)." The section was rewritten as one Docker command and the first-run steps, with no environment file or settings table.
- On editing: "Put it in Claude docs so I can edit it." The rewritten text went into an editable document for him.
- On the text he wrote himself: "Made my changes. Make sure nothing looks ungrammatical". Grammar was fixed and nothing was reworded; two lines that were wrong on the facts were changed with a note to him.
- On one bullet: `Do "No AI Features" and add "yeah, I know. I made it with AI. That doesn't mean I like AI enshittifying everything"`. It went in as written.
- On the second set of clips: "I meant using the starter feeds to show off the app. Not just a picture of the starter feeds." The clips were filmed again on the starter feeds' real articles.
