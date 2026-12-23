# Starter game: Baseplate

An empty world: a baseplate and a spawn, as a new Roblox place starts. For any game that doesn't fit another template: build it on the engine from here.

Template `baseplate`, on SiteMills game framework 1.0 (release 1.0.0). [The Games Guide](../../GAMES_GUIDE.md) says how to make it your game.

## Start from it

With the CLI, in one step:

```bash
sitemills-cli game create "My Game" --template baseplate
```

Or by hand, from the files on this page:

1. Write each file below at its path, in an empty folder.
2. Import the folder as a new app: `sitemills-cli import "My Game" <folder>`.
3. Export it back into the folder: `sitemills-cli export <projectId> <folder>`. That adds the engine (`server/framework/`, `src/framework/`) and its reference, `server/framework/ENGINE.md`.

The engine isn't on this page: `sitemills.json` pins game framework 1.0, and the platform supplies it to every build.

## Files

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>My Game</title>
  <!-- SiteMills platform clients (served by the platform): window.auth, metrics -->
  <script src="/metrics-client.js"></script>
  <script src="/auth-client.js"></script>
  <!-- This game has its own install prompt (src/components/InstallPrompt.tsx), so the platform's built-in one is off. -->
  <meta name="sitemills-install-prompt" content="off">
  <link rel="icon" type="image/svg+xml" href="/assets/images/favicon/app-logo.svg">
</head>
<body>
  <div id="root"></div>
  <!-- The game. The platform build replaces this with the bundled, hashed script. -->
  <script type="module" src="/src/main.tsx"></script>
</body>
</html>
```

### `public/assets/images/favicon/app-logo.svg`

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" fill="none">
  <defs>
    <!-- Crisp Light Squircle Background Gradient -->
    <linearGradient id="smBgGrad" x1="0" y1="0" x2="512" y2="512" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#ffffff"/>
      <stop offset="100%" stop-color="#f0f9ff"/>
    </linearGradient>

    <!-- Soft Sky Ambient Glow -->
    <radialGradient id="smGlow" cx="50%" cy="48%" r="52%">
      <stop offset="0%" stop-color="#0ea5e9" stop-opacity="0.10"/>
      <stop offset="70%" stop-color="#38bdf8" stop-opacity="0.03"/>
      <stop offset="100%" stop-color="#ffffff" stop-opacity="0"/>
    </radialGradient>

    <!-- Subtle Light-Theme Squircle Border -->
    <linearGradient id="smBorderGrad" x1="0" y1="0" x2="512" y2="512" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#7dd3fc" stop-opacity="0.65"/>
      <stop offset="50%" stop-color="#cbd5e1" stop-opacity="0.55"/>
      <stop offset="100%" stop-color="#38bdf8" stop-opacity="0.45"/>
    </linearGradient>

    <!-- SiteMills Horizontal Arch Gradient -->
    <linearGradient id="smArchGrad" x1="128" y1="751" x2="892" y2="751" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#0284c7" />
      <stop offset="30%" stop-color="#0ea5e9" />
      <stop offset="50%" stop-color="#0284c7" />
      <stop offset="70%" stop-color="#0ea5e9" />
      <stop offset="100%" stop-color="#0284c7" />
    </linearGradient>

    <!-- SiteMills Upward Crossing Ribbon Gradient -->
    <linearGradient id="smUpGrad" x1="330" y1="791" x2="695" y2="195" gradientUnits="userSpaceOnUse">
      <stop offset="0%" stop-color="#0ea5e9" />
      <stop offset="40%" stop-color="#0284c7" />
      <stop offset="55%" stop-color="#0369a1" />
      <stop offset="80%" stop-color="#0ea5e9" />
      <stop offset="100%" stop-color="#38bdf8" />
    </linearGradient>

    <!-- Crossing Ribbon Depth Shadow -->
    <filter id="smRibbonShadow" x="-20%" y="-20%" width="140%" height="140%">
      <feDropShadow dx="-2" dy="4" stdDeviation="5" flood-color="#022040" flood-opacity="0.22" />
    </filter>
  </defs>

  <!-- Light Squircle Background -->
  <rect x="4" y="4" width="504" height="504" rx="124" fill="url(#smBgGrad)"/>
  <rect x="4" y="4" width="504" height="504" rx="124" fill="url(#smGlow)"/>
  <!-- Crisp Border Highlight -->
  <rect x="4" y="4" width="504" height="504" rx="124" fill="none" stroke="url(#smBorderGrad)" stroke-width="8"/>

  <!-- SiteMills Brand Mark -->
  <g transform="translate(256, 256) scale(0.44) translate(-510, -493)">
    <!-- Base Horizontal Arch -->
    <path
      d="M 128 751 C 220 588, 403 511, 510 492 C 617 511, 800 588, 892 751"
      stroke="url(#smArchGrad)"
      stroke-width="76"
      stroke-linecap="round"
      stroke-linejoin="round"
    />

    <!-- Upward Crossing Ribbon with Depth Shadow -->
    <path
      d="M 330 791 C 421 739, 488 631, 514 489 C 540 361, 608 261, 695 195"
      stroke="url(#smUpGrad)"
      stroke-width="76"
      stroke-linecap="round"
      stroke-linejoin="round"
      filter="url(#smRibbonShadow)"
    />
  </g>
</svg>
```

