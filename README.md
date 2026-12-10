# TradePath — Blox Fruits Trading Guide

A beginner-first Blox Fruits trading companion demo. The goal is to help players answer **what should I trade for next?**, not just calculate a value difference.

## Demo features

- Inventory-based trade target suggestions using value bands and demand.
- A milestone route toward a chosen long-term fruit.
- A trade calculator with value-gap and demand feedback.
- A demo marketplace with seeded listings and a post form.
- A searchable fruit value list with links back to the reference source.
- Responsive layout for desktop and mobile.

## Run locally

```bash
npm install
npm run dev
```

Build with `npm run build`; the static site is written to `dist/`.

## Data and limitations

The included fruit values and demand scores are a curated snapshot checked on **11 December 2026** from [Blox Fruits Values](https://bloxfruitsvalues.com/value-list) and its item pages. The reference site describes its prices as community values, not official Roblox prices. Values and demand can change; verify them before trading. This demo does not connect to a live values API.

Fruit PNGs used in the interface are image assets linked from the reference site's trade feed. The site's own value pages are linked from the value list for verification.

Marketplace listings are sample data. New listings are stored in the current browser's `localStorage` only; they are not visible to other users. No account system, shared database, direct Roblox integration, or in-game trade execution is included in this demo.

TradePath is a fan-made project and is not affiliated with Roblox Corporation, Gamer Robot Inc., or the Blox Fruits Values website.
