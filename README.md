# GSX

**Write full-page SSR apps declaratively in Go.**

GSX is a zero-runtime-cost, type-safe, ahead-of-time (AOT) compiled Hypermedia SSR/SSG framework for Go. You write `.gsx` files — standard Go source files with an embedded JSX-like template DSL. The `gsx` compiler AOT-transpiles them into pure, zero-dependency Go source before `go build` ever runs.

```go
// app/ui/button.gsx
type Button struct {
    Label   string
    Variant string
    Rest    gsx.Attrs
}

func (c Button) Render() gsx.Node {
    return (
        <button class={"btn btn-" + c.Variant} {c.Rest...}>
            { c.Label }
        </button>
        <style>
            .btn {
                display: inline-flex;
                align-items: center;
                border-radius: 0.375rem;
                font-weight: 600;
                &:hover { opacity: 0.85; }
            }
        </style>
    )
}
```

- **No Node.js.** No JavaScript bundler. No runtime virtual DOM.
- **Zero runtime templating.** The server streams hardcoded `[]byte` constants — no `text/template`, no reflection, no allocation on the hot path.
- **One CSS method.** A `<style>` block sibling inside `return (…)` — fingerprinted, scoped, and bundled at compile time.
- **Explicit control flow.** `gsx.If`, `gsx.Show`, `gsx.Range` — not statement magic.
- **WHATWG-compliant parser.** Deprecated HTML elements and attributes are fatal compiler errors.

---

## Table of Contents

