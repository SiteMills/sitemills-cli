# Starter game: Theme park tycoon

A top-down stylized park & coaster builder on createGridBuilder, buildSupports, sampleTrackPath, and mountTopDownCamera: build paths, stalls, fountains, trees, and elevated coaster tracks with full-height ground supports, earn passive cash, watch a 3-car coaster glide along its loop, and manage wandering guests on desktop and touch.

Template `tycoon`, on SiteMills game framework 1.0 (release 1.0.0). [The Games Guide](../../GAMES_GUIDE.md) says how to make it your game.

## Start from it

With the CLI, in one step:

```bash
sitemills-cli game create "My Game" --template tycoon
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
// Theme Park Tycoon client:
// - Desktop + mobile top-down camera (`mountTopDownCamera`: WASD/Arrows pan, scroll zoom, right-drag orbit, 1-finger touch pan).
// - Clear top status bar (Cash, Income/min, Guests, Elevation level, live feedback toast) and clean bottom build toolbar.
// - Live translucent build ghost snapped to the grid under mouse hover, Q to rotate 90°, [ / ] or Level +/- for elevation.
// - On a gamepad (mountTopDownCamera: the left stick pans, the right stick zooms and orbits, A builds at the reticle):
//   LB and RB choose what to build, Y rotates, and the D-pad's up and down raise and lower it. The ghost follows the
//   reticle at the view's centre while a gamepad is what the player uses.

import {
  BUILDER_ACTION_REMOTE,
  BUILDER_STATUS_REMOTE,
  CFrame,
  Color3,
  Enum,
  Instance,
  UDim,
  UDim2,
  Vector2,
  Vector3,
  cellToWorld,
  mountTopDownCamera,
  normalizeRotation,
  worldToCell,
  type ClientScript,
  type InputObject,
  type RemoteEvent,
  type TextButton,
} from "../framework/index"

const CELL_SIZE = 8
const ELEVATION_STEP = 4

type ToolEntry = { id: string; label: string; color: Color3; elevated?: boolean }

const TOOLS: ToolEntry[] = [
  { id: "inspect", label: "Inspect", color: Color3.fromRGB(59, 130, 246) },
  { id: "path", label: "Path $20", color: Color3.fromRGB(168, 132, 92) },
  { id: "stall", label: "Stall $250", color: Color3.fromRGB(234, 88, 12) },
  { id: "fountain", label: "Fountain $180", color: Color3.fromRGB(14, 165, 233) },
  { id: "track", label: "Track $120", color: Color3.fromRGB(37, 99, 235), elevated: true },
  { id: "tree", label: "Tree $40", color: Color3.fromRGB(22, 163, 74) },
  { id: "remove", label: "Remove", color: Color3.fromRGB(220, 38, 38) },
]

export const client: ClientScript = (env) => {
  const { player, Workspace, ReplicatedStorage, UserInputService, ContextActionService, RunService } = env
  const actionRemote = ReplicatedStorage.FindFirstChild(BUILDER_ACTION_REMOTE) as RemoteEvent
  const statusRemote = ReplicatedStorage.FindFirstChild(BUILDER_STATUS_REMOTE) as RemoteEvent

  let activeTool = "stall"
  let rotation = 0
  let level = 0
  let statusText = "Click or tap the park to build"
  let statusUntil = 0

  // Translucent snapped placement ghost
  const ghost = new Instance("Part")
  ghost.Name = "BuildGhost"
  ghost.Anchored = true
  ghost.CanCollide = false
  ghost.CanQuery = false
  ghost.CanTouch = false
  ghost.Transparency = 0.55
  ghost.Material = Enum.Material.Neon
  ghost.Color = Color3.fromRGB(74, 222, 128)
  ghost.Size = new Vector3(CELL_SIZE * 0.9, 1.2, CELL_SIZE * 0.9)
  ghost.Position = new Vector3(0, -50, 0)
  ghost.Parent = Workspace

  // Build ScreenGui: clean top telemetry bar + bottom build toolbar (safe margin above Menu pill)
  const hud = new Instance("ScreenGui")
  hud.Name = "TycoonHud"
  hud.ResetOnSpawn = false
  hud.Parent = player.PlayerGui

  const topBar = new Instance("Frame", hud)
  topBar.Name = "TopStats"
  topBar.AnchorPoint = new Vector2(0.5, 0)
  topBar.Position = new UDim2(0.5, 0, 0, 12)
  topBar.Size = UDim2.fromOffset(520, 42)
  topBar.BackgroundColor3 = Color3.fromRGB(15, 23, 42)
  topBar.BackgroundTransparency = 0.16
  topBar.BorderSizePixel = 0
  new Instance("UICorner", topBar).CornerRadius = new UDim(0, 12)

  const statsLabel = new Instance("TextLabel", topBar)
  statsLabel.Name = "StatsText"
  statsLabel.Size = UDim2.fromScale(1, 1)
  statsLabel.BackgroundTransparency = 1
  statsLabel.Font = Enum.Font.GothamBold
  statsLabel.TextSize = 15
  statsLabel.TextColor3 = Color3.fromRGB(248, 250, 252)
  statsLabel.Text = "$2,500 · +$0/min · Guests: 6"

  const toast = new Instance("TextLabel", hud)
  toast.Name = "StatusToast"
  toast.AnchorPoint = new Vector2(0.5, 0)
  toast.Position = new UDim2(0.5, 0, 0, 60)
  toast.Size = UDim2.fromOffset(320, 30)
  toast.BackgroundColor3 = Color3.fromRGB(15, 23, 42)
  toast.BackgroundTransparency = 0.25
  toast.BorderSizePixel = 0
  toast.Font = Enum.Font.GothamMedium
  toast.TextSize = 13
  toast.TextColor3 = Color3.fromRGB(186, 230, 253)
  toast.Text = statusText
  new Instance("UICorner", toast).CornerRadius = new UDim(0, 10)

  const bar = new Instance("Frame", hud)
  bar.Name = "BuildBar"
  bar.AnchorPoint = new Vector2(0.5, 1)
  bar.Position = new UDim2(0.5, 0, 1, -18)
  bar.Size = UDim2.fromOffset(740, 50)
  bar.BackgroundColor3 = Color3.fromRGB(15, 23, 42)
  bar.BackgroundTransparency = 0.18
  bar.BorderSizePixel = 0
  new Instance("UICorner", bar).CornerRadius = new UDim(0, 14)

  const list = new Instance("UIListLayout", bar)
  list.FillDirection = Enum.FillDirection.Horizontal
  list.HorizontalAlignment = Enum.HorizontalAlignment.Center
  list.VerticalAlignment = Enum.VerticalAlignment.Center
  list.Padding = new UDim(0, 6)

  const toolButtons = new Map<string, TextButton>()
  const refreshButtons = () => {
    for (const [id, btn] of toolButtons) {
      btn.BackgroundTransparency = id === activeTool ? 0 : 0.35
    }
    rotBtn.Text = `Rot ${rotation}°`
    lvlBtn.Text = `Lvl ${level}`
  }

  for (const entry of TOOLS) {
    const btn = new Instance("TextButton", bar)
    btn.Name = `Tool_${entry.id}`
    btn.Size = UDim2.fromOffset(82, 36)
    btn.BackgroundColor3 = entry.color
    btn.BorderSizePixel = 0
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Text = entry.label
    new Instance("UICorner", btn).CornerRadius = new UDim(0, 9)
    btn.Activated.Connect(() => {
      activeTool = entry.id
      if (!entry.elevated) level = 0
      refreshButtons()
    })
    toolButtons.set(entry.id, btn)
  }

  const rotBtn = new Instance("TextButton", bar)
  rotBtn.Name = "RotateBtn"
  rotBtn.Size = UDim2.fromOffset(66, 36)
  rotBtn.BackgroundColor3 = Color3.fromRGB(51, 65, 85)
  rotBtn.BorderSizePixel = 0
  rotBtn.Font = Enum.Font.GothamBold
  rotBtn.TextSize = 12
  rotBtn.TextColor3 = Color3.fromRGB(248, 250, 252)
  rotBtn.Text = "Rot 0°"
  new Instance("UICorner", rotBtn).CornerRadius = new UDim(0, 9)
  rotBtn.Activated.Connect(() => {
    rotation = normalizeRotation(rotation + 90)
    refreshButtons()
  })

  const lvlBtn = new Instance("TextButton", bar)
  lvlBtn.Name = "LevelBtn"
  lvlBtn.Size = UDim2.fromOffset(58, 36)
  lvlBtn.BackgroundColor3 = Color3.fromRGB(51, 65, 85)
  lvlBtn.BorderSizePixel = 0
  lvlBtn.Font = Enum.Font.GothamBold
  lvlBtn.TextSize = 12
  lvlBtn.TextColor3 = Color3.fromRGB(248, 250, 252)
  lvlBtn.Text = "Lvl 0"
  new Instance("UICorner", lvlBtn).CornerRadius = new UDim(0, 9)
  lvlBtn.Activated.Connect(() => {
    level = (level + 1) % 5
    refreshButtons()
  })

  refreshButtons()

  statusRemote.OnClientEvent.Connect((raw) => {
    if (!raw || typeof raw !== "object") return
    const msg = (raw as { message?: unknown }).message
    if (typeof msg === "string" && msg) {
      statusText = msg
      statusUntil = Workspace.GetServerTimeNow() + 3.5
    }
  })

  const cam = mountTopDownCamera(env, {
    focus: new Vector3(4, 0, 8),
    zoom: 76,
    minZoom: 26,
    maxZoom: 150,
    bounds: { minX: -95, maxX: 95, minZ: -95, maxZ: 95 },
    qeRotate: false,
    onTap: (_x, _y, hit) => {
      if (!hit || activeTool === "inspect") return
      const { gx, gz } = worldToCell(hit.position, CELL_SIZE)
      if (activeTool === "remove") {
        actionRemote.FireServer("remove", { gx, gz })
      } else {
        actionRemote.FireServer("place", { itemId: activeTool, gx, gz, level, rotation })
      }
    },
  })

  let mouseX = 0
  let mouseY = 0
  UserInputService.InputChanged.Connect((input: InputObject) => {
    if (input.UserInputType === Enum.UserInputType.MouseMovement) {
      mouseX = input.Position.X
      mouseY = input.Position.Y
    }
  })
  UserInputService.InputBegan.Connect((input: InputObject, processed: boolean) => {
    if (processed) return
    if (input.KeyCode === Enum.KeyCode.Q) {
      rotation = normalizeRotation(rotation + 90)
      refreshButtons()
    } else if (input.KeyCode === Enum.KeyCode.RightBracket) {
      level = Math.min(6, level + 1)
      refreshButtons()
    } else if (input.KeyCode === Enum.KeyCode.LeftBracket) {
      level = Math.max(0, level - 1)
      refreshButtons()
    }
  })

  // A gamepad's buttons for the build bar, bound as an action (so they're the game's, not the hotbar's).
  ContextActionService.BindAction(
    "PadBuild",
    (_name, state, input) => {
      if (state !== Enum.UserInputState.Begin) return
      const key = input.KeyCode
      if (key === Enum.KeyCode.ButtonL1 || key === Enum.KeyCode.ButtonR1) {
        const at = TOOLS.findIndex((t) => t.id === activeTool)
        const next = TOOLS[(at + (key === Enum.KeyCode.ButtonR1 ? 1 : -1) + TOOLS.length) % TOOLS.length]
        activeTool = next.id
        if (!next.elevated) level = 0
      } else if (key === Enum.KeyCode.ButtonY) rotation = normalizeRotation(rotation + 90)
      else if (key === Enum.KeyCode.DPadUp) level = Math.min(6, level + 1)
      else if (key === Enum.KeyCode.DPadDown) level = Math.max(0, level - 1)
      refreshButtons()
    },
    false,
    Enum.KeyCode.ButtonL1,
    Enum.KeyCode.ButtonR1,
    Enum.KeyCode.ButtonY,
    Enum.KeyCode.DPadUp,
    Enum.KeyCode.DPadDown,
  )

  RunService.RenderStepped.Connect(() => {
    const onPad = UserInputService.PreferredInput === Enum.PreferredInput.Gamepad
    const cash = Number(player.GetAttribute("Cash") ?? 2500)
    const income = Number(Workspace.GetAttribute("ParkIncomePerMin") ?? 0)
    const guests = Number(Workspace.GetAttribute("GuestCount") ?? 0)
    const built = Number(Workspace.GetAttribute("BuiltCount") ?? 0)
    statsLabel.Text = `$${cash.toLocaleString()}  ·  +$${income}/min  ·  Guests: ${guests}  ·  Built: ${built}`
    const hints = onPad ? "LB / RB Item  ·  Y Rotate  ·  D-pad Height" : "Q Rotate  ·  [ / ] Height"
    toast.Text = Workspace.GetServerTimeNow() < statusUntil ? statusText : `Mode: ${activeTool.toUpperCase()}  ·  ${hints}`

    // Where the ghost goes: under the mouse, or with a gamepad at the reticle (the view's centre).
    const viewport = Workspace.CurrentCamera.ViewportSize
    const [x, y] = onPad ? [viewport.X / 2, viewport.Y / 2] : [mouseX, mouseY]
    if (activeTool === "inspect" || (x === 0 && y === 0)) {
      ghost.Transparency = 1
      return
    }
    const hit = cam.pick(x, y, [ghost])
    if (!hit) {
      ghost.Transparency = 1
      return
    }
    const { gx, gz } = worldToCell(hit.position, CELL_SIZE)
    const worldPos = cellToWorld(gx, gz, CELL_SIZE, level * ELEVATION_STEP + 0.6)
    ghost.Transparency = 0.52
    ghost.Color = activeTool === "remove" ? Color3.fromRGB(248, 113, 113) : Color3.fromRGB(74, 222, 128)
    ghost.CFrame = new CFrame(worldPos.X, worldPos.Y, worldPos.Z).mul(CFrame.Angles(0, (rotation * Math.PI) / 180, 0))
  })
}
```

