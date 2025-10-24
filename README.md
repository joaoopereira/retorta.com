# retorta.com

Grupo Dramático e Recreativo da Retorta website

## Overview

This is the official website for Grupo Dramático e Recreativo da Retorta, built with [Hugo](https://gohugo.io/) static site generator using the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme.

## Technology Stack

- **Static Site Generator**: Hugo v0.146.0 (extended)
- **Theme**: PaperMod (via Hugo Modules)
- **Language**: Portuguese (pt-pt)

## Development

### Prerequisites

- Go 1.24 or higher
- Hugo 0.146.0 or higher (extended version)

### Getting Started

1. Clone the repository:
```bash
git clone https://github.com/joaoopereira/retorta.com.git
cd retorta.com
```

2. Install Hugo modules:
```bash
hugo mod get -u
```

3. Start the development server:
```bash
hugo server -D
```

4. Open your browser and navigate to `http://localhost:1313`

### Building for Production

To build the static site for production:

```bash
hugo --cleanDestinationDir
```

The generated files will be in the `public/` directory.

## Project Structure

```
.
├── archetypes/       # Content templates
├── content/          # Site content (Markdown files)
│   ├── eventos/      # Events
│   ├── noticias/     # News
│   ├── contacto.md   # Contact page
│   └── sobre.md      # About page
├── hugo.toml         # Hugo configuration
├── go.mod            # Hugo modules configuration
└── .devcontainer/    # VS Code dev container configuration
```

## Content Management

### Creating New Content

Create a new news post:
```bash
hugo new content noticias/my-post.md
```

Create a new event:
```bash
hugo new content eventos/my-event.md
```

### Front Matter

Each content file includes front matter with metadata:

```toml
+++
title = 'Page Title'
date = 2025-10-24T11:22:10Z
draft = false
+++
```

Set `draft = false` to publish the content.

## Dev Container

This project includes a development container configuration for VS Code. To use it:

1. Install the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
2. Open the project in VS Code
3. Click "Reopen in Container" when prompted

The dev container includes:
- Go 1.24
- Hugo 0.146.0 (extended)
- Recommended VS Code extensions for Hugo development

## Deployment

The site is configured for deployment at `https://retorta.com/`. Update the `baseURL` in `hugo.toml` if deploying to a different domain.

## License

Copyright © 2025 Grupo Dramático e Recreativo da Retorta