- [How it works](#how-it-works)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Components (`app/ui/`)](#components-appui)
  - [The Unified Receiver Pattern](#the-unified-receiver-pattern)
  - [Struct fields are props](#struct-fields-are-props)
  - [Template syntax](#template-syntax)
  - [Text interpolation](#text-interpolation)
  - [Attribute binding — Pascal vs Rest](#attribute-binding--pascal-vs-rest)
  - [Children and composition](#children-and-composition)
  - [Scoped CSS — the `<style>` block](#scoped-css--the-style-block)
- [Control flow](#control-flow)
- [Routes (`app/routes/`)](#routes-approutes)
  - [Directory-based routing](#directory-based-routing)
  - [`page.gsx`](#pagegsx)
  - [`layout.gsx`](#layoutgsx)
  - [`error.gsx`](#errorgsx)
  - [Dynamic segments](#dynamic-segments)
  - [Route manifest](#route-manifest)
- [Data loading and mutations](#data-loading-and-mutations)
- [Markdown content](#markdown-content)
- [Security model](#security-model)
- [System components](#system-components)
- [SPA integration](#spa-integration)
- [Web standards compliance](#web-standards-compliance)
- [CLI reference](#cli-reference)
- [Configuration](#configuration)
- [Project layout](#project-layout)

---

## How it works

```
.gsx source files
      │
      ▼  gsx build / gsx watch
      │
      ├─ ast.Parse()          source → AST (CAOE context flags, style sibling lifted)
      ├─ htmlstandards.Audit() WHATWG element + ARIA diagnostics
      ├─ csscope.MutateAST()  fingerprint injected into HTML tree
      ├─ csscope.ScopeCSS()   selectors scoped, nesting expanded, keyframes renamed
      ├─ csscope.Bundle()     CSS minified → public/css/
      ├─ compiler.Transpile() AST → pure Go (io.WriteString byte chains)
      └─ GenerateRouter() + GenerateManifest()
      │
      ▼  go build ./...
      │
      ▼  bin/app  (single binary — assets embedded via //go:embed)
```

The runtime server executes **zero string parsing, zero allocation, zero reflection** per render. It streams pre-compiled `[]byte` constants directly into `io.Writer`. Every Go tool — `go test`, `gopls`, `staticcheck` — sees standard Go source.

---

## Installation

```sh
go install github.com/gsx/cmd/gsx@latest
```

Go 1.22 or later required.

---

## Quick start — a 5-minute tutorial

### 1. Create the project

```sh
mkdir myapp && cd myapp
go mod init github.com/you/myapp
gsx init      # scaffolds app/ + gsx.json (prompts for optional modules)
```

`gsx init` asks which modules to enable. **CSP and CSRF default to yes**
(request hardening); everything else (atomic CSS, Markdown, SSG, images, SVG
icons, fonts, i18n, uploads) defaults to no. You can flip any of these later in
`gsx.json` and rebuild — nothing is locked in at init.

The scaffold gives you:

```
app/
├── routes/      page.gsx · layout.gsx · error.gsx   (+ public/ assets)
├── ui/          badge.gsx                            (reusable components)
├── content/     hello.md                             (Markdown content)
├── assets/svg/  check.svg                            (→ type-safe Go icons)
└── i18n/        en.json                              (translation table)
```

### 2. Write a page

A page is a `Page` struct with lifecycle methods. `Load` fetches data; `Render`
returns the markup. (`app/routes/page.gsx`)

```go
package routes

import (
	"net/http"
	"github.com/gsx/pkg/gsx"
)

type Page struct{}
type PageData struct{ Message string }

func (Page) Load(r *http.Request) (PageData, error) {
	return PageData{Message: "Welcome to GSX!"}, nil
}

func (Page) Render(r *http.Request, d PageData, errs map[string]string) gsx.Node {
	return (
		<main class="p-4">
			<h1>{ d.Message }</h1>
			<ui.Badge Label="New" Color="blue" />
		</main>
	)
}
```

### 3. Write a component

A component is one struct — its exported fields are the props — with a single
`Render()` method. Scoped CSS is a `<style>` sibling of the root element.
(`app/ui/badge.gsx`)

```go
package ui

import "github.com/gsx/pkg/gsx"

type Badge struct {
	Label string
	Color string
	Rest  gsx.Attrs
}

func (c Badge) Render() gsx.Node {
	return (
		<span class={"badge badge-" + c.Color} {c.Rest...}>
			{ c.Label }
		</span>
		<style>
			.badge { display: inline-flex; border-radius: 0.25rem; }
		</style>
	)
}
```

### 4. Add Markdown content (optional: `ssg` module)

Drop a Markdown file in `app/content/`. Its frontmatter is validated against a
**strict schema** — `title` is required and unknown keys fail the build.
(`app/content/hello.md`)

```markdown
---
title: "Hello from GSX"
description: "My first content file."
draft: false
tags: ["go", "ssg"]
---

# Hello

Body **content** in Markdown.
```

Enable `"ssg": true` in `gsx.json` and `gsx build` renders every non-draft file
into a static HTML page (`app/routes/public/hello.html`). See
[Markdown content](#markdown-content).

### 5. Run it

```sh
gsx watch     # AOT-compile + live-reload dev server (http://localhost:8080)
gsx build     # production binary → bin/app
```

Wire the generated router in `main.go` — `routes.Handler` adds the enabled
middleware (CSP, CSRF, uploads):

```go
mux := http.NewServeMux()
routes.RegisterRoutes(mux)
http.ListenAndServe(":8080", routes.Handler(mux))
```

---

## Components (`app/ui/`)

### The Unified Receiver Pattern

Every component in `app/ui/` is a **Go struct** whose exported fields are the props, paired with a value-receiver `Render()` method:

```go
// app/ui/card.gsx
package ui

import "github.com/gsx/pkg/gsx"

type Card struct {
    Title    string
    Children gsx.Node  // slotted content
    Rest     gsx.Attrs // pass-through HTML attributes
}

func (c Card) Render() gsx.Node {
    return (
        <article class="card" {c.Rest...}>
            <header class="card-header">
                <h2>{ c.Title }</h2>
            </header>
            <div class="card-body">{ c.Children }</div>
        </article>
        <style>
            .card {
                background: white;
                border-radius: 0.5rem;
                box-shadow: 0 1px 3px rgb(0 0 0 / 0.1);
                & .card-header { padding: 1.25rem 1.5rem; border-bottom: 1px solid oklch(0.9 0 0); }
                & .card-body   { padding: 1.5rem; }
            }
        </style>
    )
}
```

**What the compiler generates:**

```go
// app/ui/card.gsx.go — Code generated by GSX. DO NOT EDIT.
func (c Card) Render() gsx.Node {
    return gsx.RenderFunc(func(ctx context.Context, w io.Writer) error {
        io.WriteString(w, `<article class="card"`)
        io.WriteString(w, gsx.RenderRest(c.Rest))
        io.WriteString(w, ` data-gsx-a3b9c2>`)   // ← fingerprint injected
        io.WriteString(w, `<header class="card-header" data-gsx-a3b9c2>`)
        io.WriteString(w, `<h2 data-gsx-a3b9c2>`)
        if err := gsx.RenderDynamic(ctx, w, c.Title, true); err != nil { return err }
        // … and so on — zero runtime template parsing
        return nil
    })
}
```

Notice: every `{ }` expression is wrapped with `html.EscapeString` — XSS is impossible by default. The `<style>` block never appears in the output; it was extracted and compiled into `public/css/components.css`.

---

### Struct fields are props

```go
type Input struct {
    Type        string    // <ui.Input Type="email" />
    Placeholder string
    Value       string    // <ui.Input Value={d.Query} />
    Required    bool      // <ui.Input Required />  (boolean flag)
    Children    gsx.Node  // content between open/close tags
    Rest        gsx.Attrs // class=, hx-post=, @blur=, …
}
```

All named fields must be exported (PascalCase). Unexported fields are a **fatal** build error.

---

### Template syntax

JSX lives inside `return (…)`. Parentheses are required for multi-line blocks — standard Go syntax.

The return block contains exactly two direct children:
1. **One HTML root element** (required)
2. **One `<style>` block** (optional, always last)

```go
func (c Alert) Render() gsx.Node {
    return (
        <div class={"alert alert-" + c.Level} role="alert">
            { c.Message }
        </div>
        <style>
            .alert { padding: 0.875rem 1.25rem; border-radius: 0.375rem; }
            .alert-error { color: oklch(0.55 0.2 25); background: oklch(0.97 0.03 25); }
        </style>
    )
}
```

**Supported HTML elements:** all WHATWG Living Standard elements. First-class support for `<dialog>`, `<search>`, `<template>`, `<slot>`, `<details>`, `<summary>`, and all HTML5 sectioning elements.

**Forbidden elements** — fatal compiler errors: `<font>`, `<center>`, `<marquee>`, `<frame>`, `<frameset>`, `<big>`, `<strike>`, `<tt>`, `<blink>`, `<applet>`, and all others removed by the WHATWG Living Standard.

---

### Text interpolation

Dynamic values use `{ }` bracket syntax. The compiler assigns Context-Aware Output Encoding (CAOE) and wraps every expression automatically:

```go
<p>Hello, { user.Name }!</p>
<a href={routes.Manifest.BlogBySlug(post.Slug)}>Read more</a>
<img src={photo.URL} alt={photo.Caption} />
```

| Context | Trigger | Generated call |
|---------|---------|----------------|
| Child text | text node | `html.EscapeString(val)` |
| Attribute | generic attr | `html.EscapeString(val)` |
| URL | `href=`, `src=`, `action=` | `gsx.SanitizeURL(val)` |
| Script | `<gsx.Script>` body | `encoding/json.Marshal(val)` |
| Raw | `gsx.Raw(val)` | no escaping — explicit opt-out |

**Go statements inside `{ }` are a fatal compiler error.** Use the functional helpers described in [Control flow](#control-flow).

---

### Attribute binding — Pascal vs Rest

| Pattern | First char | Destination |
|---------|-----------|-------------|
| `Label="Save"` | Uppercase | Struct field `Button.Label` |
| `Label={expr}` | Uppercase | Struct field `Button.Label = expr` |
| `Disabled` | Uppercase, no value | `Button.Disabled = true` |
| `class="btn"` | Lowercase | `Button.Rest["class"]` |
| `hx-post="/api"` | Lowercase | `Button.Rest["hx-post"]` |
| `@click="fn()"` | `@` | `Button.Rest["@click"]` |
| `{c.Rest...}` | Spread | merged into element via `gsx.RenderRest` |

**Valid spread:** `{c.Rest...}` (Go variadic syntax). `{...c.Rest}` is a fatal syntax error.

`gsx.RenderRest` automatically drops `on*` event handlers and `javascript:` values.

**Camelcase diagnostic** — the compiler catches `isLoading` when you meant `IsLoading`:

```
WARN app/ui/spinner.gsx:8:12:
attribute "isLoading" on <ui.Spinner> routes to Rest (gsx.Attrs) because it
starts with lowercase; if you meant the component prop, write IsLoading=…
```

---

### Children and composition

Declare `Children gsx.Node` to accept slotted content:

```go
type Panel struct {
    Title    string
    Children gsx.Node
    Footer   gsx.Node  // named slot
}

func (c Panel) Render() gsx.Node {
    return (
        <section class="panel">
            <h3>{ c.Title }</h3>
            <div class="panel-body">{ c.Children }</div>
            { gsx.Show(c.Footer != nil, <footer class="panel-footer">{ c.Footer }</footer>) }
        </section>
        <style>
            .panel { border: 1px solid oklch(0.88 0 0); border-radius: 0.5rem; }
            .panel-body   { padding: 1.25rem; }
            .panel-footer { padding: 0.75rem 1.25rem; background: oklch(0.97 0 0); }
        </style>
    )
}
```

Usage:

```go
<ui.Panel
    Title="Confirm deletion"
    Footer={
        <ui.Button Label="Cancel"  Variant="ghost" />
        <ui.Button Label="Confirm" Variant="danger" />
    }
>
    <p>This action cannot be undone.</p>
</ui.Panel>
```

---

### Scoped CSS — the `<style>` block

The `<style>` element must be a **direct sibling** of the HTML root inside `return (…)` — the **only** way to write component-scoped CSS.

```go
return (
    <span class="badge">{ c.Label }</span>   ← HTML root
    <style>                                   ← style sibling (never nested)
        .badge {
            display: inline-flex;
            padding: 0.125rem 0.5rem;
            border-radius: 0.25rem;
            background: oklch(0.94 0.05 250);
            color: oklch(0.25 0.1 250);
        }
    </style>
)
```

**Placing `<style>` inside an HTML element is a fatal compiler error.**

**What the compiler does:**

1. **Lifts** the `<style>` out of the HTML tree during parsing — it is never emitted as a `io.WriteString` call.
2. **Fingerprints** the component: `FNV-1a("app/ui/badge.gsx:Badge") → "a3b9c2"`.
3. **Injects** `data-gsx-a3b9c2` onto every `ElementNode` in the HTML scope. `ComponentNode` roots receive it once; their internals are not mutated.
4. **Scopes** every CSS selector — fingerprint before any pseudo-class:

   | Input | After scoping |
   |-------|--------------|
   | `.badge` | `.badge[data-gsx-a3b9c2]` |
   | `.badge:hover` | `.badge[data-gsx-a3b9c2]:hover` |
   | `:is(.a, .b)` | `:is(.a, .b)[data-gsx-a3b9c2]` |
   | `.parent > .child` | `.parent[data-gsx-a3b9c2] > .child[data-gsx-a3b9c2]` |
   | `:global(.lib)` | `.lib` (unscoped) |

5. **Expands** native CSS nesting (`&` → flat rules) before scoping.
6. **Renames** `@keyframes`, `scroll-timeline-name`, `view-timeline-name` with the fingerprint suffix.
7. **Minifies** with `tdewolff/minify` and bundles:
   - `gsx watch` → `public/css/components.css` (overwritten)
   - `gsx build` → `public/css/app-[sha256].css` (minified, content-addressed)

**CSS nesting:**

```css
.card {
    background: white;
    & .title  { font-weight: 700; }
    &:hover   { box-shadow: 0 4px 16px rgb(0 0 0 / 0.1); }

    @media (prefers-color-scheme: dark) {
        background: oklch(0.15 0 0);
    }
}
```

**`:global()` escape hatch:**

```css
.tooltip { background: black; }          /* scoped */
:global(.tippy-box) { font-size: 0.75rem; } /* unscoped — third-party override */
```

**Color Level 4 & 5 — preservation guarantee:** `oklch()`, `oklab()`, `color-mix()`, and relative color syntax pass through the pipeline unchanged. The minifier never downgrades them to legacy `rgb()` or hex.

---

## Control flow

Go statements inside `{ }` are a **fatal compiler error.** Use the three explicit functional helpers:

```
FATAL app/ui/list.gsx:14:5:
GSX Compiler Error: statement "for" is not allowed inside { } —
use gsx.If, gsx.Show, or gsx.Range
```

### `gsx.If` — conditional rendering

```go
{ gsx.If(user.IsAdmin,
    <span class="badge badge-admin">Admin</span>,
    <span class="badge badge-user">User</span>,
) }

{ gsx.If(post.IsFeatured, <span class="badge">Featured</span>) }
```

### `gsx.Show` — visibility shorthand

```go
{ gsx.Show(cart.HasItems, <span class="cart-count">{ cart.Count }</span>) }
{ gsx.Show(errs["email"] != "", <p class="error">{ errs["email"] }</p>) }
```

### `gsx.Range` — iteration

```go
<ul class="product-list">
    { gsx.Range(d.Products, func(i int, p Product) gsx.Node {
        return (
            <li class={ gsx.If(i == 0, "featured", "") }>
                <a href={"/products/" + p.Slug}>{ p.Name }</a>
            </li>
        )
    }) }
</ul>
```

### Inline attribute expressions

```go
<div class={ "card " + gsx.If(c.Featured, "card-featured", "") }>
<button disabled={ !form.Valid }>
```

---

## Routes (`app/routes/`)

### Directory-based routing

URL patterns are derived from the **directory path** under `app/routes/`. Three filenames are recognised — all others are silently ignored by the router.

```
app/routes/                    → GET /
app/routes/about/              → GET /about
app/routes/blog/               → GET /blog
app/routes/blog/[slug]/        → GET /blog/{slug}
app/routes/api/users/[id]/     → GET /api/users/{id}
```

Run `gsx routes` to inspect the resolved tree:

```
──────────────────────────────────────────────────────────
METHOD  PATTERN            PAGE          LAYOUT    ERROR
──────────────────────────────────────────────────────────
GET     /                  RootPage      RootLayout RootError
POST    /                  RootPage (action)
GET     /blog/{slug}       BlogSlugPage  RootLayout BlogError
POST    /blog/{slug}       BlogSlugPage (action)
──────────────────────────────────────────────────────────
```

---

### `page.gsx`

The struct is always named `Page`. The compiler generates `type BlogSlugPage = Page` as a path-derived alias.

```go
// app/routes/blog/[slug]/page.gsx
package routes

import (
    "net/http"
    "github.com/gsx/pkg/gsx"
    "github.com/you/myapp/app/ui"
)

type Page struct{}
type PageData struct {
    Post    *Post
    Related []*Post
}

func (Page) Load(r *http.Request) (PageData, error) {
    post, err := db.PostBySlug(r.Context(), r.PathValue("slug"))
    if err != nil { return PageData{}, err }
    return PageData{Post: post}, nil
}

func (Page) Action(r *http.Request) gsx.Command {
    comment := r.FormValue("comment")
    if comment == "" {
        return gsx.ValidationErrors{"comment": "Comment cannot be empty."}
    }
    if err := db.AddComment(r.Context(), r.PathValue("slug"), comment); err != nil {
        return gsx.ValidationErrors{"_": "Could not save."}
    }
    return gsx.Redirect("/blog/" + r.PathValue("slug"))
}

func (Page) Render(r *http.Request, d PageData, errs map[string]string) gsx.Node {
    return (
        <article>
            <gsx.Head><title>{ d.Post.Title }</title></gsx.Head>
            <h1>{ d.Post.Title }</h1>
            <div class="body">{ gsx.Raw(d.Post.HTML) }</div>
            <form method="POST">
                <textarea name="comment"></textarea>
                { gsx.Show(errs["comment"] != "",
                    <p class="error">{ errs["comment"] }</p>,
                ) }
                <ui.Button Label="Post" Variant="primary" type="submit" />
            </form>
        </article>
    )
}

func (Page) Error(r *http.Request, err error) gsx.Node {
    return <div><h1>Post not found</h1><a href="/blog">← Back</a></div>
}
```

**Execution order per request:**

```
1. layout.Middleware(next)          inject auth / CSP nonce into context
2. page.Action(r)                   non-GET/HEAD only
     ValidationErrors → HTTP 422 + re-render with errs
     Redirect         → HTTP 303 (or SPA 200 + HX-Redirect)
3. layout.Load(r) + page.Load(r)   concurrent via errgroup
     either fails → nearest error.gsx Render(r, err)
4. page.Render(r, data, errs)
5. layout.Render(r, layoutData, pageNode)
     bypassed for SPA requests (headers listed in gsx.json spa_headers)
```

---

### `layout.gsx`

```go
// app/routes/layout.gsx
package routes

import (
    "context"
    "io"
    "net/http"
    "strings"
    "github.com/gsx/pkg/gsx"
)

type Layout struct{}
type LayoutData struct{ User *User }

func (Layout) Middleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctx, _ := gsx.InjectNonce(w, r) // sets Content-Security-Policy header
        user, _ := sessionUser(r)
        next.ServeHTTP(w, r.WithContext(withUser(ctx, user)))
    })
}

func (Layout) Load(r *http.Request) (LayoutData, error) {
    user, _ := userFromContext(r.Context())
    return LayoutData{User: user}, nil
}

func (Layout) Render(r *http.Request, data any, children gsx.Node) gsx.Node {
    return gsx.RenderFunc(func(ctx context.Context, w io.Writer) error {
        headC   := gsx.NewHeadCollector()
        scriptC := gsx.NewScriptCollector()
        ctx = gsx.WithHeadCollector(ctx, headC)
        ctx = gsx.WithScriptCollector(ctx, scriptC)

        var body strings.Builder
        if err := children.Render(ctx, &body); err != nil { return err }

        io.WriteString(w, `<!DOCTYPE html><html lang="en"><head>`)
        io.WriteString(w, `<meta charset="UTF-8">`)
        io.WriteString(w, `<link rel="stylesheet" href="/public/css/components.css">`)
        headC.Flush(ctx, w)
        io.WriteString(w, `</head><body>`)
        io.WriteString(w, body.String())
        scriptC.Flush(w)
        io.WriteString(w, `</body></html>`)
        return nil
    })
}
```

---

### `error.gsx`

```go
// app/routes/blog/error.gsx  — catches /blog and /blog/{slug}
package routes

type ErrorBoundary struct{}

func (ErrorBoundary) Render(r *http.Request, err error) gsx.Node {
    return (
        <div class="error-page">
            <h1>Something went wrong</h1>
            <p>{ err.Error() }</p>
            <a href="/blog">← Back</a>
        </div>
        <style>
            .error-page { display: flex; flex-direction: column; align-items: center; padding: 4rem 1rem; gap: 1rem; }
        </style>
    )
}
```

---

### Dynamic segments

```go
func (Page) Load(r *http.Request) (PageData, error) {
    slug := r.PathValue("slug")  // matches {slug} in /blog/{slug}
    // …
}
```

The compiler validates every `r.PathValue("name")` against the URL pattern. A typo is a build error:

```
FATAL app/routes/blog/[slug]/page.gsx:
r.PathValue("id") called but {id} is not in pattern "/blog/{slug}"
```

---

### Route manifest

The compiler generates `app/routes/gsx_manifest.go` with type-safe path builders:

```go
var Manifest = struct {
    Root       string
    Blog       string
    BlogBySlug func(slug string) string
}{
    Root:       "/",
    Blog:       "/blog",
    BlogBySlug: func(slug string) string { return "/blog/" + slug },
}
```

Use it everywhere instead of hard-coded strings:

```go
return gsx.Redirect(routes.Manifest.BlogBySlug(post.Slug))
<a href={ routes.Manifest.Blog }>All posts</a>
```

---

## Data loading and mutations

```go
// Load — fetches server data; errors route to Error() or nearest error.gsx
func (Page) Load(r *http.Request) (PageData, error) {
    user := userFromContext(r.Context())   // injected by layout Middleware
    products, err := db.ProductsByUser(r.Context(), user.ID)
    return PageData{Products: products}, err
}

// Action — handles POST/PUT/DELETE/PATCH mutations
func (Page) Action(r *http.Request) gsx.Command {
    name := strings.TrimSpace(r.FormValue("name"))
    if name == "" {
        return gsx.ValidationErrors{"name": "Name is required."}
    }
    if err := db.Create(r.Context(), name); err != nil {
        return gsx.ValidationErrors{"_": err.Error()}
    }
    return gsx.Redirect(routes.Manifest.Items)
}
```

**Concurrent loading:** when both `layout.Load` and `page.Load` exist, the router runs them concurrently via `errgroup.WithContext`. Page error takes precedence.

---

## Markdown content

Markdown and SSG are two halves of one feature. Documents live in
`app/content/*.md` and start with a `---` YAML frontmatter block that is decoded
into a **strict, fixed schema** (`md.Frontmatter`) — the GSX equivalent of an
Astro content-collection schema or a Hugo front-matter contract:

```yaml
---
title:       "My Post"   # required (empty/missing = build error)
description: "…"          # optional
date:        "2026-05-30" # optional
draft:       false        # true → excluded from SSG
slug:        "my-post"    # optional → output path (defaults to file name)
tags:        ["go","ssg"] # optional
layout:      "post"       # optional (reserved)
weight:      10           # optional → ordering (lower first)
---
```

An **unknown key**, a **type mismatch**, or a **missing `title`** fails the
build — no silent drops.

### Static-site generation (`ssg` module)

Enable `"ssg": true` in `gsx.json`. On `gsx build`, every non-`draft` file under
`app/content/` is rendered to a standalone static HTML page named after its
`slug` (or file name), written into `app/routes/public/`. Drafts are skipped;
pages sort by `weight` then `title`.

### Markdown pre-rendering (`md` module)

Enable `"md": true` to instead pre-render `app/content/*.md` into a generated
`routes.Content` map (`map[name]html`) for dynamic pages:

```go
func (Page) Render(r *http.Request, d PageData, _ map[string]string) gsx.Node {
    return (
        <article>
            { gsx.Raw(routes.Content["hello"]) }   // pre-rendered at build time
        </article>
    )
}
```

Both modules read the same `app/content` sources and the same strict frontmatter
schema.

---

## Security model

Every `{ }` expression is CAOE-wrapped at the AST level. `gsx.RenderRest` drops `on*` keys and `javascript:` values. `gsx.SanitizeURL` strips dangerous URI schemes from `href=`, `src=`, and `action=`.

**CSP and CSRF are enabled by default** (`modules.csp` / `modules.csrf` in `gsx.json`, both default `true`). When enabled, `routes.Handler(mux)` wraps your mux with:

- `gsx.CSPMiddleware` — a 128-bit per-request nonce + full `Content-Security-Policy` header (`'strict-dynamic'`) plus `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`. Hardcoded `'unsafe-inline'` is an `[ERROR]` violation.
- `gsx.CSRFMiddleware` — a double-submit token; verify it in `Action()` with `gsx.ValidateCSRF(ctx, r)`.

Set either flag to `false` in `gsx.json` to opt out. The optional `uploads` module adds a 10 MB multipart guard. The framework ships no tracing/observability layer — add your own middleware around `routes.Handler` if needed.

---

## System components

```go
{/* Teleport into <head> */}
<gsx.Head>
    <title>{ d.Post.Title }</title>
    <meta name="description" Content={d.Post.Excerpt} />
</gsx.Head>

{/* Deferred, deduplicated scripts */}
<gsx.Script Src="https://unpkg.com/htmx.org@2" />
<gsx.Script ID="init" Body="initApp()" />

{/* Fragment caching */}
<gsx.Cache Key={"sidebar:" + user.ID} TTL={10 * time.Minute}>
    <ui.Sidebar UserID={user.ID} />
</gsx.Cache>

{/* Streaming Suspense */}
<gsx.Suspense Fallback={<ui.Spinner />}>
    <HeavyWidget Data={computeAsync()} />
</gsx.Suspense>
```

---

## SPA integration

Partial HTML (layout bypassed) is returned **only** for headers in `gsx.json`:

```json
{ "spa_headers": ["HX-Request", "X-Alpine-Request"] }
```

`gsx.Redirect` is content-negotiated:
- Standard: HTTP 303 See Other
- HTMX: HTTP 200 + `HX-Redirect`
- Alpine: HTTP 200 + `Alpine-Redirect`

---

## Web standards compliance

| Standard | Enforcement |
|----------|-------------|
| WHATWG HTML Living Standard | Deprecated elements + attributes → fatal build errors |
| WAI-ARIA 1.3 | Invalid `role=` and `aria-hidden` on focusable elements → diagnostics |
| CSS Selectors Level 4 & 5 | `:is()`, `:where()`, `:has()`, `:not()` scope correctly |
| CSS Nesting Module 1 | `&` expanded by compiler; no preprocessor needed |
| CSS Color Level 4 & 5 | `oklch()`, `oklab()`, `color-mix()` pass through unchanged |
| CSP Level 3 | Per-request crypto nonce; `Content-Security-Policy` header auto-set |

---

## CLI reference

| Command | What it does |
|---------|-------------|
| `gsx init` | Scaffold `app/routes/`, `app/ui/`, `app/content/`, `gsx.json` |
| `gsx build` | AOT compile + `go build` → `bin/app` + `public/css/app-[hash].css` |
| `gsx watch` | Dev loop + live reload → `public/css/components.css` |
| `gsx routes` | Print resolved route tree before code generation |
| `gsx fmt` | Format `.gsx` files (Go pass + CSS sort + JSX pass), idempotent |

---

## Configuration

`gsx.json` declares which optional modules are compiled. `csp` and `csrf` are on
by default; everything else is off. Flip any flag and rebuild.

```json
{
    "modules": {
        "atomic_css": false,
        "md":         false,
        "ssg":        false,
        "images":     false,
        "svg":        false,
        "fonts":      false,
        "i18n":       false,
        "csp":        true,
        "csrf":       true,
        "uploads":    false
    },
    "spa_headers": ["HX-Request"]
}
```

| Module | Default | Effect |
|--------|---------|--------|
| `atomic_css` | off | utility-class CSS engine → `public/main.css` |
| `md` | off | pre-render `app/content/*.md` → `routes.Content` map |
| `ssg` | off | render `app/content/*.md` → static HTML (strict frontmatter) |
| `images` | off | WebP/AVIF + LQIP image pipeline |
| `svg` | off | `app/assets/svg/*.svg` → type-safe Go icons |
| `fonts` | off | `@font-face` preload extraction with content hashing |
| `i18n` | off | `app/i18n/*.json` → type-safe translation table |
| `csp` | **on** | CSP nonce + hardening headers middleware |
| `csrf` | **on** | double-submit CSRF middleware |
| `uploads` | off | 10 MB multipart upload guard |

---

## Project layout

```
myapp/
├── app/
│   ├── routes/              ← Zone 2: page controllers
│   │   ├── page.gsx         → GET /
│   │   ├── layout.gsx
│   │   ├── error.gsx
│   │   ├── blog/[slug]/
│   │   │   ├── page.gsx     → GET /blog/{slug}
│   │   │   └── error.gsx
│   │   ├── public/
│   │   │   └── css/
│   │   │       └── components.css  ← generated scoped CSS
│   │   ├── gsx_router.go    ← GENERATED
│   │   └── gsx_manifest.go  ← GENERATED
│   ├── ui/                  ← Zone 1: reusable components
│   │   ├── button.gsx
│   │   └── card.gsx
│   └── content/             ← Markdown files
│       └── blog/
├── main.go
└── gsx.json
```

```go
// main.go
package main

import (
    "log"
    "net/http"
    "github.com/you/myapp/app/routes"
)

func main() {
    mux := http.NewServeMux()
    routes.RegisterRoutes(mux)
    log.Fatal(http.ListenAndServe(":8080", mux))
}
```

---

## License

MIT
