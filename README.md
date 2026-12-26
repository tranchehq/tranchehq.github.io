# Tranche website

The source of [tranchehq.github.io](https://tranchehq.github.io), the site for [Tranche](https://github.com/tranchehq/tranche). It's one static page: open `index.html`, or run `python3 -m http.server` here.

The font is Geist Mono, under the [SIL Open Font License](fonts/LICENSE).

The page only runs the one script whose hash is in its `Content-Security-Policy` tag. After changing the script, update the hash, or the browser won't run it. The browser's console shows the new one.
