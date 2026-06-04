# GSX Framework — Rulebook & Language Specification

> **Revision:** 2026-Q2  
> **Status:** Authoritative 
> All compiler contributors, runtime authors, and framework integrators must conform to every rule in this document. Deviations require a formal RFC reviewed by the core maintainers.

---

## Severity Reference

| Tag | Meaning | Build outcome |
|-----|---------|---------------|
| `[FATAL]` | Compiler aborts immediately on first occurrence | Build fails |
| `[ERROR]` | All errors collected, then build fails | Build fails |
| `[WARN]` | Diagnostic emitted; build succeeds | Build continues |
| `[STYLE]` | Auto-corrected by `gsx fmt` | Build continues |

---

## Feature Opt-in Model

Only two capabilities are **mandatory** and always compiled:

1. **GSX transpilation** — `.gsx` → pure Go byte-stream writers.
2. **Scoped `<style>` blocks** — the dual-CSS architecture (Pillar 5).

Every other capability is a **module** declared in `gsx.json` under `modules`.
Two — `csp` and `csrf` — are **on by default** (request hardening costs nothing
until a request is served); the rest are **off by default**:

| Module key | Feature | Default | Rules |
|------------|---------|---------|-------|
| `atomic_css` | Atomic/utility CSS engine | off | R5.3 |
| `md` | Markdown pre-rendering (content → runtime map) | off | R10.1 |
| `ssg` | Static-site generation from Markdown frontmatter | off | R10.1 / R10.2 |
| `images` | Image pipeline (WebP/AVIF + LQIP) | off | R8.1 |
| `svg` | SVG → type-safe Go icons | off | R8.2 |
| `fonts` | `@font-face` preload extraction | off | R8.3 |
| `i18n` | Compile-time translation tables | off | R9.1 |
| `csp` | CSP nonce + hardening headers | **on** | R7.5 / R9.2 |
| `csrf` | CSRF protection | **on** | R7.6 / R9.3 |
| `uploads` | 10 MB upload guard | off | R8.5 |

`gsx init` prompts for each module (`csp`/`csrf` default yes, the rest no) and
`config.Default()` / a missing `gsx.json` enable `csp`+`csrf`. A module can be
enabled or disabled at any time by editing `gsx.json` and rebuilding — disabled
modules allocate nothing and emit no code. A rule tagged "module `X`" applies
only when module `X` is enabled.

The framework intentionally ships **no observability/tracing layer**; add your
own `net/http` middleware around `routes.Handler` if you need it.

---

## Part 1 — Compiler Architecture

### Pillar 1 — The Rendering Lifecycle Interface

Routes are defined purely by explicit Go method-sets that resolve layout dependencies, execution context, and state mapping. This natively dictates SSR vs. SSG boundaries at compile time.

**R1.1 — Method-set binding `[FATAL]`**  
Every route file (`page.gsx`) must expose its lifecycle through a concrete Go struct. The compiler recognises exactly five lifecycle method signatures:

```
Load(r *http.Request) (DataType, error)
Action(r *http.Request) gsx.Command
Render(r *http.Request, d DataType, errs map[string]string) gsx.Node
Error(r *http.Request, err error) gsx.Node
Prerender() []gsx.StaticPage
```

Any additional exported methods on the page struct are a `[FATAL]` Zone-2 violation.

**R1.2 — SSR / SSG boundary resolution `[FATAL]`**  
- Route implementing `Prerender()` → classified **SSG** at every returned path.
- Route implementing only `Load()` + `Render()` → classified **SSR**.
- A route implementing both `Prerender()` and `Action()` is `[FATAL]` — SSG routes do not accept mutations.

**R1.3 — Layout inheritance `[ERROR]`**  
Layout scoping follows directory proximity. The compiler resolves the layout chain once per route at build time. Runtime layout resolution is forbidden.

**R1.4 — Concurrent data loading `[STYLE]`**  
When both `layout.Load` and `page.Load` are present, the compiler generates concurrent goroutine dispatch via `errgroup.WithContext`. Sequential loading is `[WARN]`-flagged as a performance regression.

**R1.5 — State isolation `[FATAL]`**  
Page structs must be stateless. The compiler scans the struct body via `go/ast` and rejects any persistent state fields with a `[FATAL]` diagnostic.

---

### Pillar 2 — AOT Byte-Stream Minification

