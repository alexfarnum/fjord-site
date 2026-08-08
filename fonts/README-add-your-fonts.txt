PUT YOUR FONT FILES IN THIS FOLDER
===================================

The stylesheet expects these 8 files (woff2 + woff for each family).
Download them from Squarespace (Design > Custom CSS > Manage Custom Files)
or use your original font files, and name them exactly:

  ExitFjord-Regular.woff2
  ExitFjord-Regular.woff
  Exit-Regular.woff2
  Exit-Regular.woff
  TAYFlapjack.woff2
  TAYFlapjack.woff
  SaansRegular.woff2
  SaansRegular.woff

Font roles on the site:
  h1  -> ExitFjord-Regular   (also the FJORD wordmark)
  h2  -> Exit-Regular
  h3/h4 -> TAYFlapjack
  body / paragraphs -> SaansRegular

If you only have .woff2 (not .woff), that's fine for all modern browsers —
just delete the matching .woff line from css/style.css, or leave it; the
browser will simply use the woff2.
