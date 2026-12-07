GODZILLA MINUS ONE - JAVA EDITION (SOURCE PROTOTYPE)
Target: Minecraft Java 1.21.1 / Forge 52.x / Java 21
Animation library: GeckoLib Forge 1.21.1, 4.8.4

WHAT IS INCLUDED
- Detailed articulated voxel-style Godzilla geometry and texture
- GeckoLib animation file: idle, walk, run, roar, atomic charge, atomic breath pose,
  tail sweep, stomp, and death
- Forge entity registration, large health/armor stats, basic hostile AI
- GeckoLib model and renderer Java classes

IMPORTANT
This is a SOURCE PROJECT, not a compiled .jar. It has not been compiled or tested in Minecraft.
The action animations are defined and trigger methods exist in the entity class, but they are
not yet bound to player controls or a complete atomic-breath damage/beam system.
No finished sound set or emissive glow layer is included yet.

BUILD
1. Install Java 21.
2. Use the Forge 1.21.1 MDK / ForgeGradle workspace.
3. Copy this project's src folder and build.gradle/settings.gradle/gradle.properties into that workspace.
4. Ensure GeckoLib Forge 1.21.1 4.8.4 is resolved by Gradle.
5. Run: gradlew build
6. Output should appear in build/libs.

IN GAME
After successful compilation, launch Forge with GeckoLib installed.
Summon with: /summon godzillaminusone:godzilla

NEXT DEVELOPMENT PASS
- Connect atomic-breath trigger to a server-side beam/projectile and impact effects
- Add animation state transitions for roar/stomp/tail attack
- Add emissive dorsal plates and glowing throat
- Add custom sound events and boss bar
- Test model scale, pivots and hitbox in-game