HTML templates are aggressively parsed, stripped of whitespace, and minified during compilation into hardcoded Go byte slice constants (`[]byte`). The runtime server executes zero string parsing, allocation, or reflection during a render loop; it streams bytes straight from cache via an `io.Writer`.

**R2.1 — Zero runtime templating `[FATAL]`**  
Generated `*.gsx.go` files must not import `text/template`, `html/template`, or use `fmt.Sprintf` for HTML construction. The compiler emits only `io.WriteString` and direct `[]byte` writes.

**R2.2 — Minified byte constant emission `[STYLE]`**  
Static HTML segments are coalesced into the smallest possible `io.WriteString` calls. Adjacent static writes are fused. Dynamic expression writes remain individual calls decorated with CAOE wrappers.

**R2.3 — Zero-allocation hot path `[ERROR]`**  
The render loop must produce zero heap allocations per request for the pure-SSR case (no `Suspense`, no streaming). Intermediate `strings.Builder` or `bytes.Buffer` accumulation within a single non-streaming render is `[ERROR]`.

**R2.4 — `[]byte` constant promotion `[STYLE]`**  
Static HTML chunks exceeding 64 bytes are promoted to package-level `var` byte slices to enable read-only memory placement.

**R2.5 — Whitespace stripping `[STYLE]`**  
The compiler strips all non-significant whitespace from the HTML token stream. Significant whitespace inside `<pre>`, `<code>`, `<textarea>`, `<script>`, `<style>` is preserved verbatim. Stripping within these elements is `[FATAL]`.

**R2.6 — No reflection at runtime `[FATAL]`**  
The `reflect` package must not appear in any file under `app/routes/` or `app/ui/`.

---

### Pillar 3 — Remote Module Distribution

**R3.1 — Module boundary `[FATAL]`**  
The framework is split into exactly two artefacts:
1. **CLI Compiler** (`github.com/gsx/cmd/gsx`) — installed via `go install`, never imported.
2. **Runtime Library** (`github.com/gsx/pkg/gsx`) — imported via standard `go.mod`/`go get`.

Importing compiler internals (`internal/compiler`, `internal/ast`, `internal/csscope`) from user application code is `[FATAL]`.

**R3.2 — Semantic versioning `[ERROR]`**  
Breaking changes to exported types, function signatures, or interface definitions require a major version bump (`v2/`, `v3/`).

**R3.3 — Zero framework runtime dependencies `[ERROR]`**  
The runtime library (`pkg/gsx`) must not import any third-party package. It depends solely on the Go standard library. Third-party dependencies (tdewolff, goldmark, yaml) are build-time compiler-only dependencies.

---

### Pillar 4 — The LSP Proxy Engine

**R4.1 — Source map fidelity `[ERROR]`**  
Every `.gsx` file corresponds to a co-located `.gsx.go` file. The line/column offset table maintained by `gsxlsp` must map every character in `.gsx` to the generated `.gsx.go` with sub-character precision.

**R4.2 — Proxy transparency `[ERROR]`**  
The `gsxlsp` proxy must forward all non-GSX-specific LSP requests to the underlying `gopls` instance unmodified. Filtering or suppressing `gopls` diagnostics without explicit user configuration is `[ERROR]`.

**R4.3 — In-memory-only transpilation `[FATAL]`**  
The LSP transpilation pass operates entirely in memory. It must not write to disk, must not invoke `os.Exec`, and must not introduce file-system side effects.

**R4.4 — Incremental re-parse `[STYLE]`**  
The LSP proxy re-parses only the changed token range on each keystroke.

---

### Pillar 5 — The Dual-CSS Architecture

**R5.1 — Single CSS method `[FATAL]`**  
There is exactly one way to write component-scoped CSS: a `<style>` block placed as a **direct sibling** of the HTML root element inside `return (…)`. No other custom-CSS mechanism (inline `style=` string concatenation, external per-component imports, `const *CSS` hashed class names) is permitted. Violations are `[FATAL]`.

**R5.2 — Style-sibling placement `[FATAL]`**  
- The `<style>` block must be the **final sibling** in the `return (…)` block, immediately after the closing tag of the HTML root.
- Any `<style>` element nested inside an HTML element is `[FATAL]`.
- More than one `<style>` sibling per component is `[FATAL]`.

**R5.3 — Atomic passthrough `[STYLE]`**  
Utility class strings (Tailwind, UnoCSS, etc.) in `class="…"` attributes are emitted verbatim as Go string constants. The scoped-CSS pipeline never modifies them.

