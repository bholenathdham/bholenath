BHOLENATH DHAM — SEO LANGUAGE SPLIT BUILD

OUTPUT STRUCTURE
  /                 Hindi (default; existing URL structure)
  /en/              English
  /bn/              Bengali

WHAT WAS GENERATED
  560 HTML source pages were split into 1,680 language-specific HTML pages.
  Shared assets (CSS, JS, images, fonts, audio, etc.) are stored once at the root.
  Each generated page has its own canonical URL and hi/en/bn hreflang links.
  Internal page links and the language selector navigate to the matching language URL.
  sitemap.xml contains 1,677 localized page URLs (excluding utility pages and 404).

DEPLOYMENT
  1. Make a full backup of the live website first.
  2. Upload the CONTENTS of this build directory to the website document root.
  3. Do not upload this directory as a nested folder; the index.html and assets must
     sit directly in the document root, with en/ and bn/ beside them.
  4. Ensure the server serves /en/... and /bn/... as static files and does not rewrite
     these paths back to the Hindi homepage.
  5. Submit https://bholenathdham.in/sitemap.xml in Google Search Console.
  6. Test representative URLs in all three languages, including nested Shiva Purana
     chapter pages, before considering deployment complete.

IMPORTANT
  This is a generated build, not a live deployment. Review page titles/descriptions,
  structured data, and representative internal links before publishing. The original
  source ZIP was not modified.

REBUILD
  python build.py /path/to/extracted/bholenath-main /path/to/output
  Requires Python 3 and: pip install beautifulsoup4 lxml
