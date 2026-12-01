# AI Disclosure

**Add the AI-transparency notices your site actually needs — and nothing more.**

AI Disclosure is a skill for coding agents (Claude Code and Codex) plus a small set of local tools. You install it into a website project and ask the agent to handle AI disclosure. The agent finds where AI-generated content appears, decides which items need a visible notice under the EU AI Act's transparency rules (Article 50, applicable since 2 August 2026), adds the notices to your own templates, and checks the rendered pages.

It exists because the usual answer — a site-wide "this site uses AI" banner — is both too much and not enough: it clutters every page while still missing the specific article, image or chatbot that needs a label.

> **Status: prototype — [0.1.0-alpha.3](https://github.com/Henrixbor/ai-disclosure/releases/tag/v0.1.0-alpha.3).** Rules have not been reviewed by a lawyer; output is engineering guidance, not legal certification. See [what it does not do](#what-it-does-not-do).

## What it decides

For each piece of content you describe — its kind, where it came from, and the context — the assessment returns one of five outcomes:

| Content | Typical outcome |
|---|---|
| AI-written news or public-interest article | **disclose** — label at the headline or start of the text |
| Same article, substantively reviewed by a named, responsible editor (for that exact version) | **exception_declared** — no label needed; an AI edit after review voids it |
| AI image, audio or video that could pass as real (deepfake) | **disclose** — label on the media itself; audio needs an audible notice |
| Clearly artistic, satirical or fictional deepfake | **disclose** — lighter, contextual notice |
| Chatbot users talk to directly | **disclose** — notice at session start, no consent popup |
| Human-written content, ordinary marketing text, AI-written source code | **no_publisher_label** |
| Facts missing (origin unknown, scope unclear) | **needs_review** — names the exact field to establish next |

Unknowns are never guessed: content of unknown origin is neither labelled "AI" nor waved through.

## How it works

```
your site ──▶ agent inspects content & publishing flow
                 │
                 ▼
          ai-disclosure.json   ← facts per item: kind, origin, scope, evidence
                 │
                 ▼
          assess.py            ← decides: disclose / exception / no label / needs review
                 │
                 ▼
          site.py build        ← renders notices into your HTML (static sites)
          or your templates    ← agent edits components / CMS hooks
                 │
                 ▼
          browser check + ai-disclosure-report.md
```

1. **Inventory.** The agent reads your content sources and rendered pages, and reuses any notices you already have.
2. **Record facts.** Each item gets a record in `ai-disclosure.json`: what it is, whether it is AI-generated, whether it is in scope, and the evidence. Unknown stays `unknown`.
3. **Assess.** `assess.py` applies the rules to those declared facts. It has no network access and no dependencies.
4. **Implement.** Notices go into your existing components and publishing hooks — per article or asset, not on every paragraph, and visible without a click.
5. **Verify.** The agent checks first view, deep links, mobile and accessibility in the real site, then writes down what was tested and what is still open.

### Example

```json
{
  "version": 1,
  "role": "publisher",
  "items": [
    { "id": "/news/budget", "revision": "v7", "kind": "text", "origin": "ai_generated",
      "applicable": true, "public_interest": true, "evidence": "CMS generation log #44" },
    { "id": "/img/mayor.png", "revision": "1", "kind": "image", "origin": "ai_generated",
      "applicable": true, "evidence": "Generated portrait" }
  ]
}
```

```sh
python3 skills/ai-disclosure/scripts/assess.py ai-disclosure.json
```

```json
{
  "counts": { "disclose": 1, "needs_review": 1 },
  "results": [
    { "id": "/news/budget", "status": "disclose",
      "presentation": "Label at publication headline/start; retain required visibility", "resolve": null },
    { "id": "/img/mayor.png", "status": "needs_review",
      "reason": "Assess resemblance and misleading authenticity in context", "resolve": "deepfake" }
  ]
}
```

Exit code `0` means every item has a decision, `1` means something needs review, `2` means the input is invalid. The full field reference is in [manifest.md](skills/ai-disclosure/references/manifest.md).

## Install

With Python 3.9+, from a clone of this repository:

```sh
python3 scripts/install.py --project /absolute/path/to/your-site
```

This copies the skill into the project for both Codex (`.agents/skills/`) and Claude Code (`.claude/skills/`); use `--agent codex` or `--agent claude` for one. It changes no global settings and publishes nothing. Commit the installed skill so your team has it.

Then, in a fresh agent session:

> Fix this site's AI disclosure requirements with the least intrusive appropriate notices. Use ai-disclosure and verify the result.

Or invoke it directly: `/ai-disclosure` in Claude Code, `$ai-disclosure` in Codex.

## What's included

| Part | What it does | Maturity |
|---|---|---|
| **Skill** (`skills/ai-disclosure/`) | Agent instructions and the rules reference, dated with official EU sources | Core |
| **Assessment** (`assess.py`) | Decides the outcome per item from declared facts | Core, tested |
| **Static-site publisher** (`site.py`) | Inventories HTML output, records facts, renders article/image/chat notices into a fresh build, and refuses to build while anything is stale or unresolved (`blocking` lists why) | Core, tested |
| **Node client** (`node.cjs`) | Renders notices inside a server-rendered or build pipeline | Development |
| **Media player** (`players.js`) | Local audio/video player that plays a spoken notice before deepfake audio | Experimental |
| **WordPress plugin** ([integrations/wordpress](integrations/wordpress/README.md)) | Publication gates and notices for posts and pages, with a PHP engine kept identical to the Python one | Experimental, tested on WordPress 7.1 / PHP 8.3 |
| **Next.js example** ([examples/nextjs](examples/nextjs/README.md)) | Static-export integration with notices in the generated HTML | Example |

An installed skill does not run on its own. To keep future content covered, wire `site.py record` (or the WordPress plugin) into the step where content is generated or published.

## What it does not do

- **It does not detect AI content.** It works from facts you or your CMS declare; it cannot verify them.
- **It is not legal advice or certification.** The rules follow the AI Act, the Commission's guidelines and the voluntary Code of Practice as of 10 September 2026; a lawyer has not reviewed them. See the [legal review package](docs/legal-review.md).
- **It covers publisher duties only.** If you build or provide an AI system, the machine-readable marking duties for providers are separate and not implemented.
- **It is not all website law.** Privacy, copyright, consumer protection and the rest of the AI Act need their own review.
- **Some surfaces are not supported yet**: canvas, external iframes, native apps and voice interfaces are reported as gaps rather than covered.

There is no hosted service, no API key, no model call and no visitor tracking.

## Development

```sh
python3 -m unittest discover -s tests -v   # Python tests
npm ci --ignore-scripts && npm run test:browser   # browser checks (Playwright)
```

CI runs the Python tests on Linux and macOS, checks the PHP and Python engines agree on every input combination, and runs browser checks against WordPress and the demo site. See [CONTRIBUTING.md](CONTRIBUTING.md).

To build a standalone skill archive: `python3 scripts/package_skill.py --output release/ai-disclosure.zip`.

Release planning: [RELEASE-PLAN.md](RELEASE-PLAN.md) · Distribution: [docs/distribution.md](docs/distribution.md) · Security: [SECURITY.md](SECURITY.md)

MIT licence. Linked legal sources keep their own terms.
