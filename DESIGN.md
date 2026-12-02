# Design — آینه (Mirror)

A mirror-work store: the shop floor is a dark petrol room where every product sits in a lit niche. The page borrows the Persian mirror-and-tile interior — brass hairlines, an eight-point girih star, arched frames — and refuses the flat white beauty-card grid of the category that preceded it.

## Ground

- Petrol `#071c1a` page, `#0b2724` raised surfaces, `#0e2f2b` product plates.
- Brass `#d8ad5a` is the only accent: rules, price, focus rings, quantity marks, the wordmark frame. Brass hairlines are 1px and never heavier than 1px except the announcement band.
- Ink `#eef4f0`, secondary ink `#9db8af`; secondary text is always tinted from the ground, never neutral grey.

## Form

- Eight-point star tile drawn as authored SVG geometry, used once behind the hero and masked out before it becomes wallpaper.
- Arched product photography (`border-radius: 104px 104px 8px 8px`), mirrored in the hero and detail panel — the niche is the recurring shape.
- Symmetry: centred category ring, paired hero columns, centred footer.
- Type is **Samim** (SIL OFL, self-hosted) at 15.5px/1.92 for body and at `clamp(28px,4.2vw,54px)` for display: a bookish Persian face with generous counters that holds up against brass hairlines. No letter-spacing on Persian text; tabular numerals for counts and quantities.
- The product detail is a niche showcase, not a two-column spec panel: the photograph takes the full width in an arch, the sentence sits centred beneath it, specifications become outlined capsules, and the quantity control closes the composition at full width.

## Interaction

- Niche lift on hover: brass border warms, the card rises 2px, a long shadow lands.
- Quantity controls are brass glyphs inside a hairline capsule; the add button fills brass on hover.
- Focus is a brass ring at 3px offset; the caret and selection are brass.

## Composition

The page is built as a shrine, not a shop front:

- **Masthead** — the wordmark sits dead centre, the search on its left, the actions on its right; the nav runs centred beneath it. Nothing is left-aligned.
- **Shrine hero** — a single tall arch holds the photograph, and the title, sentence and action sit centred beneath it under the star-masked ceiling. It refuses the two-column hero every category template ships.
- **Gallery wall** — the catalog is two columns of tall arched plates, each even card dropped 64px so the wall reads as hung, not stacked. Card copy is centred.
- **Selected shelf** — a centred band with its heading above the four plates, not a rail beside them.

## Responsive

- Below 1040px the masthead folds to two rows, the wall loses its stagger, and the shelf falls to two.
- On phones the wall becomes one column of large arches, the brand and search restack, and the panel takes the viewport width minus 6%.

## Mobile chrome

Below 760px a brass-ruled purchase bar pins to the bottom of the viewport with the live item count and a single "مشاهدهٔ سبد" action. It retires while the cart dialog is open so the dialog is never crowded.

## Motion

No element moves under the pointer: hover warms the border, lifts the shadow, and scales the photograph 2.5% inside its frame, so no control ever chases the cursor.
## Surfaces

Every overlay is a centred shrine, 520px wide, and the composition inside is stacked rather than columnar:

- **Product detail** — the gallery is a horizontal snap strip of arched frames (all five dye photographs keep their arch), the sentence and specifications sit centred, and the add control spans the width beneath.
- **Cart** — one column: headed list, then the bordered summary directly below it, every action (checkout, continue, clear) a full-width button inside the summary.
- **Checkout** — a single centred column with centred labels and centred input text.
- **Favourites** — an arched 56px thumbnail beside the title.