### `server/game/client.ts`

```ts
// The game's client script (Roblox's LocalScripts): it runs in each player's page once their player is known, for what
// only they see or do: input (UserInputService, ContextActionService), the camera, their GUIs (player.PlayerGui).
import type { ClientScript } from "../framework/index"

export const client: ClientScript = ({ player }) => {
  console.log(`playing as ${player.Name}`)
}
```

### `server/game/place.ts`

```ts
// The game's server Script: it builds the world and runs the game, as a Roblox place's server Script does. It runs on
// the server (the room, or the page when playing alone); every player sees what it builds.
import {
  CFrame,
  Color3,
  Enum,
  Instance,
  Vector3,
  type EnginePlace,
  type GameShellConfig,
} from "../framework/index"

const RUIN_ARCH_URL = "https://game-assets.sitemills.com/library/kenney/castle-kit/a2095edf1a6e/Models/GLB-format/tower-square-arch.glb"
const RUIN_PILLAR_URL = "https://game-assets.sitemills.com/library/kenney/castle-kit/a2095edf1a6e/Models/GLB-format/wall-pillar.glb"
const BANNER_URL = "https://game-assets.sitemills.com/library/kenney/castle-kit/a2095edf1a6e/Models/GLB-format/flag-banner-long.glb"
const PINE_URL = "https://game-assets.sitemills.com/library/kenney/survival-kit/816597879919/Models/GLB-format/tree.glb"
const TALL_PINE_URL = "https://game-assets.sitemills.com/library/kenney/survival-kit/816597879919/Models/GLB-format/tree-tall.glb"
const ROCK_URL = "https://game-assets.sitemills.com/library/kenney/survival-kit/816597879919/Models/GLB-format/rock-b.glb"
const CAMPFIRE_URL = "https://game-assets.sitemills.com/library/kenney/survival-kit/816597879919/Models/GLB-format/campfire-pit.glb"

export const shell: GameShellConfig = {
  title: "Sunlit Courtyard",
  subtitle: "A sunlit stone courtyard surrounded by pine woods — ready to turn into your own 3D world.",
  modes: [
    {
      id: "freeplay",
      name: "Freeplay",
      description: "Explore the courtyard together.",
      minPlayers: 1,
      maxPlayers: 12,
    },
  ],
  howToPlay: [
    "Move with WASD or the thumbstick and press Space to jump.",
    "Edit server/game/place.ts and server/game/client.ts to build your own world and rules.",
  ],
}

export const place: EnginePlace = ({ Workspace, Lighting, Players }) => {
  Lighting.ClockTime = 15
  new Instance("Sky", Lighting)

  const baseplate = new Instance("Part")
  baseplate.Name = "Baseplate"
  baseplate.Anchored = true
  baseplate.Size = new Vector3(512, 16, 512)
  baseplate.Position = new Vector3(0, -8, 0)
  baseplate.Color = Color3.fromRGB(98, 148, 76)
  baseplate.Material = Enum.Material.Grass
  baseplate.Parent = Workspace

  const plaza = new Instance("Part")
  plaza.Name = "Plaza"
  plaza.Anchored = true
  plaza.Size = new Vector3(44, 0.3, 44)
  plaza.Position = new Vector3(0, 0.15, 0)
  plaza.Color = Color3.fromRGB(168, 162, 152)
  plaza.Material = Enum.Material.Cobblestone
  plaza.Parent = Workspace

  const spawn = new Instance("SpawnLocation")
  spawn.Size = new Vector3(12, 0.6, 12)
  spawn.Position = new Vector3(0, 0.45, 0)
  spawn.Color = Color3.fromRGB(214, 206, 192)
  spawn.Material = Enum.Material.Marble
  spawn.Parent = Workspace

  const prop = (name: string, meshId: string, size: Vector3, cf: CFrame, collide = true) => {
    const m = new Instance("MeshPart")
    m.Name = name
    m.MeshId = meshId
    m.Anchored = true
    m.CanCollide = collide
    m.Size = size
    m.CFrame = cf
    m.Parent = Workspace
    return m
  }

  // Stone ruin arches, pillars, and banners framing the north side of the plaza.
  prop("NorthArch", RUIN_ARCH_URL, new Vector3(10, 11, 10), new CFrame(0, 5.5, -24))
  for (const side of [-1, 1]) {
    prop("RuinPillar", RUIN_PILLAR_URL, new Vector3(8, 11, 8), new CFrame(side * 16, 5.5, -22))
    prop("CourtyardBanner", BANNER_URL, new Vector3(0.5, 16, 4.8), new CFrame(side * 7, 8, -23).mul(CFrame.Angles(0, Math.PI / 2, 0)), false)
  }
  prop("Campfire", CAMPFIRE_URL, new Vector3(3.6, 1.4, 3.6), new CFrame(12, 0.85, 10))

  // Pines and mossy boulders ringing the clearing.
  const grove: [number, number, boolean][] = [
    [-34, -30, true], [-42, -12, false], [-36, 24, true], [-18, -42, false],
    [22, -40, true], [38, -24, false], [40, 14, true], [30, 34, false],
  ]
  grove.forEach(([x, z, tall], i) => {
    const h = tall ? 20.5 : 16.9
    prop("Pine", tall ? TALL_PINE_URL : PINE_URL, new Vector3(6.6, h, 6.3), new CFrame(x, h / 2, z).mul(CFrame.Angles(0, i * 1.1, 0)))
  })
  for (const [x, z, yaw] of [[-28, 12, 0.4], [28, -8, 1.7], [-14, 32, 2.5], [18, 28, 0.9]] as const) {
    prop("Boulder", ROCK_URL, new Vector3(10, 5, 8.7), new CFrame(x, 2.2, z).mul(CFrame.Angles(0, yaw, 0)))
  }

  Players.PlayerAdded.Connect((player) => {
    console.log(`${player.Name} joined`)
  })
}
```

