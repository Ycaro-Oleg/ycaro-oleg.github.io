# YCR Mind, second design pass

## What changed

The first pass overemphasized giant typography and used an illustrative Larper slider. The owner's feedback replaces that direction: compact typography, a layered portfolio composition, stronger motion and real product/campaign material.

The home title is capped at 64px, project headings at 36px and the footer name at 40px. Article, archive and topic titles are reduced as well. The original dark/yellow YCR Mind brand remains; the Larper showcase uses its own green identity.

The main interaction is an actual project showcase: switch between two captures of larpr.dev, enlarge the images, view the Larry launch film, browse campaign artwork and filter other projects. There are no simulated generations or model calls on the blog.

## Material

- Two browser captures of the public larpr.dev experience, including its intensity and per-network previews. These are public-site captures, not screenshots of an authenticated editor.
- User-owned Larper campaign assets: "This is Larry", "You did the work", "Same fact, five energies" and "Division of labor".
- The original Larry launch video, optimized to 640×800, seven seconds, muted, about 725KB. Artwork is served as optimized WebP.
- The existing portrait and original project content.

The references were located in the user's Larper marketing materials and Claude artifact library. Private artifact URLs are not published.

## Motion

A layered hero responds to fine-pointer movement and native scroll. Picture reveals open with a mask, text enters vertically and article rows enter horizontally. Tabs transition their contents; project filtering uses native view transitions when supported. Images open in a native dialog, with focus restoration and Escape support. Campaign artwork uses native horizontal scrolling with buttons and keyboard navigation.

Video playback follows visibility, pauses off screen, respects manual pause and does not autoplay under reduced motion or data-saving. Reduced motion also removes pointer/scroll travel and page transitions. Content stays visible if scripts fail. No scroll hijacking or custom cursor is introduced.

## Authoring

Hugo, Markdown, bilingual shortcodes, existing URLs, archive search and the GitHub Pages workflow are retained. Adding a post still needs only a Markdown page bundle.

## Review

Taste Skill's motion and accessibility guidance informed the pass. The previous "name as a monument" sheet is intentionally superseded by the owner's explicit request for smaller names and richer product presentation. The standalone Taste browser inspector is not used; rendered checks use the available in-app browser.

Validation covers production Hugo 0.145.0 output, JavaScript syntax, existing routes and internal files; desktop, tablet and phone layout; media dialogs, keyboard tabs, project filters, campaign navigation, language/theme persistence and video behavior.

Visual critique: the original hierarchy and fake-demo concerns are addressed with modest heading sizes and source material. The remaining limitation is that product captures show the public experience; future authenticated editor captures can be dropped into the same viewer. No customer statistics, usage claims or endorsements were added.

Intentional source-lint exceptions: shadows on the two suspended hero image layers and the real native image dialog. These are recorded inline, rather than removed from the composition. They distinguish floating layers from the page surface; ordinary cards have no shadows.

## Content and light-theme refinement

Founder wording replaces co-founder in both languages. Larper's implementation details are removed from its project summary, résumé, public README and origin post; the post keeps the product journey and infrastructure lessons. The GolfVille reference includes the Fortaleza context and the phrasing is softened.

Omarchy Tetris now explicitly describes its top-ten downloads at the Omarchy Quattro launch and the community praise supplied by the owner. All public project cards are native GitHub links across their whole area. The private Larper project links to its public product.

The résumé is a secondary hero action. RSS remains available for existing subscribers and autodiscovery, while the visible footer/archive links are removed. Language controls use compact rounded buttons and local inline Brazil/US flags.

Light colors: #f6f7f9 ground, #edf0f3 surfaces, #232d38 graphite text, #556371 secondary text, #e7bd45 muted gold and #176b46 Larper actions. Product/campaign images retain their original brand colors.

## Third pass: Globetrot leads, Larper in its current identity

Owner direction (December 2026): Globetrot becomes the primary case and Larper stays as a second, distinct card. The Larry mascot is retired — the launch film, poster, campaign artwork, mascot mark and the previous UI captures are removed.

The main case reuses the tabbed product viewer with two fresh public captures of globetrot.com.br (landing and map) and links to both the product and its public repository. Globetrot keeps its own brand colors: neutral dark viewer chrome with the product's red-orange as the action color.

Larper moves to a dedicated card that borrows the product's current lighthouse identity: deep green-black ground, white and mint headline, one capture of the current larpr.dev landing. Copy follows the live product — LinkedIn and X today, other networks on the way. The card stays dark in both themes, like the other product material.

The hero desk shows Globetrot on the screen layer and the new Larper landing as the floating art layer. No usage claims or statistics were added; captures show public pages only. Legacy first-pass selectors in app.css remain unused and untouched.
