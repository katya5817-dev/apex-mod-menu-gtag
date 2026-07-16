Gorilla Tag — Soundboard + UI + Walksimalator-compatible MelonLoader Mod
Overview

This MelonLoader mod adds:

    Soundboard: load .wav/.ogg files from Mods/GorillaTagSoundboard/Sounds and play them in-game.
    UI: in-game window with sound buttons and toggles.
    Movement tweak: optional speed multiplier applied to local player's Rigidbody (safe fallback if not found).
    Walksimalator compatibility: automatic detection + optional polling/integration.

Build instructions

    Create a folder for the project, e.g. GorillaTagSoundboard/.

    Place the provided .csproj and source files in src/ (or follow your preferred layout).

    Add references in Visual Studio to:
        MelonLoader.dll (from your MelonLoader installation)
        UnityEngine.dll and UnityEngine.UI.dll (from the Gorilla Tag game files in the Unity player data)
        Assembly-CSharp.dll (Gorilla Tag's game assembly) — optional but required if you want to integrate deeper.
        If you build using Rider or dotnet, target .NET Framework 4.7.2.

    Example reference paths (Windows):
        %ProgramFiles(x86)%\Steam\steamapps\common\Gorilla Tag\GorillaTag_Data\Managed\UnityEngine.dll
        %ProgramFiles(x86)%\Steam\steamapps\common\Gorilla Tag\GorillaTag_Data\Managed\UnityEngine.UI.dll
        %ProgramFiles(x86)%\Steam\steamapps\common\Gorilla Tag\GorillaTag_Data\Managed\Assembly-CSharp.dll
        MelonLoader.dll from your MelonLoader install (where you installed MelonLoader mod loader)

    Build the class library (Release recommended). The output DLL will be e.g. GorillaTagSoundboard.dll.

Install

    Ensure MelonLoader is installed for Gorilla Tag (PC/Steam).
    Copy GorillaTagSoundboard.dll into Gorilla Tag/Mods/.
    Create the sounds folder: Gorilla Tag/Mods/GorillaTagSoundboard/Sounds/ Put .wav or .ogg files there — filenames will be used as button labels.
    Launch Gorilla Tag with MelonLoader. Open the in-game menu (the mod window is created automatically; press the keyboard key Insert to toggle the window, or use the UI you see in-game).

Permissions & Safety

    The mod is defensive: it will not attempt to call GorillTag internals if it cannot find expected GameObjects/Components.
    Movement features will be disabled if the local player's Rigidbody can't be found; check logs if you expect movement changes.

Walksimalator integration

    The mod will search loaded assemblies for a Walksimalator-like assembly or types with 'Walk' and 'Sim' in their names.
    If it finds a readable bool property (e.g. IsSimulating, isWalking) it will poll or hook it to detect simulated walking and can play footstep sounds or temporarily change movement behavior.
    If Walksimalator exposes a public event with Walk/Sim in the name, the mod will try to subscribe via reflection.

Customization

    Change default key for toggling UI in UIManager.cs.
    Change default speed multiplier in MovementManager.cs.
    Add more complex UI or additional features by editing UIManager.cs and AudioManager.cs.

If you want, I can:

    Build a binary for you if you share the paths to the required DLLs or allow me to create a release in a repo.
    Add automatic sample sounds embedded so the mod works immediately without adding your own files.