### `server/game/tests.ts`

```ts
// The game's own tests: they run on every build. testGame plays the place on a test server, and each player who joins
// is a client running the game's client script, as their page does. Time passes with `await t.wait(seconds)`.
import { describe, expect, test } from "../../api/test-framework.js"
import { testGame, type BasePart, type SpawnLocation } from "../framework/index"
import { client } from "./client"
import { place } from "./place"

describe("the game", () => {
  test("a player who joins gets a character on the spawn, and their client has the world", async () => {
    const t = await testGame(place, { client })
    const ana = t.join("Ana")
    await t.wait(1)
    const spawn = t.services.Workspace.FindFirstChildOfClass("SpawnLocation") as SpawnLocation
    const root = ana.serverPlayer.Character?.FindFirstChild("HumanoidRootPart") as BasePart | undefined
    expect(root).toBeDefined()
    expect(Math.abs(root!.Position.X - spawn.Position.X)).toBeLessThanOrEqual(spawn.Size.X / 2)
    expect(ana.services.Workspace.FindFirstChild("Baseplate")).toBeDefined()
  })
})
```

### `server/rooms/game_room.ts`

```ts
import { engineRoom, type GameShellConfig } from "../framework/index"
import * as gamePlace from "../game/place"

// The game's server: a room runs the place, and each player who opens the page joins it.
const { place, shell } = gamePlace as typeof gamePlace & { shell?: GameShellConfig }
sdk.registerRoom("game", engineRoom(place, { maxPlayers: 16, shell }))
```