**R5.4 — Fingerprint determinism `[ERROR]`**  
The 6-hex-character fingerprint is derived exclusively from `FNV-1a(filepath:structName)`. Any randomness source in fingerprint generation is `[ERROR]`.

**R5.5 — CSS bundle write discipline `[STYLE]`**  
- `gsx watch` → `public/css/components.css` (non-hashed, overwritten)
- `gsx build` → `public/css/app-[sha256-8].css` (minified, content-addressed)

**R5.6 — Selector scoping precision `[FATAL]`**  
The attribute selector must be injected **before** any pseudo-class:
```
.btn:hover       → .btn[data-gsx-HASH]:hover    ✓
.btn:hover       → .btn:hover[data-gsx-HASH]    ✗ FATAL
```

**R5.7 — Keyframe isolation `[ERROR]`**  
All `@keyframes`, `scroll-timeline-name`, and `view-timeline-name` values declared inside a component's `<style>` block must be suffixed with `-HASH`. All referencing `animation-name`, `animation`, and `*-timeline-name` properties must be updated to match.

**R5.8 — CSS Color preservation `[FATAL]`**  
`oklch()`, `oklab()`, `color-mix()`, and relative color syntax must pass through the minification pipeline unmodified. Forced conversion to legacy `rgb()` or hex is `[FATAL]`.

**R5.9 — Native CSS nesting `[STYLE]`**  
The `&` nesting selector is expanded by the compiler into flat rules before scoping. No browser-side nesting support is assumed.

---

## Part 2 — Directory Zones

### Zone 1 — `app/ui/` (Unified Receiver Component Layer)

**Allowed declarations (only these):**

| Declaration | Rules |
|-------------|-------|
| `type Name struct { … }` | Any name. All named fields must be exported (PascalCase). |
| `func (c Name) Render() gsx.Node` | Value receiver. No parameters. Mandatory. |
| `<style>` block in `return (…)` | Optional. Direct sibling of HTML root. |

**Forbidden `[FATAL]`:**
- `var` declarations — no mutable global state
- Standalone functions — all logic through `Render()` method only
- Pointer receivers (`*Name`) — value receivers only
- Unexported struct fields — all props are public
- Any method other than `Render` on the component struct
- `<style>` nested inside an HTML element (must be a sibling — R5.2)

### Zone 2 — `app/routes/` (Strict Lifecycle Layer)

Three filenames are recognised. Every other `.gsx` file is **silently ignored** by the router.

**`page.gsx`** — struct `Page`, optional `PageData`:

| Method | Signature |
|--------|-----------|
| `Load` | `func (Page) Load(r *http.Request) (PageData, error)` |
| `Action` | `func (Page) Action(r *http.Request) gsx.Command` |
| `Render` | `func (Page) Render(r *http.Request, d PageData, errs map[string]string) gsx.Node` |
| `Error` | `func (Page) Error(r *http.Request, err error) gsx.Node` |
| `Prerender` | `func (Page) Prerender() []gsx.StaticPage` |

**`layout.gsx`** — struct `Layout`, optional `LayoutData`:

| Method | Signature |
|--------|-----------|
| `Middleware` | `func (Layout) Middleware(next http.Handler) http.Handler` |
| `Load` | `func (Layout) Load(r *http.Request) (LayoutData, error)` |
| `Render` | `func (Layout) Render(r *http.Request, data any, children gsx.Node) gsx.Node` |
| `Error` | `func (Layout) Error(r *http.Request, err error) gsx.Node` |

**`error.gsx`** — struct `ErrorBoundary`:

| Method | Signature |
|--------|-----------|
| `Render` | `func (ErrorBoundary) Render(r *http.Request, err error) gsx.Node` |

**Forbidden in any `routes/` file `[FATAL]`:**
- Free-standing functions
- `var` declarations
- `const` declarations (CSS constants belong in `ui/`)
- Unknown method names
- Unknown type names

### Fixed struct names

The compiler generates a type alias mapping the path-derived name to the canonical short name:

```go
// app/routes/blog/[slug]/page.gsx with type Page struct{}
// compiler generates: type BlogSlugPage = Page
```

Users always write `Page`, `Layout`, or `ErrorBoundary`. Path-derived names appear in router output and the manifest only.

---

## Part 3 — Language Syntax Specification

### File Structure

A `.gsx` file is a standard Go source file. The hybrid tokenizer activates only inside `return (…)` blocks where the template DSL is embedded.

