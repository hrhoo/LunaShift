# LunaShift

LunaShift is an interactive lunar mission planner built for the 2026 NASA Space Apps Challenge. Compare landing sites and dates near the Moon's south pole to see how a crater rim can block sunlight, interrupt contact with Earth, or change how long a lander's battery lasts.

## Features

- Explore lunar terrain in 3D and track the Sun and Earth relative to the local horizon.
- Simulate solar power generation, energy use, and battery charge over time.
- Find windows when the lander has a direct line of sight to Earth.
- Compare mission plans to see whether the lander can complete a science task and transmit the results.

## Tech Stack

React, TypeScript, Three.js, Vite, and Node.js.

## Getting Started

Install Node.js and npm, then run these commands from the project root.

```sh
npm install
npm run dev
```

Open [LunaShift](https://hrhoo.github.io/LunaShift/) in your browser.

To use the optional Luna assistant, set `OPENROUTER_API_KEY` in `.env.local` and restart the development server, or enter your key in Luna's API settings.

## Resources

- [NASA Space Apps Challenge Team](https://www.spaceappschallenge.org/2026/find-a-team/lunashift/?tab=details)
- [Project demonstration](https://canva.link/p3axm6laoqwdn6t)