### `sitemills.json`

```json
{
  "schemaVersion": 1,
  "stack": "react-bundled-v1",
  "gameFramework": "1.0"
}
```

### `src/App.tsx`

```tsx
import { lazy, Suspense } from "react"
import { Route, Routes } from "react-router"

import { NotFoundPage } from "@/pages/NotFound"

// three.js and the physics are large, so the game loads as its own chunk.
const GamePage = lazy(() => import("@/pages/Game").then((module) => ({ default: module.GamePage })))

export function App() {
  return (
    <Suspense fallback={<div className="h-svh w-full bg-black" />}>
      <Routes>
        <Route path="/" element={<GamePage />} />
        <Route path="*" element={<NotFoundPage />} />
      </Routes>
    </Suspense>
  )
}
```

### `src/components/InstallPrompt.tsx`

```tsx
import { useState, useSyncExternalStore } from "react"
import { Share, X } from "lucide-react"

import { Button } from "@/components/ui/button"

/**
 * Offers to install this app on the visitor's phone. It belongs to this project: restyle it or reword it. To have no
 * install prompt, make InstallPrompt return null (src/main.tsx renders it, so keep the export). The platform shows none
 * of its own, because index.html has <meta name="sitemills-install-prompt" content="off">.
 */

/** How long a visitor who closes it isn't asked again. */
const HIDE_FOR_DAYS = 30
const CLOSED_AT_KEY = "install-prompt-closed-at"

/** window.ClientAppPWA is provided by the platform's pwa-client.js, loaded by index.html. */
type InstallApi = {
  /** "prompt": the browser can show its install dialog. "ios-share": only Safari's Share menu installs. null: neither. */
  installMethod: "prompt" | "ios-share" | null
  promptInstall: () => Promise<boolean>
}

function installApi(): InstallApi | undefined {
  return (window as unknown as { ClientAppPWA?: InstallApi }).ClientAppPWA
}

function subscribe(onChange: () => void) {
  window.addEventListener("sitemills:installchange", onChange)
  return () => window.removeEventListener("sitemills:installchange", onChange)
}

function closedRecently() {
  try {
    const closedAt = Number(localStorage.getItem(CLOSED_AT_KEY))
    return Date.now() - closedAt < HIDE_FOR_DAYS * 24 * 60 * 60 * 1000
  } catch {
    return false // storage is blocked in this browser
  }
}

export function InstallPrompt() {
  const method = useSyncExternalStore(subscribe, () => installApi()?.installMethod ?? null)
  const [closed, setClosed] = useState(closedRecently)

  if (!method || closed) return null

  const close = () => {
    setClosed(true)
    try {
      localStorage.setItem(CLOSED_AT_KEY, String(Date.now()))
    } catch {
      // storage is blocked: it stays closed until the page reloads
    }
  }

  const install = async () => {
    await installApi()?.promptInstall()
    close()
  }

  return (
    // Phones only: remove md:hidden to offer it on computers too.
    <aside
      aria-label="Install this app"
      className="fixed inset-x-4 bottom-[calc(1rem+env(safe-area-inset-bottom))] z-50 mx-auto flex max-w-md animate-in items-center gap-3 rounded-xl border bg-card p-3 text-card-foreground shadow-lg fade-in slide-in-from-bottom-4 md:hidden"
    >
      <img src="/assets/images/favicon/app-icon-192x192.png" alt="" className="size-10 shrink-0 rounded-lg" />
      <div className="min-w-0 flex-1">
        <p className="text-sm font-medium">Install this app</p>
        <p className="text-xs text-muted-foreground">
          {method === "ios-share" ? (
            <>
              Tap <Share className="inline size-3.5 align-text-bottom" aria-label="Share" />, then Add to Home Screen.
            </>
          ) : (
            "Open it from your home screen."
          )}
        </p>
      </div>
      {method === "prompt" && (
        <Button size="sm" onClick={install}>
          Install
        </Button>
      )}
      <Button variant="ghost" size="icon-sm" onClick={close} aria-label="Close">
        <X />
      </Button>
    </aside>
  )
}
```

