## QUICK START — House Image Generation (Linux / WSL2)

This is the tested, working procedure to generate PNG images for every house in a map.

### 1. Install dependencies

```bash
sudo apt-get install -y \
  cmake g++ \
  libboost-system-dev libboost-thread-dev libboost-filesystem-dev \
  liblua5.1-dev libphysfs-dev libssl-dev zlib1g-dev \
  libglew-dev libopenal-dev libvorbis-dev libogg-dev libx11-dev
```

> **Important:** Use `liblua5.1-dev`, NOT `liblua5.2-dev`. The code uses Lua 5.1 APIs removed in 5.2.

### 2. Build

```bash
mkdir build && cd build
cmake .. \
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
  -DLUA_INCLUDE_DIR=/usr/include/lua5.1 \
  -DLUA_LIBRARY=/usr/lib/x86_64-linux-gnu/liblua5.1.so \
  -DUSE_STATIC_LIBS=OFF
make -j$(nproc)
```

Binary will be at `build/otclient`.

### 3. Place your server files

Replace `772` with your actual client protocol version:

```
data/things/772/Tibia.dat      ← client .dat file
data/things/772/Tibia.spr      ← client .spr file
data/things/772/items.otb      ← from server data/items/items.otb
data/map.otbm                  ← from server data/world/your_map.otbm
```

### 4. Configure auto-start in `otclientrc.lua`

Add these two functions and a scheduled call at the bottom of `otclientrc.lua`
(before the `saveMinimap` function):

```lua
function autoStartHouses()
    generateHouses(30, true)   -- true = partialLoading (required for all cities!)
end

function autoStartPrepare()
    prepareClient(772, '/things/772/items.otb', '/map.otbm', 8, 5)
end

g_dispatcher.scheduleEvent(autoStartPrepare, 3000)
```

Also add at the end of `prepareClient_action` (just before its closing `end`):

```lua
g_logger.info("Auto-starting house image generation...")
g_dispatcher.scheduleEvent(autoStartHouses, 1000)
```

> **Critical:** Use `generateHouses(30, true)` — `partialLoading = true` is **required**.
> Using `false` only generates houses for the last loaded map section (e.g. Ankrahmun/Venore)
> because `loadOtbm` calls `g_houses.clear()` on every load, wiping previous cities.
> `partialLoading = true` reloads the map section per-house, so all cities are rendered correctly.

### 5. Run

```bash
cd /path/to/otclient_mapgen
DISPLAY=:0 ./build/otclient > /tmp/otclient.log 2>&1 &
tail -f /tmp/otclient.log
```

Output images go to `exported_images/house/`.
Filename format: `{houseId}_{floor}.png`
(e.g. `517_7.png` = house ID 517, floor 7 / ground level)
