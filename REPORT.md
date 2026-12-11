# Kitchen Trickshots report

## Part 1. Game Design Document

**One sentence.** Kitchen Trickshots is a side-view physics game where players launch a ragdoll chef past kitchen obstacles and into a boiling pot.

**Core loop and controls.** Choose a course, aim with the mouse, hold the left mouse button to charge, and release to fire. Watch the flight and collisions, then adjust the angle or charge for the next attempt. Press **R** to retry and **M** to toggle sound.

**Reward, damage and end.** A valid pot landing captures the chef, awards 1,000 points, plays a completion cue, and records stars based on attempts. Collisions can redirect the chef and spoil a shot. There is no health bar. A missed launch can be retried, and the final successful landing displays “SERVICE COMPLETE!”

**Progression and player flow.** The main menu offers Play from Level 1, Level Select, and Quit. After a successful shot, the campaign advances automatically after a short pause. The Unity project contains ten layouts, starting at First Service and ending at Head Chef Finale. Later layouts use different arrangements of blenders, graters, chopping boards and earlier props to narrow the available flight paths.

**Art and sound.** A warm illustrated kitchen, oversized appliances, a chef, and a steaming pot give the player distinct visual landmarks. Launch, impact, splash, chime and boiling sounds signal different events. Impact playback is rate-limited so multiple ragdoll contacts do not overwhelm the mix.

**Changes from the pitch.** The first prototype used geometric placeholder art and a generic course with dominoes, wind and a trampoline. The project shifted to a kitchen, with appliances as obstacles and the pot as a clear target. The campaign grew from one prototype course to five and then ten in the Unity project. Large overlays and the power bar were removed, and the pot art and collision geometry were moved together to seat it on the counter.

## Part 2. Human Reflection

### Human First

I wanted the game to be easy to explain. Aim a cannon, launch a chef, and land in a boiling pot. I directed the shift from the generic ragdoll prototype to a kitchen setting and asked for changes that would make the shot easier to follow. I wanted the pot to look as though it was sitting on the counter, and I asked to remove large overlays that covered the play area. See [the kitchen redesign](PROMPT_LOG.md#02--kitchen-redesign).

### AI in the Middle

I used Codex to build and revise the Unity C# scripts because the game needed aiming, physics, retries and scoring to work together. ChatGPT image generation produced kitchen artwork, Tripo produced 3D props, and ElevenLabs generated sound effects. When Unity batch setup failed to connect to its licensing client, we used the installed Universal 2D template and checked the scripts with Unity’s compiler before later Play Mode and build validation. See [the prototype](PROMPT_LOG.md#01--unity-prototype) and [the campaign and audio pass](PROMPT_LOG.md#03--campaign-and-audio).

### Human Last

Compared with PG2, working in Unity made me pay more attention to how generated pieces behaved once they were in the game. A pot could look right on its own and still feel wrong if its collision walls or scoring trigger sat at a different height. Moving those pieces together made the landing line up with what the player saw. AI helped me get to a version I could try faster, while I had to decide how the shot should feel and which changes were worth keeping. I learned that a playtest can reveal problems that reviewing the generated assets by themselves would miss.