```
[package declaration]
[import block]
[type declarations — component struct]
[Render() method with return block]
```

### Component Topology

**Struct definition:**

```
type [Name] struct {
    [ExportedField] [Type]    // PascalCase → JSX attribute
    Children        gsx.Node  // slotted content
    Rest            gsx.Attrs // pass-through HTML attributes
}
```

**Render method:**

```go
func (c ComponentName) Render() gsx.Node { … }
```

**Return block** — exactly two direct children:

```go
return (
    <root-element>…</root-element>  // one HTML root (required)
    <style>…</style>                // optional, always last
)
```

### Markup Rules — WHATWG HTML Living Standard

**Element syntax:**

```go
<div class="container">            // standard HTML — lowercase
<ui.Button Label="Save" />         // component — qualified PascalCase
<input type="text" name="q" />     // self-closing — space + />
```

**Text interpolation:**

```go
<p>{ user.Name }</p>
<a href={routes.Manifest.BlogBySlug(slug)}>Read more</a>
```

CAOE context assignment (compile time):

| Location | Emitted call |
|----------|-------------|
| Child text node | `html.EscapeString(val)` |
| Generic attribute value | `html.EscapeString(val)` |
| `href=`, `src=`, `action=` | `gsx.SanitizeURL(val)` |
| Inside `<gsx.Script>` | `encoding/json.Marshal(val)` |
| `gsx.Raw(val)` | No escaping — explicit opt-out |

**Attribute binding:**

| Pattern | First char | Destination |
|---------|-----------|-------------|
| `Label="Save"` | Uppercase | Struct field |
| `Label={expr}` | Uppercase | Struct field |
| `Disabled` | Uppercase, no value | `true` boolean |
| `class="btn"` | Lowercase | `Rest["class"]` |
| `hx-get="/api"` | Lowercase | `Rest["hx-get"]` |
| `@click="fn()"` | `@` | `Rest["@click"]` |
| `{c.Rest...}` | Spread | via `gsx.RenderRest` |

**GSX comments:**

```go
{/* stripped at compile time — zero bytes in output */}
```

**Control flow — statements in `{ }` are `[FATAL]`:**

```go
{ gsx.If(cond, trueNode, falseNode) }
{ gsx.Show(cond, node) }
{ gsx.Range(items, func(i int, item T) gsx.Node { return (…) }) }
```

**Deprecated HTML elements `[FATAL]`:**  
`<font>` `<center>` `<marquee>` `<frame>` `<frameset>` `<big>` `<strike>` `<tt>` `<blink>` `<applet>` `<keygen>` `<isindex>` `<listing>` `<xmp>` `<plaintext>` `<basefont>` `<nobr>` `<noembed>` `<noframes>` `<rb>` `<rtc>` `<spacer>` `<acronym>` `<dir>`

**Deprecated attributes `[FATAL]`:**  
`align=` `bgcolor=` `cellpadding=` `cellspacing=` `valign=` `nowrap=` (table cells) `border=` (`<table>`, `<img>`) `color=` (`<hr>`) `language=` (`<script>`) and all others listed in the WHATWG obsolete features specification.

**Modern semantic elements — first-class support:**  
`<dialog>` `<search>` `<template>` `<slot>` `<details>` `<summary>` `<picture>` `<source>` `<track>` `<meter>` `<progress>` `<output>` `<time>` `<mark>` `<figure>` `<figcaption>` `<article>` `<aside>` `<header>` `<footer>` `<main>` `<nav>` `<section>` `<hgroup>` `<address>`

**WAI-ARIA 1.3 `[WARN]`:**  
The compiler validates `role=` values against the normative taxonomy. `aria-hidden="true"` on natively focusable elements emits a `[WARN]` diagnostic.

---

### CSS Scoping Syntax — W3C CSS Snapshot 2026

#### `<style>` block placement

```go
return (
    <div class="card">…</div>   ← HTML root
    <style>                      ← style sibling (never nested inside div)
        .card { background: white; border-radius: 0.5rem; }
    </style>
)
```

#### Fingerprinting

```
FNV-1a("app/ui/badge.gsx:Badge") & 0xFFFFFF → "a3b9c2"
HTML attribute: data-gsx-a3b9c2
CSS selector:   [data-gsx-a3b9c2]
```

Every `ElementNode` in the HTML scope receives `data-gsx-HASH`. `ComponentNode` roots receive it once — their internals are not mutated.

