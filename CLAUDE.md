# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a minimal demonstration project showcasing a single-page welcome website with bilingual (Chinese/English) content. The project consists of a standalone HTML file with embedded CSS styling.

## Architecture

- **Single-page static website**: All functionality is contained in `welcome.html`
- **Embedded styling**: CSS is included within the HTML file using `<style>` tags
- **Responsive design**: Uses media queries for mobile compatibility
- **Modern visual effects**: Implements glassmorphism design with backdrop filters and gradients

## Development Workflow

Since this is a static HTML project, no build system or package manager is required. Development involves direct editing of the HTML file:

- **Edit the HTML**: Directly modify `welcome.html` in a text editor
- **Test**: Open the file in a web browser to view changes
- **Preview**: Use browser developer tools for responsive testing

## Key Features

- Glassmorphism design with backdrop blur effects
- Gradient background and smooth transitions
- Responsive layout that adapts to mobile devices
- Chinese language support with English fallback
- Semantic HTML5 structure

## File Structure

```
claude_code_skill_demo/
└── welcome.html    # Main and only file containing the complete website
```

Note: This repository is not a git repository and contains no package.json, README, or other configuration files.