# Chronological prompt log

Quoted image prompts are preserved verbatim in the appendix. Other entries are reconstructed briefs from saved project notes and validation records. The available records do not include the full original wording of every Codex, Tripo or ElevenLabs prompt.

## 01. Unity prototype

- **Code brief:** Build a playable Unity 2D prototype with a jointed chef-sized ragdoll, mouse aim, hold-to-charge launching, obstacles, a goal, scoring and reset.
- **Recovery:** Batch-mode project creation could not connect to the Unity Licensing Client. Use the installed Universal 2D template and compile against the installed Unity assemblies. Validate gameplay and the Windows build separately once the editor is available.

## 02. Kitchen redesign

- **Art and code brief:** Turn the prototype into a kitchen trick-shot game. Use a chef, cannon, kitchen backdrop and boiling pot. Remove oversized text and the power bar. Seat the pot on the counter and move its colliders and goal trigger to match.
- **Tripo brief:** Generate kitchen props for the obstacle course, including a frying pan, rolling pin and retro toaster. Import the meshes and textures, create reusable prefabs, and tune Unity collision geometry separately.
- **Review:** Verify the pot placement in Play Mode.

## 03. Campaign and audio

- **Code brief:** Create five distinct courses, advance after a successful landing, keep score and make retries easy. Add mute controls.
- **Tripo brief:** Produce a [copper kettle](https://studio.tripo3d.ai/workspace/generate/deedf325-1db0-484f-a073-f11aef49c1d0), [Swiss-cheese wedge](https://studio.tripo3d.ai/workspace/generate/44e1ae85-491d-4a3d-8059-499685ff3be7), and [retro stand mixer](https://studio.tripo3d.ai/workspace/generate/35ce8e8a-8425-4640-a8a2-688d5dd23a94). The campaign notes record approximately 20,000 triangles and 2K texture exports.
- **ElevenLabs briefs:** Generate a short cannon launch, brief kitchen collision impact, water splash, positive level-clear chime, and a quiet looping boil. These are summaries of the five cue intentions. See [ElevenLabs Sound Effects history](https://elevenlabs.io/app/sound-effects/history) in the generating account.
- **Integration and review:** Limit repeat collision cues across ragdoll limbs. Check that the five imported sounds are audible and that actual physics shots can clear all five original courses. Build and launch the Windows player.

## 04. Ten-course update

- **Tripo briefs:** Add a retro turquoise blender, a stainless-steel box grater and a thick rectangular wooden chopping board. The advanced-prop record identifies Tripo H3.1, 20,000 target polygons, 2K textures and FBX export.
- **Code and validation brief:** Add five advanced layouts, menu pagination and star recording. Check all courses using actual simulated shots. Course 9 and 10 layouts needed adjustment and passed a targeted rerun. Remove the visible Game view audio-source icon while retaining audio.

## 05. Trailer

**User request:** “ok now make the repository and make a game trailer”

The animated edit reused game art and audio. Its shot brief was:

| Time | Shot direction |
| --- | --- |
| 0–3 s | Open on the darkened kitchen with the title and “One chef. One cannon.” |
| 3–7 s | Frame the cannon and pot with a dotted aiming arc and charge instructions. |
| 7–12 s | Spin the illustrated chef along the arc and cue the cannon launch sound. |
| 12–17 s | Show the landing with a splash, score and completion chime. |
| 17–21 s | Close on the title, the five-course callout used in the edit and the Windows call to action. |

**Publishing and recovery:** The local Git push lacked usable command-line authentication. The repository README was committed through GitHub and the Windows build, Unity source ZIP and MP4 were uploaded as v1.0 release assets. The trailer was subsequently published as an [unlisted YouTube video](https://youtu.be/2zz6n4HjNxI).

## Appendix. Original image-generation prompts
Generated with built-in ChatGPT image generation.

KITCHEN
Use case: stylized-concept. Asset type: wide landscape 2D side-scrolling kitchen game BACKGROUND. A charming oversized chef's kitchen viewed straight-on as a theatrical side-view game set. Warm cream subway tile wall, copper hanging pans and utensils across the upper edge, wooden shelves with spice jars near the upper corners, soft golden light, teal cabinetry subtly at the outer edges. Central 70 percent is spacious softly textured tile wall so airborne game characters stay readable. No foreground objects, no floor or countertop, no characters, no pot, no cannon, no text or logos. Polished painted cartoon game art with dimensional shading, cozy playful food-game palette. Landscape 3:2 composition. Edge-to-edge opaque background.

BOILING POT
Use case: stylized-concept. Asset type: isolated transparent sprite of the target for a playful 2D kitchen physics game. One large squat stockpot full of visibly bubbling boiling water, two short loop handles, shiny brushed silver steel with warm copper rim and base, front-facing side view with slight view down into the OPEN oval top. Soft wisps of translucent steam rise above water. No lid. Pot body occupies horizontal 15%-85% of image and vertical 40%-85%; handles extend slightly beyond body; steam in upper half. Entire pot and steam visible with transparent padding. Polished cartoon game illustration with dimensional shading matching a cozy warm kitchen. No background, no ground shadow, no stove, no flame, no food, no person, no lettering or logo. True transparent alpha background, landscape 3:2 image.

Assets: Assets/Resources/Art/Kitchen.png; Assets/Resources/Art/BoilingPot.png
