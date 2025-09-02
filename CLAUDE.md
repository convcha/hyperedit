# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Hyper Edit is a browser extension that aims to "write smarter anywhere — replace plain textareas with a powerful editor." Built using the WXT framework with TypeScript and managed with Bun.

## Commands

**Development:**
- `bun dev` - Start development server with hot reload
- `bun run dev:firefox` - Development mode for Firefox
- `bun run compile` - TypeScript type checking without building

**Building:**
- `bun run build` - Production build for Chrome/Chromium
- `bun run build:firefox` - Production build for Firefox
- `bun zip` - Create distributable extension zip
- `bun run zip:firefox` - Create Firefox extension zip

**Setup:**
- `bun install` - Install dependencies
- `bun run postinstall` - Prepare WXT environment (runs automatically)

## Architecture

**Framework:** WXT (Web eXTension Tools) - A modern framework for building cross-browser extensions with TypeScript support and hot reload.

**Entry Points:**
- `entrypoints/background.ts` - Extension background script for lifecycle management
- `entrypoints/content.ts` - Content script injected into web pages (currently targets google.com)
- `entrypoints/popup/` - Extension popup UI with HTML, TypeScript, and CSS

**Project Structure:**
- `/components` - Reusable UI components and utilities
- `/assets` - Static assets (images, icons)
- `/public` - Public assets including extension icons
- `wxt.config.ts` - WXT framework configuration
- `tsconfig.json` - Extends WXT's TypeScript configuration

**Build System:** WXT handles bundling, manifest generation, and cross-browser compatibility. The framework automatically generates the appropriate manifest.json for the target browser.

**Package Manager:** Uses Bun for fast dependency management and script execution.