### `server/game/place.ts`

```ts
// Theme Park & Coaster Tycoon starter template:
// - Uses `createGridBuilder`, `buildSupports`, `sampleTrackPath`, `advanceCoasterSpeed`, and `mountTopDownCamera`.
// - Starts with a working entrance plaza, food stalls, fountain, wandering animated guests, and a live roller coaster
//   loop with full-height ground supports and a gliding 3-car train.
// - Players build paths, stalls, fountains, trees, and elevated coaster track pieces (or remove for a 75% refund) on
//   both desktop (click + WASD + Q rotate) and mobile (1-finger pan + short tap to build).

import {
  CFrame,
  Color3,
  Enum,
  Instance,
  Vector3,
  advanceCoasterSpeed,
  buildSupports,
  createGridBuilder,
  modelCharacter,
  sampleTrackPath,
  type BasePart,
  type EnginePlace,
  type GameShellConfig,
  type Humanoid,
  type Model,
  type Part,
} from "../framework/index"

const GUEST_URL = "https://game-assets.sitemills.com/library/kenney/mini-dungeon/0b0b44e6d2bc/Models/GLB-format/character-human.glb"
const STALL_URL = "https://game-assets.sitemills.com/library/kenney/fantasy-town-kit/d842ff2cf531/Models/GLB-format/stall-red.glb"
const FOUNTAIN_URL = "https://game-assets.sitemills.com/library/kenney/fantasy-town-kit/d842ff2cf531/Models/GLB-format/fountain-round.glb"
const TREE_URL = "https://game-assets.sitemills.com/library/kenney/city-kit-suburban/61b19bfc1b12/Models/GLB-format/tree-large.glb"
const LAMP_URL = "https://game-assets.sitemills.com/library/kenney/city-kit-roads/b142988f78f7/Models/GLB-format/light-curved.glb"
const TOWER_BASE_URL = "https://game-assets.sitemills.com/library/kenney/castle-kit/a2095edf1a6e/Models/GLB-format/tower-square-base.glb"
const TOWER_ROOF_URL = "https://game-assets.sitemills.com/library/kenney/castle-kit/a2095edf1a6e/Models/GLB-format/tower-square-roof.glb"
const BANNER_URL = "https://game-assets.sitemills.com/library/kenney/castle-kit/a2095edf1a6e/Models/GLB-format/flag-banner-long.glb"
const COIN_SOUND_URL = "https://game-assets.sitemills.com/library/kenney/rpg-audio/367ea9e4cb91/Audio/handleCoins.ogg"

export const shell: GameShellConfig = {
  title: "Sunbeam Park Tycoon",
  subtitle: "Design a thriving stylized theme park with food stalls, scenic plazas, elevated coaster tracks, and live guests.",
  modes: [
    {
      id: "sandbox-park",
      name: "Park Builder",
      description: "Build solo or co-op with shared park income and live guests.",
      minPlayers: 1,
      maxPlayers: 6,
      solo: true,
    },
    {
      id: "coop-park",
      name: "Co-op Online",
      description: "Build a theme park together in a shared room.",
      minPlayers: 1,
      maxPlayers: 6,
    },
  ],
  howToPlay: [
    "Choose an item from the bottom build bar (Path, Food Stall, Fountain, Tree, or Elevated Track) and click or tap the park grid to place it.",
    "Press Q to rotate pieces 90°, press [ / ] or Level +/- to raise tracks onto full-height steel supports, and select Remove to bulldoze for a 75% refund.",
    "Stalls and attractions generate passive cash every 5 seconds while animated guests stroll around your park.",
  ],
  controls: [
    { keys: "WASD / Drag", action: "Pan camera (1-finger drag on phone)", gamepad: "Thumbstick1" },
    { keys: "Wheel / RMB", action: "Zoom & orbit camera", gamepad: "Thumbstick2" },
    { keys: "Build bar", action: "Choose what to build", gamepad: "ButtonL1 / ButtonR1" },
    { keys: "Click / Tap", action: "Place or remove selected item", gamepad: "ButtonA (at the reticle)" },
    { keys: "Q", action: "Rotate piece 90°", gamepad: "ButtonY" },
    { keys: "[ / ]", action: "Lower / raise elevation level", gamepad: "DPadDown / DPadUp" },
    { keys: "Esc", action: "Pause & settings", gamepad: "ButtonStart" },
  ],
  preview: { position: [56, 46, 62], lookAt: [0, 4, -4], orbitSpeed: 0.08 },
}

export const place: EnginePlace = (env) => {
  const { Workspace, Players, Lighting, RunService, task } = env
  Players.CharacterAutoLoads = false

  // Bright cheerful midday lighting
  Lighting.ClockTime = 13.5
  new Instance("Sky", Lighting)

  // Park meadow + fenced buildable lot
  const meadow = new Instance("Part")
  meadow.Name = "Meadow"
  meadow.Anchored = true
  meadow.Size = new Vector3(360, 2, 360)
  meadow.Position = new Vector3(0, -1, 0)
  meadow.Color = Color3.fromRGB(98, 196, 108)
  meadow.Material = Enum.Material.Grass
  meadow.Parent = Workspace

  // Perimeter low white park wall
  const wallHalf = 68
  for (const [x, z, w, d] of [
    [0, -wallHalf, wallHalf * 2, 1.5],
    [0, wallHalf, wallHalf * 2, 1.5],
    [-wallHalf, 0, 1.5, wallHalf * 2],
    [wallHalf, 0, 1.5, wallHalf * 2],
  ] as const) {
    // Leave entrance gap at south wall (+Z)
    if (z === wallHalf) {
      for (const side of [-1, 1]) {
        const seg = new Instance("Part")
        seg.Anchored = true
        seg.Size = new Vector3(wallHalf - 10, 3, 1.5)
        seg.Position = new Vector3(side * (wallHalf * 0.5 + 5), 1.5, z)
        seg.Color = Color3.fromRGB(241, 245, 249)
        seg.Material = Enum.Material.SmoothPlastic
        seg.Parent = Workspace
      }
      continue
    }
    const wall = new Instance("Part")
    wall.Anchored = true
    wall.Size = new Vector3(w, 3, d)
    wall.Position = new Vector3(x, 1.5, z)
    wall.Color = Color3.fromRGB(241, 245, 249)
    wall.Material = Enum.Material.SmoothPlastic
    wall.Parent = Workspace
  }

  // Park entrance gate archway at (0, 0, 68)
  const gate = new Instance("Model")
  gate.Name = "ParkEntrance"
  for (const side of [-8, 8]) {
    const base = new Instance("MeshPart", gate)
    base.MeshId = TOWER_BASE_URL
    base.Anchored = true
    base.Size = new Vector3(7, 8, 7)
    base.Position = new Vector3(side, 4, wallHalf)
    const roof = new Instance("MeshPart", gate)
    roof.MeshId = TOWER_ROOF_URL
    roof.Anchored = true
    roof.Size = new Vector3(7.5, 7, 7.5)
    roof.Position = new Vector3(side, 11.5, wallHalf)
  }
  const arch = new Instance("Part", gate)
  arch.Anchored = true
  arch.Size = new Vector3(16, 2.6, 3)
  arch.Position = new Vector3(0, 8.8, wallHalf)
  arch.Color = Color3.fromRGB(251, 191, 36)
  arch.Material = Enum.Material.SmoothPlastic
  const banner = new Instance("MeshPart", gate)
  banner.MeshId = BANNER_URL
  banner.Anchored = true
  banner.CanCollide = false
  banner.Size = new Vector3(0.5, 6, 3)
  banner.CFrame = new CFrame(0, 6, wallHalf + 1.8).mul(CFrame.Angles(0, Math.PI / 2, 0))
  gate.Parent = Workspace

  const cashChime = new Instance("Sound", Workspace)
  cashChime.Name = "CashChime"
  cashChime.SoundId = COIN_SOUND_URL
  cashChime.Volume = 0.35

  // Server-authoritative grid builder with automatic ground-reaching supports on elevated tracks
  const builder = createGridBuilder(env, {
    cellSize: 8,
    elevationStep: 4,
    groundY: 0,
    bounds: { minX: -8, maxX: 7, minZ: -8, maxZ: 7 },
    maxLevel: 6,
    startingCash: 2500,
    items: [
      {
        id: "path",
        name: "Park Path",
        category: "Paths",
        cost: 20,
        size: [8, 0.35, 8],
        color: Color3.fromRGB(218, 214, 206),
      },
      {
        id: "stall",
        name: "Food Stall",
        category: "Stalls",
        cost: 250,
        incomePerMinute: 120,
        meshId: STALL_URL,
        size: [6.4, 6.2, 6.4],
      },
      {
        id: "fountain",
        name: "Plaza Fountain",
        category: "Scenery",
        cost: 180,
        incomePerMinute: 45,
        meshId: FOUNTAIN_URL,
        size: [6.8, 4.6, 6.8],
      },
      {
        id: "tree",
        name: "Park Tree",
        category: "Scenery",
        cost: 40,
        incomePerMinute: 10,
        meshId: TREE_URL,
        size: [5.5, 9.5, 5.5],
      },
      {
        id: "lamp",
        name: "Park Lamp",
        category: "Scenery",
        cost: 35,
        incomePerMinute: 5,
        meshId: LAMP_URL,
        size: [2.2, 7.5, 2.2],
      },
      {
        id: "track",
        name: "Coaster Track",
        category: "Coaster",
        cost: 120,
        incomePerMinute: 60,
        allowElevation: true,
        autoSupports: { width: 0.7, color: Color3.fromRGB(96, 125, 165) },
        build: (ctx) => {
          const seg = new Instance("Model")
          seg.Name = "CoasterTrack"
          const spine = new Instance("Part", seg)
          spine.Name = "Spine"
          spine.Anchored = true
          spine.Size = new Vector3(2.8, 0.7, ctx.cellSize)
          spine.CFrame = ctx.cframe.mul(new CFrame(0, 0.5, 0))
          spine.Color = Color3.fromRGB(59, 130, 246)
          spine.Material = Enum.Material.Metal
          for (const side of [-1.1, 1.1]) {
            const rail = new Instance("Part", seg)
            rail.Anchored = true
            rail.CanCollide = false
            rail.Size = new Vector3(0.32, 0.32, ctx.cellSize)
            rail.CFrame = ctx.cframe.mul(new CFrame(side, 0.95, 0))
            rail.Color = Color3.fromRGB(147, 197, 253)
            rail.Material = Enum.Material.Metal
          }
          seg.PrimaryPart = spine
          return seg
        },
      },
    ],
    onPlaced: (_rec, player) => {
      if (player) cashChime.Play()
    },
  })

  // Seed starter central plaza & paths using the same builder so players can extend or remove them seamlessly
  for (let gz = 7; gz >= -1; gz--) {
    builder.place({ itemId: "path", gx: 0, gz, free: true })
  }
  for (const [gx, gz] of [[-1, 2], [1, 2], [-2, 2], [2, 2], [-1, 0], [1, 0]] as const) {
    builder.place({ itemId: "path", gx, gz, free: true })
  }
  builder.place({ itemId: "stall", gx: -2, gz: 1, rotation: 90, free: true })
  builder.place({ itemId: "stall", gx: 2, gz: 1, rotation: 270, free: true })
  builder.place({ itemId: "fountain", gx: -2, gz: 3, free: true })
  builder.place({ itemId: "tree", gx: -4, gz: 4, free: true })
  builder.place({ itemId: "tree", gx: 4, gz: 4, free: true })
  builder.place({ itemId: "tree", gx: -5, gz: -2, free: true })
  builder.place({ itemId: "lamp", gx: 1, gz: 4, free: true })
  builder.place({ itemId: "lamp", gx: -1, gz: 4, free: true })

  // Built-in running stylized roller coaster loop in the north-east quadrant with full-height ground supports
  const coasterWaypoints = [
    new Vector3(16, 3.5, -14),
    new Vector3(16, 18, -42),
    new Vector3(36, 22, -52),
    new Vector3(52, 10, -40),
    new Vector3(48, 14, -18),
    new Vector3(34, 6, -8),
  ]
  const coasterPath = sampleTrackPath(coasterWaypoints, { closed: true, subdivisions: 12, bankFactor: 0.45 })
  const coasterModel = new Instance("Model")
  coasterModel.Name = "SunbeamCoaster"
  coasterModel.Parent = Workspace

  const segStep = 5.5
  const segCount = Math.max(12, Math.round(coasterPath.length / segStep))
  for (let i = 0; i < segCount; i++) {
    const d0 = (i / segCount) * coasterPath.length
    const d1 = ((i + 1) / segCount) * coasterPath.length
    const s0 = coasterPath.sampleAt(d0)
    const s1 = coasterPath.sampleAt(d1)
    const mid = s0.position.Lerp(s1.position, 0.5)
    const span = s1.position.sub(s0.position).Magnitude + 0.35
    const segPart = new Instance("Part", coasterModel)
    segPart.Name = `Rail_${i}`
    segPart.Anchored = true
    segPart.Size = new Vector3(2.8, 0.75, span)
    segPart.CFrame = new CFrame(mid, s1.position)
    segPart.Color = i % 2 === 0 ? Color3.fromRGB(59, 130, 246) : Color3.fromRGB(96, 165, 250)
    segPart.Material = Enum.Material.Metal
    // Full-height steel pillar every 2nd segment extending cleanly into the grass
    if (i % 2 === 0) {
      buildSupports(segPart, Workspace, { groundY: 0, width: 0.65, embed: 0.6, color: Color3.fromRGB(71, 85, 105) })
    }
  }

  // 3-car bright red coaster train gliding smoothly along the spline
  const cars: Part[] = []
  for (let i = 0; i < 3; i++) {
    const car = new Instance("Part", coasterModel)
    car.Name = `CoasterCar_${i + 1}`
    car.Anchored = true
    car.CanCollide = false
    car.Size = new Vector3(2.5, 1.5, 3.4)
    car.Color = i === 0 ? Color3.fromRGB(239, 68, 68) : Color3.fromRGB(249, 115, 22)
    car.Material = Enum.Material.SmoothPlastic
    cars.push(car)
  }

  let trainDist = 0
  let trainSpeed = 16
  RunService.Heartbeat.Connect((dt: number) => {
    const lead = coasterPath.sampleAt(trainDist)
    trainSpeed = advanceCoasterSpeed(trainSpeed, lead.slope, dt, { gravity: 44, minLiftSpeed: 13, maxSpeed: 68 })
    trainDist = (trainDist + trainSpeed * dt) % coasterPath.length
    for (let i = 0; i < cars.length; i++) {
      const sample = coasterPath.sampleAt(trainDist - i * 3.8)
      cars[i].CFrame = sample.cframe.mul(new CFrame(0, 1.15, 0))
    }
  })

  // Animated park guests strolling between plaza waypoints
  const guestSpots = [
    new Vector3(4, 1, 52),
    new Vector3(4, 1, 20),
    new Vector3(-12, 1, 18),
    new Vector3(16, 1, 18),
    new Vector3(4, 1, -4),
    new Vector3(-12, 1, 28),
  ]
  const guests: Model[] = []
  for (let i = 0; i < 6; i++) {
    const guest = modelCharacter(`Guest-${i + 1}`, GUEST_URL, { idle: "idle", walk: "walk", run: "sprint" }, { height: 4.4 })
    const hum = guest.FindFirstChildOfClass("Humanoid") as Humanoid
    hum.WalkSpeed = 9
    hum.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
    const start = guestSpots[i % guestSpots.length]
    guest.PivotTo(new CFrame(start.X, 3.5, start.Z))
    guest.Parent = Workspace
    guests.push(guest)
    task.spawn(async () => {
      let idx = (i + 1) % guestSpots.length
      while (!guest.isDestroyed && hum.Health > 0) {
        hum.MoveTo(guestSpots[idx])
        await task.wait(4 + (i % 3))
        idx = (idx + 1) % guestSpots.length
      }
    })
  }
  Workspace.SetAttribute("GuestCount", guests.length)
  // Keep coaster train position exposed for tests / HUD telemetry
  RunService.Heartbeat.Connect(() => {
    const leadCar = cars[0] as BasePart
    Workspace.SetAttribute("CoasterX", Math.round(leadCar.Position.X * 10) / 10)
    Workspace.SetAttribute("CoasterSpeed", Math.round(trainSpeed))
  })
}
```

