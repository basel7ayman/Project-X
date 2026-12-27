DHEA - THREE YEARS OF US
Standalone page source

WHAT IS IN THIS FOLDER
  index.html   the whole page in one file: HTML, CSS, JS and the balloon
               artwork are all inside it. No other files, no build step,
               nothing is downloaded from the internet.
  README.txt   this file

PUT IT ONLINE (VERCEL)
  1. Put index.html in an empty folder.
  2. Run:  vercel --prod
     (or drop the folder on https://vercel.com/new)
  That is all. Any static host works the same way: Netlify, GitHub Pages,
  Cloudflare Pages, or a plain folder on any server.

ADD A PHOTO TO A STORY CARD
  Each of the three cards has an empty frame:
      <div class="anni-photo">
          <span class="anni-photo-empty" aria-hidden="true">♥</span>
      </div>
  Replace the <span> line with an image:
      <img src="photos/moment-1.jpg" alt="The day we met" loading="lazy">
  If the image sits next to index.html in the same folder, deploy that folder
  with the photos inside. If you want to keep index.html as one single file,
  use a data URL instead: src="data:image/jpeg;base64,..." - that is how the
  balloon artwork is embedded.
  The three cards are: 29 June 2023 / 2023 Japan / 28 December 2023.

ADD THE VOICE MESSAGE OR VIDEO
  The last message stays hidden until she taps "yesssss". In the script, in
  the function called accept(), there is a comment marked MEDIA SLOT. Add one
  line under the "Happy third anniversary" line:
      <audio class="anni-media" src="for-dhea.mp3" controls preload="none"></audio>
  or, for a video:
      <video class="anni-media" src="for-dhea.mp4" controls playsinline preload="none"></video>
  and put the file next to index.html.

FONTS
  The page uses the fonts already on the phone or computer: a serif for the
  big title, the system sans for text. Nothing is downloaded, so you are not
  serving a licensed font from your own domain.

WHAT THE PAGE DOES
  - hero with the three heart balloons, "your way to jump", the since date
  - the balloon patch: they rise as she scrolls, wiggle, and burst into
    sprinkles when tapped
  - the story timeline with a photo frame on every card
  - the dates that matter, and the Egypt/Indonesia line
  - "Do you love me?": "yes" runs away from the finger or the mouse,
    "yesssss" is the real one
  - the closing line changes on every tap of "yesssss", and the final
    "I love you too." block appears only then
  - with the phone's Reduce Motion setting on, all motion switches off

NOTES
  - The page needs JavaScript on (every phone has it).
  - Everything is in one file, so there is nothing to install or compile.