### `src/components/ui/button.tsx`

```tsx
import * as React from "react"
import { cva, type VariantProps } from "class-variance-authority"
import { cn } from "@/lib/utils"
import { Slot } from "radix-ui"

const buttonVariants = cva(
  "inline-flex shrink-0 items-center justify-center gap-2 rounded-md text-sm font-medium whitespace-nowrap transition-all outline-none focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 disabled:pointer-events-none disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 [&_svg]:pointer-events-none [&_svg]:shrink-0 [&_svg:not([class*='size-'])]:size-4",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive:
          "bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:bg-destructive/60 dark:focus-visible:ring-destructive/40",
        outline:
          "border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:border-input dark:bg-input/30 dark:hover:bg-input/50",
        secondary:
          "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost:
          "hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-9 px-4 py-2 has-[>svg]:px-3",
        xs: "h-6 gap-1 rounded-md px-2 text-xs has-[>svg]:px-1.5 [&_svg:not([class*='size-'])]:size-3",
        sm: "h-8 gap-1.5 rounded-md px-3 has-[>svg]:px-2.5",
        lg: "h-10 rounded-md px-6 has-[>svg]:px-4",
        icon: "size-9",
        "icon-xs": "size-6 rounded-md [&_svg:not([class*='size-'])]:size-3",
        "icon-sm": "size-8",
        "icon-lg": "size-10",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

function Button({
  className,
  variant = "default",
  size = "default",
  asChild = false,
  ...props
}: React.ComponentProps<"button"> &
  VariantProps<typeof buttonVariants> & {
    asChild?: boolean
  }) {
  const Comp = asChild ? Slot.Root : "button"

  return (
    <Comp
      data-slot="button"
      data-variant={variant}
      data-size={size}
      className={cn(buttonVariants({ variant, size, className }))}
      {...props}
    />
  )
}

export { Button, buttonVariants }
```

### `src/index.css`

