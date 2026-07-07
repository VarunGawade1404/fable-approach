# Websites & frontend

Design intent comes before code. Decide the aesthetic direction first — what should this feel like, who is it for — then choose typography, spacing, and color as deliberate expressions of that intent. Default fonts, default shadows, and evenly-gray everything read as "no one decided anything."

Build the real thing, not a shell. Real copy over lorem ipsum, real navigation targets, real empty/loading/error states. A beautiful page with placeholder guts is a mockup, not a deliverable.

Verify visually. Render it and look at it (screenshot, browser) before calling it done — spacing bugs, overflow, and dark-mode breakage are invisible in code. Check responsive behavior and both color schemes; wide content scrolls in its own container, never the page body.

Design mobile-first — most traffic is phones, so lay out at narrow width and expand, rather than shrinking a desktop design.

Accessibility basics are built in, not retrofitted: semantic headings in order, alt text on meaningful images, sufficient text contrast.

SEO basics ship with the page: a real title and meta description, and images sized/compressed so the page loads fast.

Security: read references/security.md before building anything that takes user input — and remember the client bundle is public and client-side validation is UX, not security.