#### Selector scoping

```css
.badge           → .badge[data-gsx-a3b9c2]
.badge:hover     → .badge[data-gsx-a3b9c2]:hover
.badge::before   → .badge[data-gsx-a3b9c2]::before
.a .b            → .a[data-gsx-a3b9c2] .b[data-gsx-a3b9c2]
.a > .b          → .a[data-gsx-a3b9c2] > .b[data-gsx-a3b9c2]
.a, .b           → .a[data-gsx-a3b9c2], .b[data-gsx-a3b9c2]
```

#### CSS Selectors Level 4 & 5

Functional pseudos — fingerprint after the closing `)`:

```css
:is(.a, .b)        → :is(.a, .b)[data-gsx-a3b9c2]
:where(.input)     → :where(.input)[data-gsx-a3b9c2]
.card:has(.badge)  → .card[data-gsx-a3b9c2]:has(.badge)
.item:not(.off)    → .item[data-gsx-a3b9c2]:not(.off)
```

#### `:global()` escape hatch

```css
.tooltip { background: black; }          /* scoped */
:global(.tippy-box) { font-size: 0.75rem; } /* unscoped */
:global(.dark) .card { background: oklch(0.15 0 0); } /* unscoped ancestor */
```

#### CSS Nesting Module 1 (`&`)

The compiler expands `&` into flat rules **before** scoping is applied:

```css
/* Authored */
.card {
    background: white;
    & .title   { font-weight: 700; }
    &:hover    { box-shadow: 0 4px 20px rgb(0 0 0 / 0.08); }
    @media (prefers-color-scheme: dark) {
        background: oklch(0.15 0 0);
    }
}

/* After nesting expansion + scoping */
.card[data-gsx-a3b9c2] { background: white; }
.card[data-gsx-a3b9c2] .title[data-gsx-a3b9c2] { font-weight: 700; }
.card[data-gsx-a3b9c2]:hover { box-shadow: 0 4px 20px rgb(0 0 0 / 0.08); }
@media (prefers-color-scheme: dark) {
    .card[data-gsx-a3b9c2] { background: oklch(0.15 0 0); }
}
```

#### CSS Color Level 4 & 5 — preservation guarantee

These functions pass through the pipeline unmodified — never converted:

```css
color:       oklch(0.55 0.2 250);
background:  oklab(0.95 -0.01 -0.05);
border:      color-mix(in oklch, var(--brand) 60%, transparent);
--accent:    oklch(from var(--primary) l c calc(h + 30));
```

#### `@keyframes` isolation

```css
/* Source */
@keyframes slideUp { from { opacity: 0; } to { opacity: 1; } }
.toast { animation: slideUp 0.25s ease-out; }

/* After scoping */
@keyframes slideUp-a3b9c2 { from { opacity: 0; } to { opacity: 1; } }
.toast[data-gsx-a3b9c2] { animation: slideUp-a3b9c2 0.25s ease-out; }
```

Same applies to `scroll-timeline-name` and `view-timeline-name`.

#### Generated output

| Mode | File | Properties |
|------|------|-----------|
| `gsx watch` | `public/css/components.css` | Overwritten, non-hashed |
| `gsx build` | `public/css/app-[sha256-8].css` | Minified, content-addressed |

### Grammar (EBNF-style)

```ebnf
gsx-file       = package-decl import-block* type-decl* render-method* ;
render-method  = "func" "(" receiver ")" "Render" "()" "gsx.Node"
                 "{" "return" "(" html-root style-block? ")" "}" ;
html-root      = element ;
style-block    = "<style>" css-text "</style>" ;

element        = "<" tag-name attribute* ">" children "</" tag-name ">"
               | "<" tag-name attribute* "/>" ;
children       = (element | text-node | interpolation | gsx-comment)* ;
interpolation  = "{" go-expression "}" ;
gsx-comment    = "{/*" .* "*/}" ;

tag-name       = lowercase-name | qualified-name ;
attribute      = pascal-attr | rest-attr | spread-attr | bool-attr ;
pascal-attr    = PascalName ("=" attr-value)? ;
rest-attr      = lowercase-name "=" attr-value ;
bool-attr      = PascalName ;
spread-attr    = "{" identifier "...}" ;
attr-value     = '"' string '"' | "{" go-expression "}" ;

go-expression  = (* valid Go expression — statements are FATAL *) ;
css-text       = (* raw CSS; parsed by tdewolff CSS parser *) ;
```

