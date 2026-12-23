# cotzojay.com

This repository only redirects cotzojay.com (and www.cotzojay.com) to https://rompich.com, keeping the
path: https://cotzojay.com/historia.html opens https://rompich.com/historia.html.

GitHub Pages serves it with the custom domain in `CNAME` and HTTPS enforced. `index.html` and `404.html`
redirect with JavaScript (`location.replace`), with a meta refresh to the home page as a fallback for
browsers without JavaScript.