```css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";

@custom-variant dark (&:is(.dark *));

/* Theme tokens (shadcn/ui, neutral). Change these to restyle every component at once. */
:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --card: oklch(1 0 0);
  --card-foreground: oklch(0.145 0 0);
  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --secondary: oklch(0.97 0 0);
  --secondary-foreground: oklch(0.205 0 0);
  --muted: oklch(0.97 0 0);
  --muted-foreground: oklch(0.556 0 0);
  --accent: oklch(0.97 0 0);
  --accent-foreground: oklch(0.205 0 0);
  --destructive: oklch(0.577 0.245 27.325);
  --border: oklch(0.922 0 0);
  --input: oklch(0.922 0 0);
  --ring: oklch(0.708 0 0);
  --chart-1: oklch(0.87 0 0);
  --chart-2: oklch(0.556 0 0);
  --chart-3: oklch(0.439 0 0);
  --chart-4: oklch(0.371 0 0);
  --chart-5: oklch(0.269 0 0);
  --radius: 0.625rem;
  --sidebar: oklch(0.985 0 0);
  --sidebar-foreground: oklch(0.145 0 0);
  --sidebar-primary: oklch(0.205 0 0);
  --sidebar-primary-foreground: oklch(0.985 0 0);
  --sidebar-accent: oklch(0.97 0 0);
  --sidebar-accent-foreground: oklch(0.205 0 0);
  --sidebar-border: oklch(0.922 0 0);
  --sidebar-ring: oklch(0.708 0 0);
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  --card: oklch(0.205 0 0);
  --card-foreground: oklch(0.985 0 0);
  --popover: oklch(0.205 0 0);
  --popover-foreground: oklch(0.985 0 0);
  --primary: oklch(0.922 0 0);
  --primary-foreground: oklch(0.205 0 0);
  --secondary: oklch(0.269 0 0);
  --secondary-foreground: oklch(0.985 0 0);
  --muted: oklch(0.269 0 0);
  --muted-foreground: oklch(0.708 0 0);
  --accent: oklch(0.269 0 0);
  --accent-foreground: oklch(0.985 0 0);
  --destructive: oklch(0.704 0.191 22.216);
  --border: oklch(1 0 0 / 10%);
  --input: oklch(1 0 0 / 15%);
  --ring: oklch(0.556 0 0);
  --chart-1: oklch(0.87 0 0);
  --chart-2: oklch(0.556 0 0);
  --chart-3: oklch(0.439 0 0);
  --chart-4: oklch(0.371 0 0);
  --chart-5: oklch(0.269 0 0);
  --sidebar: oklch(0.205 0 0);
  --sidebar-foreground: oklch(0.985 0 0);
  --sidebar-primary: oklch(0.488 0.243 264.376);
  --sidebar-primary-foreground: oklch(0.985 0 0);
  --sidebar-accent: oklch(0.269 0 0);
  --sidebar-accent-foreground: oklch(0.985 0 0);
  --sidebar-border: oklch(1 0 0 / 10%);
  --sidebar-ring: oklch(0.556 0 0);
}

@theme inline {
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --color-chart-1: var(--chart-1);
  --color-chart-2: var(--chart-2);
  --color-chart-3: var(--chart-3);
  --color-chart-4: var(--chart-4);
  --color-chart-5: var(--chart-5);
  --color-sidebar: var(--sidebar);
  --color-sidebar-foreground: var(--sidebar-foreground);
  --color-sidebar-primary: var(--sidebar-primary);
  --color-sidebar-primary-foreground: var(--sidebar-primary-foreground);
  --color-sidebar-accent: var(--sidebar-accent);
  --color-sidebar-accent-foreground: var(--sidebar-accent-foreground);
  --color-sidebar-border: var(--sidebar-border);
  --color-sidebar-ring: var(--sidebar-ring);
}

@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  body {
    @apply bg-background text-foreground antialiased;
  }
}
```

### `src/lib/utils.ts`

```ts
import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

### `src/main.tsx`

```tsx
import { StrictMode } from "react"
import { createRoot } from "react-dom/client"
import { BrowserRouter } from "react-router"
import { QueryClient, QueryClientProvider } from "@tanstack/react-query"
import { Toaster } from "sonner"

import { App } from "@/App"
import { InstallPrompt } from "@/components/InstallPrompt"
import "./index.css"

