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
- Type is Vazirmatn at 15px/1.85 for body, display at `clamp(28px,4.2vw,54px)`; no letter-spacing on Persian text, tabular numerals for counts and quantities.

## Interaction

- Niche lift on hover: brass border warms, the card rises 2px, a long shadow lands.
- Quantity controls are brass glyphs inside a hairline capsule; the add button fills brass on hover.
- Focus is a brass ring at 3px offset; the caret and selection are brass.

## Layout

- Desktop: two-column hero, six-ring category row, four-up selected shelf, three-up catalog.
- Tablet: hero stacks, catalog and shelf fall to two columns.
- Phone: two-up catalog with smaller arches, brand and search restack, the panel takes the viewport width minus 6%.
