# Project Overview

Static site generator for the blog `seanpedersen.github.io` written in Rust.

It processes:
- Markdown posts from `posts/`
- HTML/CSS/JS templates and assets from `website/`
- Generated output into `out/`

The site is deployed to GitHub Pages.

## Tech Stack

- Rust 2021
- Cargo

## Common Commands

```bash
cargo fmt
cargo clippy
cargo test
cargo build --release
./target/release/blog-builder
```

Serve generated output locally:

```bash
python3 -m http.server -d out
```

## Related Posts Behavior

- `--smart-similar` is **not** enabled by default.
- Default related-post selection uses tag-based fallback logic.
- Embeddings use `model2vec-rs` 0.5 with `minishlab/blink-multilingual-64M` (see `src/similarity.rs`).
- Enable embedding-based similarity explicitly with:

```bash
./target/release/blog-builder --smart-similar
```

## Typography & Layout

Both knobs live as CSS variables in `website/global/global.css` (`:root`):

- `--font-sans` — system-font stack, no webfont files or external requests.
- `--article-measure` — width of the article's text column (644px); `--article-width`
  adds the article padding/border on top and is what `article` / `.postContainer` set
  their `max-width` to.

## Interactive Science Posts

- `posts/chemistry.html` is self-contained: orbital data (PySCF) in `#chem-data`, WebGL 2 volume shader in `#chem-glsl`.
- Its solver and page sources live outside this repo in `~/projects/playground/experiments/chemistry-orbitals`;
  `assemble.py` there overwrites the post, so port direct edits back first.

## Project Conventions

- Prefer small, focused Rust modules and functions.
- Use `anyhow::Result` and `?` for fallible top-level workflows.
- Prefer borrowing over cloning where practical.
- Keep templates/assets under `website/`, posts under `posts/`, generated files under `out/`.

## Dependency Notes

- `minify-js` stays on 0.5: 0.6 panics (`pass1.rs:331`) on the site's JS.
- `tera` stays on 1.x (2.x is a template-syntax migration).
- `gix` needs the explicit `sha1` feature since 0.91.