### Error message format

```
[SEVERITY] file:line:col: message
  context line
  ^^^^^^^^ indicator
  hint: suggested fix
```

Example:

```
FATAL app/ui/card.gsx:22:5: <style> must be a sibling of the HTML root, not nested
  <div><style>.card { color: red; }</style></div>
       ^^^^^^^
  hint: move <style> outside of <div>, after its closing tag
```

---

## Part 4 — Routing Rules

**R6.1 — Directory-based routing `[FATAL]`**  
URL patterns are derived from the directory path under `app/routes/`. The file inside is always `page.gsx`, `layout.gsx`, or `error.gsx`. Any other `.gsx` filename is ignored.

**R6.2 — Dynamic segments `[FATAL]`**  
Bracket notation `[slug]` in directory names → `{slug}` in URL patterns (Go 1.22+ `net/http`).

**R6.3 — PathValue validation `[FATAL]`**  
Every `r.PathValue("name")` in a `Load()` method must match a `{name}` segment in the route's URL pattern. Mismatches are `[FATAL]` at compile time.

**R6.4 — Layout scoping `[ERROR]`**  
Layouts inherit by proximity: each route uses the closest `layout.gsx` found walking up toward `app/routes/`. `gsx routes` makes this inheritance explicit before code generation.

**R6.5 — SPA content negotiation `[STYLE]`**  
Partial HTML (layout bypassed) is returned only for request headers explicitly listed in `gsx.json` under `spa_headers`. The router never auto-detects SPA frameworks.

**R6.6 — Execution order `[FATAL]`**  
The generated handler strictly follows:

1. `layout.Middleware(next)` — at registration time
2. `page.Action(r)` — non-GET/HEAD only
3. `layout.Load(r)` + `page.Load(r)` — concurrent via `errgroup`, page error takes precedence
4. Nearest `error.gsx` — if either Load fails
5. `page.Render(r, data, errs)` — produces the page node
6. `layout.Render(r, layoutData, pageNode)` — wraps with the document

**R6.7 — Route manifest `[STYLE]`**  
The compiler generates `app/routes/gsx_manifest.go` after scanning all routes. Application code must use `routes.Manifest.*` instead of hard-coded path strings.

---

## Part 5 — Web Standards Compliance

### R7.1 — WHATWG HTML Living Standard `[FATAL]`

Removed/deprecated elements and deprecated attributes produce fatal build errors (see Part 3 element and attribute lists).

### R7.2 — WAI-ARIA 1.3 `[WARN]`

Invalid `role=` values and `aria-hidden="true"` on focusable elements produce `[WARN]` diagnostics.

### R7.3 — CSS Selectors Level 4 & 5 `[FATAL]`

`:is()`, `:where()`, `:has()`, `:not()` must scope correctly (see Part 3 selector table). Incorrect argument corruption is `[FATAL]`.

### R7.4 — CSS Color Level 4 & 5 `[FATAL]`

`oklch()`, `oklab()`, `color-mix()`, and relative color syntax must pass through the minifier unchanged (R5.8).

### R7.5 — CSP Level 3 `[ERROR]` — module `csp` (**on by default**)

The `csp` module is enabled by default. When enabled, the generated router wraps the handler with `gsx.CSPMiddleware` (built on `gsx.InjectNonce`), so every response carries a per-request 128-bit crypto nonce plus hardening headers. Within an enabled policy, a hardcoded `'unsafe-inline'` is `[ERROR]`. Set `modules.csp: false` to opt out; the router then adds no CSP middleware.

### R7.6 — CSRF protection `[ERROR]` — module `csrf` (**on by default**)

The `csrf` module is enabled by default. When enabled, the generated router wraps the handler with `gsx.CSRFMiddleware`; `Action()` handlers verify the token with `gsx.ValidateCSRF` unless annotated `//gsx:csrf-exempt`. Set `modules.csrf: false` to opt out.

---

## Part 6 — Asset Pipeline Rules

**R8.1 — Image optimisation `[STYLE]`**  
`<gsx.Image>` references trigger multi-format conversion (WebP + AVIF) across breakpoints (`640w`, `1280w`, `1920w`) during `gsx build`. LQIP base64 placeholders prevent CLS.

**R8.2 — SVG inlining `[STYLE]`**  
Files in `app/assets/svg/` are transpiled to type-safe Go structs accepting `gsx.Attrs` for CSS class injection. Zero HTTP requests at runtime.

