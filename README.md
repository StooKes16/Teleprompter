TELEPROMPTER
A browser teleprompter for reading scripts to camera. Paste a script, set
your pace in words per minute, and it scrolls at exactly the speed needed
to finish on time.

No build step, no dependencies, no server. One HTML file.

FEATURES
- Pace set in words per minute, with a live run-time estimate
- Scroll speed calculated from actual rendered height, so the last word
  crosses the marker as the timer hits your target
- Reading band with fade in and fade out, so only a fixed amount of text
  is visible at once
- Adjustable preview, fade-out point, and text size
- Mirror mode for glass teleprompter rigs
- Keyboard control: space to pause, arrows to change pace mid-read,
  R to restart, Esc to edit
- Script and settings saved locally between visits
- Works offline once loaded


RUNNING IT LOCALLY
Open index.html in any browser. That is the whole install.

PRIVACY
Scripts are held in the browser only, in localStorage, and are never
transmitted. The single external request is to Google Fonts for two
typefaces. To remove that request entirely, delete the three <link> tags
in the <head>; the page falls back to system fonts.


EDITING
Two constants near the top of the script control the layout:

  READ    where the marker line sits, as a fraction of screen height
          (default 0.55)

  FADE    how many pixels each fade band spans (default 90)

Colours are CSS custom properties in the :root block.
