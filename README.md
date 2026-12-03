# Milky Essentials 0.3 - Minecraft 1.21.11 (Fabric, Yarn)

Build: copy gradlew + gradle/ from the Fabric example mod, fill the CHANGE_ME values in gradle.properties
(https://fabricmc.net/develop), then `./gradlew build` with JDK 21. Jar: build/libs/.
Keys: Right Shift = menu, C = zoom. Config: config/milky_essentials.json (auto-saves).

## Implemented (24 modules)
Shield Raise, Side Shield, Low Fire, Low Health Notification, Crosshair Addons, Jump Reset Indicator,
FPS, MS, CPS, Reach, Combo, Keystrokes, Coordinates, Speed, Armor Status, Saturation, Potion Effects,
Fullbright, No Pumpkin Blur, Zoom, Always Sprint, Drop Confirm, Message Hider, Setting Tweaks.

## Not implemented yet
Shield Fixes/Statuses, Clear Fog, Small Totem, Block Outline, Show Player Nametag, Action Bar Mover,
Title Mover, Shulker Tooltips, Tab Ping Number, Copy Chat, Custom Chat/Don't Clear History.

## If the game crashes on launch
Mixins use defaultRequire=0 (missing targets are skipped), but a wrong method signature can still throw.
latest.log names the mixin: delete its line from src/main/resources/milky_essentials.mixins.json.
