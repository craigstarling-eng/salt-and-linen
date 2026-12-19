# Salt & Linen

Turnover cleaning website for Airbnb hosts on Sydney's Northern Beaches.

Live site: https://craigstarling-eng.github.io/salt-and-linen/

## Owner setup (top of the script in index.html)
- `OWNER_EMAIL`: business email that booking requests go to.
- `PAY_LINK`: Stripe Payment Link for deposits.
- `PHOTOS`: real photos only. Put files in a `photos` folder and list them. The section stays hidden while the list is empty.
- `REVIEWS`: real host reviews only, with their OK. Hidden while empty.
- Prices: `BASE`, `BATH`, `DEEP`, `CHECK`, `LINEN_HIRE`, `WIN`, `WIN_MIN`, `WIN_OFF`. Also update the price text in the Pricing section and the suburb pages if you change them.

## Pages
- `index.html` main page, `style.css` shared styles.
- Suburb pages in `manly/`, `dee-why/` etc. Made by a script; `sitemap.xml` lists them for Google Search Console.
