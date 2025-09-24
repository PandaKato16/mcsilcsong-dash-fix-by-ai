# mcsilcsong-dash-fix-by-ai
# Silksong Dash Guard (Fabric 1.21.x)

A tiny client-side Fabric mod that prevents disconnects like:

> AttachmentSyncException: Received attachment change for unknown target!
> (often seen with `silksong:dash-cooldown` after player death)

## How it works
It intercepts Fabric Data Attachment entity updates on the client and **ignores** them if the referenced entity id is not present on the client anymore. This avoids the hard disconnect while keeping gameplay intact.

## Build
1. Install JDK 21.
2. Run `./gradlew build` in this folder.
3. The JAR will be at `build/libs/silksongdashguard-1.0.0.jar`.

## Install
Drop the jar into your `mods/` alongside Fabric Loader & Fabric API.

## Notes
- Fabric API internals can change. If your game fails to launch, open `latest.log`, search for `AttachmentSync` and adjust the mixin target class name in `silksongdashguard.mixins.json` & `AttachmentSyncClient*Mixin.java` accordingly (two common variants are already included).
- Tested against 1.21.1 APIs (adjust versions in `gradle.properties` for your exact MC build).