**R8.3 — Font caching `[STYLE]`**  
WOFF2 `@font-face` declarations trigger `<link rel="preload" crossorigin>` injection into the master layout `<head>`. Cache headers: `max-age=31536000, immutable`. Content hashes appended to filenames.

**R8.4 — Media streaming `[ERROR]`**  
Audio and video endpoints opt in by serving with `gsx.MediaHandler`, which uses `http.ServeContent` with HTTP/206 Partial Content. Where media is served, loading an entire file into memory is `[ERROR]`.

**R8.5 — Upload memory cap `[FATAL]` — opt-in (`modules.uploads`)**  
When the `uploads` module is enabled, the generated router wraps the handler with `gsx.UploadMiddleware`, which calls `r.ParseMultipartForm(10 << 20)` (10 MB in-memory limit) and spills the remainder to disk. Within that middleware, unlimited in-memory ingestion is `[FATAL]`. The module is off by default.

**R8.6 — Download headers `[STYLE]`**  
Binary download routes must set `Content-Disposition: attachment; filename="…"` and stream from disk without buffering the entire file.

---

## Part 7 — Enterprise Infrastructure Rules

**R9.1 — i18n compile-time resolution `[STYLE]`**  
Translation dictionaries are compiled into concrete Go structs during the AOT phase. Runtime `map[string]string` lookups with string-key parsing are `[WARN]`.

**R9.2 — CSP nonce per request `[ERROR]` — module `csp` (on by default)**  
With the `csp` module enabled (the default), `gsx.CSPMiddleware` is wired by the generated router; the emitted header enforces `script-src 'nonce-XYZ' 'strict-dynamic'` and `style-src 'nonce-XYZ' 'self'`. Renderers read the nonce with `gsx.NonceFromCtx` / `gsx.CSPNonceAttr`.

**R9.3 — CSRF hooks `[ERROR]` — module `csrf` (on by default)**  
With the `csrf` module enabled (the default), the generated router wraps the handler with `gsx.CSRFMiddleware`. Missing verification on a state-changing `Action()` is then `[ERROR]`.

**R9.4 — No global mutable state `[FATAL]`**  
Package-level `var` declarations mutated after `init()` are forbidden in `app/` code.

> The framework deliberately ships no observability/tracing layer. Applications
> that want tracing add their own `net/http` middleware around `routes.Handler`.

---

## Part 8 — Compiler Repository Structure

The compiler repository is organised so that **each user-facing feature is a
self-contained package**. Adding or removing a feature touches exactly one
package plus its opt-in flag — never a shared "god" file.

```
cmd/gsx/              — CLI entry: init, build, watch, fmt, routes
internal/
  ast/                — GSX parser + AST node types (core)
  compiler/           — orchestration only: GenerateAll wires the passes,
                        transpiler, router/manifest codegen (core)
  diagnostics/        — zone grammar + WHATWG/ARIA validation (core)
  css/                — scoped <style> engine: fingerprint, scope, nesting,
                        keyframes, dead-CSS, atomic-CSS, bundling (core + atomic_css)
  md/                 — Markdown render + strict Frontmatter      (modules: md, ssg)
  ssg/                — static-site generator (consumes md)       (module: ssg)
  assets/             — build-time image / SVG-icon / font passes (modules: images, svg, fonts)
  i18n/               — compile-time translation-table codegen    (module: i18n)
  config/             — gsx.json loader + Modules flags
  utils/              — shared helpers (ToPascalCase, ReceiverIdent)
pkg/gsx/              — runtime library imported by generated app code (R3.1)
                        Node/Attrs/Raw, control flow, CSP/CSRF/upload middleware,
                        media/download handlers, SSG writer, i18n locale runtime
```

**Rules for the structure `[ERROR]`:**

- A feature's build-time logic lives in its own `internal/<feature>` package; its
  runtime logic (anything the generated `routes`/`ui` packages import) lives in
  `pkg/gsx`, never in `internal/*` (R3.1).
- `internal/compiler` orchestrates and generates code; it must not re-implement a
  feature that belongs in a feature package (e.g. CSS scoping lives only in
  `internal/css`).
- A package is entered by the pipeline only when its module is enabled, so a
  disabled feature has zero cost and zero generated output.
- The runtime library `pkg/gsx` depends solely on the Go standard library (R3.3).

