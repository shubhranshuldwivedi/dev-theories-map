# Developmental Theories: One Map

An interactive study guide that puts the major theories of human development on one lifespan map.

**Stage theories (on the timeline):** Erikson, Freud, Piaget, Kohlberg, Piaget's moral judgement, Hoffman (empathy), Bowlby, Mahler, Theory of Mind, Piaget and Smilansky (play types), Parten (social play), Marcia, Kegan.
**Process and context theories:** Gilligan, Turiel, Eisenberg, classical and psychoanalytic play theories, Ainsworth, Vygotsky (including play), Bronfenbrenner, Bandura, behaviourism (Watson and Skinner).

**Areas:** a filter shows one area at a time: psychosocial, cognitive, moral, play, attachment, or learning and context.

## What's in it
- **Age explorer:** a figure grows as you move the age slider. A growth strip, a list of milestones for the selected age, and a timeline show where each theory places that age.
- **Key concepts for every stage:** for example object permanence, the A-not-B error, conservation, the Heinz dilemma, the secure base and the rapprochement crisis. Each comes with its classic study and any caveats.
- **Concept finder:** a search across more than 200 concepts.
- **Diagrams:** how the theories connect, Bronfenbrenner's rings, Marcia's identity grid, and Vygotsky's zone of proximal development.
- **Limits and references.**

## Why it loads fast on GitHub Pages
- Everything is in one file, `index.html` (about 90 KB, or about 32 KB once GitHub compresses it). Opening it makes a single request.
- Its only outside request is for two Google Fonts (Playfair Display for headings, Inter for text). They load with `display=swap`, so text appears at once in a fallback font and switches over when the fonts arrive. Offline, it falls back to Georgia and the system font.
- It uses no libraries, trackers or analytics.
- Sections lower down the page render only when you scroll to them (`content-visibility`).
- The `.nojekyll` file tells GitHub Pages to skip its Jekyll build, so the site deploys faster.
- It works on phones, supports keyboard navigation, respects reduced-motion settings, and has a print style.

## Publish on GitHub Pages
1. Create a new repository on github.com, for example `dev-theories-map`. On a free GitHub account, Pages only works for **public** repositories.
2. Upload `index.html`, `README.md` and `.nojekyll`: click **Add file → Upload files**, then **Commit changes**. Windows hides files whose names start with a dot. If `.nojekyll` doesn't show up, use **Add file → Create new file**, name it `.nojekyll`, leave it empty, and commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to `main`, and folder to `/ (root)`. Click **Save**.
4. After about a minute, the site is live at `https://<your-username>.github.io/dev-theories-map/`. Share that link with your classmates.

To update the site, upload a new `index.html` to the same repository. Pages redeploys it automatically.

## Note
This guide is for education only. It is not a screening or assessment tool. Stage ages are approximate and vary between sources.
