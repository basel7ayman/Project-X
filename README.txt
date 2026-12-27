DHEA - THREE YEARS OF US
========================

A romantic, responsive anniversary gift website for Dhea. It is a static
website with no build step, package installation, or external dependencies.

FILES
-----
  index.html       The complete website: HTML, CSS, and JavaScript.
  images/          The seven numbered memories plus the cover image.
  README.txt       This guide.

IMAGES
------
The website uses these local images throughout the timeline and gallery:

  images/1.jpeg through images/7.jpeg
  images/cover.jpeg

Keep the images folder beside index.html when copying or deploying the site.

IMPORTANT DATES
---------------
  28 June 2023       The day we met
  28 December 2023   The day we became us / anniversary
  20 August 2024     Dhea's graduation
  October 2024       Japan

FEATURES
--------
  - A cover page that locks scrolling until the opening button is clicked.
  - A soft upward cover transition with a balloon-pop sound effect.
  - Responsive layouts for phones, tablets, laptops, and large screens.
  - Romantic colors, hearts, kisses, floating emojis, sparks, gifts, and
    animated decorations.
  - Clickable balloons that pop with sound, fly upward like helium balloons,
    and return after five seconds.
  - A date-ordered love story timeline and photo gallery.
  - A romantic Egypt/Indonesia message about staying close across distance.
  - A playful fake Yes button that dodges attempts to click it.
  - After five seconds of trying, a small dramatic romantic scene appears.
  - The fake Yes button disappears when the scene closes, then the real
    "yesssss" button is revealed only when it scrolls into view.
  - Every tap of the final button replaces the previous romantic quote with a
    new quote written for Dhea.
  - Kiss balloons appear at the end of the page.
  - A final love message appears after accepting.
  - Scroll progress, dramatic reveal animations, and a back-to-top control.
  - Reduced-motion support for visitors who prefer fewer animations.

DEPLOYMENT
----------
This is a static site. Upload the entire folder, including the images folder,
to GitHub Pages, Vercel, Netlify, Cloudflare Pages, or any ordinary web server.

For GitHub Pages, create a repository, upload index.html and the images folder,
then enable Pages from the repository's Settings > Pages section. Select the
main branch and root folder. GitHub will show the published Pages URL.

VOICE MESSAGE OR VIDEO
----------------------
The final message contains a MEDIA SLOT in the accept() function inside
index.html. Add an audio or video element there if you want to include a
personal message:

  <audio class="anni-media" src="for-dhea.mp3" controls preload="none"></audio>

or:

  <video class="anni-media" src="for-dhea.mp4" controls playsinline preload="none"></video>

Place the media file beside index.html before deploying.

NOTES
-----
  - JavaScript must be enabled; it is enabled by default on modern phones and
    browsers.
  - Keep the relative paths unchanged so the images load correctly.
  - No fonts, frameworks, libraries, or content are downloaded from the web.
  - Audio starts after user interaction because of browser autoplay rules.