### `server/game/tests.ts`

```ts
// Interactive playtest assertions for the Theme Park Tycoon template:
// verifies starter park & coaster train movement, building stalls deducts cash and increases income,
// elevated coaster tracks generate full-height ground supports, and bulldozing refunds cash cleanly.

import { describe, expect, test } from "../../api/test-framework.js"
import { BUILDER_ACTION_REMOTE, testGame, type BasePart, type RemoteEvent } from "../framework/index"
import { client } from "./client"
import { place } from "./place"

describe("the tycoon park", () => {
  test("coaster glides along loop, placing stalls/elevated tracks updates cash & supports, and removing refunds cash", async () => {
    const t = await testGame(place, { client })
    const ana = t.join("Ana")
    await t.wait(0.4)

    const initialCash = Number(ana.serverPlayer.GetAttribute("Cash"))
    expect(initialCash).toBe(2500)

    // Coaster train visibly advances along the spline over time.
    const startX = Number(t.services.Workspace.GetAttribute("CoasterX"))
    await t.wait(0.8)
    const nextX = Number(t.services.Workspace.GetAttribute("CoasterX"))
    expect(Math.abs(nextX - startX)).toBeGreaterThan(0.5)

    // Client places a Food Stall ($250) on an open grid cell -> deducts cash and raises income.
    const action = ana.services.ReplicatedStorage.FindFirstChild(BUILDER_ACTION_REMOTE) as RemoteEvent
    const incomeBefore = Number(t.services.Workspace.GetAttribute("ParkIncomePerMin"))
    action.FireServer("place", { itemId: "stall", gx: -4, gz: -4, level: 0, rotation: 0 })
    await t.wait(0.25)
    expect(Number(ana.serverPlayer.GetAttribute("Cash"))).toBe(2250)
    expect(Number(t.services.Workspace.GetAttribute("ParkIncomePerMin"))).toBe(incomeBefore + 120)

    // Client places an elevated Coaster Track ($120) at level 3 -> generates full-height _Supports reaching ground.
    action.FireServer("place", { itemId: "track", gx: -5, gz: -5, level: 3, rotation: 0 })
    await t.wait(0.25)
    expect(Number(ana.serverPlayer.GetAttribute("Cash"))).toBe(2130)
    const built = t.services.Workspace.FindFirstChild("BuiltStructures")!
    const tracks = built.GetChildren().filter((c) => c.GetAttribute("ItemId") === "track")
    expect(tracks.length).toBe(1)
    const supports = tracks[0].FindFirstChild("_Supports")
    expect(supports !== undefined).toBe(true)
    const pillar = supports!.GetChildren()[0] as BasePart
    expect(pillar.Position.Y - pillar.Size.Y * 0.5).toBeLessThan(0.1)

    // Removing the stall refunds 75% ($188 -> $2318).
    action.FireServer("remove", { gx: -4, gz: -4 })
    await t.wait(0.25)
    expect(Number(ana.serverPlayer.GetAttribute("Cash"))).toBe(2318)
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
