# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page HTML application that serves as an interactive learning guide for Spec Kit, a Spec-Driven Development (SDD) framework. The entire application is self-contained in `index.html` with no external dependencies, build process, or server requirements.

## Architecture

**Single File Structure**: All HTML, CSS, and JavaScript are contained in [index.html](index.html)
- Lines 1-537: HTML structure and embedded CSS styles
- Lines 538-2100+: HTML content with interactive sections
- Embedded JavaScript at end of file handles:
  - Section navigation and tab switching
  - Interactive content toggling
  - Quiz functionality (basic and advanced)
  - Theme switching (light/dark mode)
  - Progress tracking

## Content Sections

The tutorial is organized into 8 main sections accessible via tabs:
1. **Overview** - Introduction to Spec-Driven Development
2. **Core Concepts** - Constitution, Specs, Implementation phases
3. **Setup & Install** - Installation and project initialization
4. **Workflow Steps** - 5-step workflow (Constitution → Spec → Plan → Tasks → Implement)
5. **Commands** - Reference for Spec Kit CLI commands
6. **Knowledge Check** - Interactive quiz
7. **Deep Dive** (Level 2) - Advanced topics (Context Builders, Templates, Validation)
8. **Advanced Quiz** (Level 2) - Advanced knowledge assessment

## Key Features

- **Interactive Learning**: Expandable content boxes via `toggleContent()` function
- **Copy-to-Clipboard**: Command examples can be copied with `copyCommand()`
- **Progress Tracking**: Visual progress bar updates as user navigates sections
- **Theme Support**: Light/dark mode toggle with `toggleTheme()`
- **Quizzes**: Two separate quiz systems with scoring (`handleAnswer()`, `handleAdvAnswer()`)

## Running the Application

Simply open [index.html](index.html) in any modern web browser - no server or build process required.

## Making Changes

When modifying this file:
- CSS variables are defined in `:root` (lines 8-19) and `[data-theme="light"]` (lines 21-32)
- Interactive boxes use class `interactive-box` with `onclick="toggleContent('id')"`
- Hidden content uses class `hidden-content` and requires matching ID
- Command boxes use class `command-box` with copy button
- Maintain consistent emoji usage in section headers and navigation tabs