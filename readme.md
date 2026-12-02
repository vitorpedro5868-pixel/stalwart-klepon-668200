# FBZINX STORE

A one-page game catalog where every game costs R$ 5,00. Customers tap game
covers (or rows in the table) to select them, or pick a 1, 5, 10 or 13 game
combo, and finish the order on WhatsApp with a pre-filled message listing the
games and total.

## Editing

Open `index.html` in any text editor and look in the `<script>` block near the
bottom:

- `WHATSAPP`: the number that receives orders.
- `games`: name, size, rating and cover of each game. To use your own cover
  image, put it in a `capas/` folder and fill in `capa`, for example
  `capa:"capas/hollow-knight.jpg"`.

Save and refresh the browser to see changes.
