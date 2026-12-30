# JJElytraSwap 2.5.0

- Added support for Minecraft 26.4.1 (Fabric + NeoForge)
  - `Screen.extractRenderState(GuiGraphicsExtractor)` lost its mouse/delta parameters in 26.4 — `ConfigScreen` follows the new signature
  - Architectury Loom 1.17.495 (fixes parsing of the `-mojang` suffixed library versions in the 26.4.1 version json)
  - Fabric API 0.170.1+26.4.1, ModMenu 22.0.0-rc.3, NeoForge 26.4.1.7-beta
  - 26.4+ Fabric API jars are built with a newer Loom; `loom.ignoreDependencyLoomVersionValidation=true` skips that check (unobfuscated target, nothing is remapped)
- 26.3 support unchanged (still builds, Fabric + NeoForge)

# JJElytraSwap 2.4.0

- Added support for Minecraft 26.3 "Wilderness Bound" (Fabric + NeoForge)
  - 26.3 is the first unobfuscated Minecraft release: the mod now builds without mappings for 26.x
  - Mixin retargeted to the new glide mechanics (`LocalPlayer.aiStep` / `tryToStartFallFlying`)
- Updated Fabric loader to 0.19.5, Fabric API to 0.161.0+26.3, ModMenu to 21.0.0, NeoForge to 26.3.0.22-beta
- Java 25 for 26.3 builds; Java 21 for 1.20.5+ builds (unchanged behaviour for older versions)