const queryClient = new QueryClient()

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        <App />
        <Toaster richColors position="top-right" />
        <InstallPrompt />
      </BrowserRouter>
    </QueryClientProvider>
  </StrictMode>
)
```

### `src/pages/Game.tsx`

```tsx
import { useEffect, useRef, useState } from "react"
import RAPIER from "@dimforge/rapier3d-compat"
import { createRoom, joinRoom, joinRoomByCode, listRooms } from "@/api/room-client"
import { mountGameShell, type GameShellConfig } from "@/framework/index"
import { client } from "../../server/game/client"
import * as gamePlace from "../../server/game/place"

/**
 * The game page: opens on the game shell overlay (title screen, modes, server browser, private room codes, how to play,
 * and graphics/audio settings) backed by a live 3D preview. With `?solo` it plays alone in the page; with `?code=...`,
 * `?room=...`, or `?autojoin` it enters a room immediately. With `?debug`, `window.__game` exposes the active game view.
 */
export function GamePage() {
  const container = useRef<HTMLDivElement>(null)
  const canvas = useRef<HTMLCanvasElement>(null)
  const [booting, setBooting] = useState(true)
  const [problem, setProblem] = useState<string | null>(null)
  const shellConfig = (gamePlace as { shell?: GameShellConfig }).shell
  useEffect(() => {
    let dispose: (() => void) | null = null
    let gone = false
    void (async () => {
      await RAPIER.init()
      if (gone || !canvas.current || !container.current) return
      const shell = await mountGameShell({
        canvas: canvas.current,
        container: container.current,
        physics: RAPIER,
        place: gamePlace.place,
        client,
        shell: shellConfig,
        rooms: { joinRoom, listRooms, createRoom, joinRoomByCode },
        onError: (msg) => setProblem(msg),
        onGameChange: (g) => {
          if (g) setProblem(null)
        },
      })
      if (gone) shell.dispose()
      else {
        dispose = () => shell.dispose()
        setBooting(false)
      }
    })().catch((error: unknown) => {
      setBooting(false)
      setProblem(error instanceof Error ? error.message : String(error))
    })
    return () => {
      gone = true
      dispose?.()
    }
  }, [])
  return (
    <div ref={container} className="relative h-svh w-full select-none overflow-hidden bg-[#090d18]">
      <canvas ref={canvas} className="block h-full w-full" />
      {booting && !problem && (
        <div className="pointer-events-none absolute inset-0 z-40 flex flex-col items-center justify-center bg-[#090d18] px-6 text-center text-slate-100">
          <div className="w-full max-w-md rounded-2xl border border-slate-700/40 bg-slate-900/90 px-7 py-6 shadow-2xl">
            <h2 className="text-2xl font-extrabold tracking-tight">{shellConfig?.title || "Loading Game"}</h2>
            {shellConfig?.subtitle && <p className="mt-1.5 text-sm text-slate-400">{shellConfig.subtitle}</p>}
            <div className="mt-5 h-2 w-full overflow-hidden rounded-full bg-slate-700/40">
              <div className="h-full w-1/4 animate-pulse rounded-full bg-gradient-to-r from-sky-400 to-indigo-500" />
            </div>
            <p className="mt-3 text-xs font-medium text-slate-300">Initializing physics engine...</p>
          </div>
        </div>
      )}
      {problem && <div className="absolute inset-x-0 top-4 z-50 mx-auto w-fit max-w-[90%] rounded-lg bg-red-600 px-4 py-2 text-sm text-white">{problem}</div>}
    </div>
  )
}
```

### `src/pages/NotFound.tsx`

```tsx
import { Link } from "react-router"

import { Button } from "@/components/ui/button"

export function NotFoundPage() {
  return (
    <main className="flex min-h-svh flex-col items-center justify-center gap-4 p-6 text-center">
      <h1 className="text-4xl font-semibold tracking-tight">Page not found</h1>
      <p className="text-muted-foreground">The page you are looking for does not exist.</p>
      <Button asChild>
        <Link to="/">Go home</Link>
      </Button>
    </main>
  )
}
```