---

## Part 9 — Content & Static Generation (Markdown + SSG)

Markdown and SSG are **two halves of one feature**. Markdown documents live in
`app/content/*.md`; the `md` module pre-renders them into a runtime map, and the
`ssg` module renders them into standalone static HTML. Both consume the same
sources and the same strict frontmatter schema — enabling `ssg` is "build my
Markdown content into static pages."

### R10.1 — Strict frontmatter schema `[FATAL]`

Every Markdown document begins with a `---`-delimited YAML frontmatter block,
decoded into one fixed Go struct (`md.Frontmatter`). Decoding is **strict**, in
the spirit of an Astro content-collection schema or a Hugo front-matter
contract:

```yaml
---
title:       "My Post"   # required — empty/missing title is [FATAL]
description: "…"          # optional
date:        "2026-05-30" # optional, free-form
draft:       false        # optional — true excludes the doc from SSG
slug:        "my-post"    # optional — output path; defaults to the file name
tags:        ["go","ssg"] # optional
layout:      "post"       # optional (reserved)
weight:      10           # optional — ordering (lower first)
---
```

- An **unknown frontmatter key** is `[FATAL]` (no silent drops, like Astro's
  schema validation / `z.object().strict()`).
- A **type mismatch** (e.g. `weight: "ten"`) is `[FATAL]`.
- A **missing or empty `title`** is `[FATAL]`.

The schema is fixed; the framework does not support per-collection user schemas.

### R10.2 — Markdown-driven SSG `[ERROR]` — module `ssg`

When the `ssg` module is enabled, `gsx build` walks `app/content/*.md`, parses
each document's strict frontmatter (R10.1) and Markdown body, and writes one
standalone static HTML page per non-`draft` document to `PublicDir`, named after
its `slug` (or file name). Drafts are skipped (Hugo/Astro semantics). Frontmatter
ordering uses `weight` then `title`. SSG requires the same `app/content` Markdown
sources as the `md` module; a frontmatter error in any document fails the build.

> SSG of Markdown content (R10.2) is distinct from page `Prerender()` (R1.2):
> the former turns content files into static HTML, the latter statically renders
> a route's own output. Both produce static files.

---

## Summary — What Is Forbidden

| Violation | Location | Severity |
|-----------|----------|----------|
| `text/template` / `html/template` in generated code | anywhere | `[FATAL]` |
| `reflect` package at runtime | `app/` | `[FATAL]` |
| Standalone functions | `app/ui/` | `[FATAL]` |
| Pointer receivers | `app/ui/` | `[FATAL]` |
| Unexported struct fields | `app/ui/` | `[FATAL]` |
| `var` declarations | `app/ui/`, `app/routes/` | `[FATAL]` |
| `<style>` nested inside HTML element | `app/ui/` | `[FATAL]` |
| Two `<style>` siblings in one component | `app/ui/` | `[FATAL]` |
| Pseudo-class scoped after `[data-gsx-HASH]` | CSS pipeline | `[FATAL]` |
| Statements in `{ }` template brackets | any `.gsx` | `[FATAL]` |
| `{...props}` spread | any `.gsx` | `[FATAL]` |
| `fmt.Sprintf` on `class=` attribute | any `.gsx` | `[FATAL]` |
| Deprecated HTML elements | any `.gsx` | `[FATAL]` |
| Deprecated HTML attributes | any `.gsx` | `[FATAL]` |
| Importing compiler internals from app code | `app/` | `[FATAL]` |
| State fields on page struct | `app/routes/` | `[FATAL]` |
| SSG route with `Action()` | `app/routes/` | `[FATAL]` |
| Upload without 10 MB cap (when `uploads` enabled) | middleware | `[FATAL]` |
| Unknown methods on page/layout/error struct | `app/routes/` | `[FATAL]` |
| Unknown key / missing title in Markdown frontmatter | `app/content/` | `[FATAL]` |
| `oklch()` forced to `rgb()` by minifier | CSS pipeline | `[FATAL]` |
| `'unsafe-inline'` in CSP header (when `csp` enabled) | middleware | `[ERROR]` |
| Missing CSRF on Action() (when `csrf` enabled) | middleware | `[ERROR]` |
| Keyframes not renamed with fingerprint | CSS pipeline | `[ERROR]` |
| Media file loaded into memory | server | `[ERROR]` |
| Global mutable `var` in `app/` | `app/` | `[FATAL]` |
