# Bengaluru Cookie Shop Tycoon

A browser game about running a small cookie shop in Bengaluru. You start with **€100** and have 30 days to grow the business without letting your customers down.

**Live demo:** [bengaluru-cookie-shop.vercel.app](https://bengaluru-cookie-shop.vercel.app/)

## How to play

- Choose between three cookie recipes with different ingredient costs and suggested prices.
- Set a daily batch size, price, and advertising budget.
- Use the demand estimate to plan each day, while keeping spending within your available cash.
- Buy a better oven, a larger storefront, or improved advertising.
- See sales, revenue, expenses, profit, remaining cash, and customer satisfaction after each day.
- Watch animated customers visit the shop and review the [first-time player FAQ](https://bengaluru-cookie-shop.vercel.app/faq.html).

Sales can’t exceed either demand or the cookies you baked. At closing, the game shows the day’s numbers and explains how your price and stock affected customer satisfaction.

## How the shop simulation works

The shop economy uses straightforward JavaScript rules. Demand changes with price, advertising, the season, and upgrades. Sales are limited to the smaller of demand and available stock. Satisfaction stays between 0 and 100 and changes based on the price you set and how many interested customers you can serve.

The game itself doesn’t use an AI model or call an external API. I kept the rules visible in the code so the results are predictable and easy to check.

## How I used AI while building it

I used Codex and Luna 6 during development to help plan, implement, and review the game.

- I split three features across agents working in separate Git worktrees: cookie types, shop upgrades, and a visual refresh. I reviewed the results and brought the cookie types and upgrades into the main game. The visual-refresh agent’s changes stayed separate.
- I compared two color directions before choosing Karnataka Sunset for the game. I reviewed and approved the direction before it went into the main project.
- I checked the game’s calculations, cash limits, inventory cap, animation, and day-to-day progression in the browser.
- I also made a reusable `game-tester` skill for future browser games. It checks launch, controls, calculations, spending, inventory, animation, and turn progression, then reports problems without editing the game. It’s a development aid, not part of the game itself.

I used AI to help with development and review; the game’s economy and customer satisfaction are rule-based, not AI-generated.

## Built with

- HTML
- CSS
- Vanilla JavaScript
- GitHub and Vercel for source control and hosting

There are no package dependencies or build step.

## Run locally

Clone the repository and open `index.html` in a modern browser. To use a local web server instead, run this in the project directory:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000). The FAQ is available at `/faq.html`.

## Deployment

The `main` branch is connected to Vercel. New commits to `main` trigger a production deployment.
