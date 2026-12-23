# Skip 2 a Loop

Make 3D characters animate like **stepped 2D frames**: the comic-book, "on twos"
look, in Unreal Engine 5.7, 5.8 and 5.9 (Windows).

Instead of smoothly interpolating every frame, the animation **holds each pose for
a few frames and snaps to the next**, giving that hand-drawn feel. It works at
evaluation time, so **your animation assets are never changed** and you can turn it
on or off (or change the look) live in-game.

> **Status:** 1.0.0. How the presets look depends on your characters: treat the
> preset values as starting points.

## Quick start: one right-click

> New here? The [step-by-step tutorial](docs/TUTORIAL.md) walks you
> through stepping your own character.

1. Install the plugin, then enable **Skip 2 a Loop** in Edit → Plugins.
2. In the Content Browser, right-click a **Skeletal Mesh** and choose
   **Make Stepped (Skip 2 a Loop)**.
3. Save the new assets (Ctrl+Shift+S, or File → Save All). Done.

What that does:

- It creates an animation blueprint named `<mesh>_Stepped` next to the mesh, using
  the **Comic (on twos)** preset, and sets it as the mesh's **Post Process Anim
  Blueprint**.
- It affects **every character that uses that mesh**.
- It **refuses a mesh that already has a post-process blueprint**, so your own work
  is never overwritten. Add a **Step Animation (Skip 2 a Loop)** node to that
  blueprint instead.
- **Undo** clears the mesh's setting but leaves the new blueprint asset in the
  Content Browser (delete it by hand if you don't want it).
- You still have to **save** the new blueprint and the mesh.

Prefer to do it by hand? Add the **Step Animation (Skip 2 a Loop)** node to an Anim
Blueprint and wire your pose through it: `... → Step Animation → Output Pose`. Put it
in a post-process blueprint if you'd rather not touch gameplay blueprints.

> **Tip:** place the node *before* your jiggle/physics/IK nodes to step them too, or
> *after* to keep that secondary motion smooth.

## See it first: the overview map

In the Content Browser turn on **Settings > Show Plugin Content**, open
`Plugins/Skip 2 a Loop/Overview/L_Skip2ALoop_Overview` and press **Play**. It shows
every preset side by side, foot lock off and on, and the look being changed from gameplay.

## Pick a look: presets

Set **Preset** on the node (or on the control component). Anything other than
**Custom** replaces the node's individual settings.

| Preset | What it sets |
|---|---|
| **Comic (on twos)** | Step Rate 2, Exaggeration 0.15. |
| **Anime (on threes)** | Step Rate 3, Smart Selection on (Max Displacement), Exaggeration 0.25. |
| **Stop Motion** | Step Rate 2, Jitter 0.6°, World Hold 1.0 with Max Step 12 cm. |
| **Soft Step** | Step Rate 2, Blend Fraction 0.35 (Ease Out). |
| **Action (adaptive)** | Step Rate 2, Adaptive Rate on, Exaggeration 0.15. |
| **Custom** | You choose every value. |

You can also make a shareable look: in the Content Browser create a **Skip 2 a Loop
Style Asset**, set its values, and assign it to the node or the component. A style
asset beats a preset.

## Control it from gameplay: the component

Add the **Skip 2 a Loop Control** component to your actor. That's all: it drives the
Step Animation node on that actor **without any pin wiring**. From gameplay call
`SetPreset()`, `SetStyleAsset()`, `SetStepRate()`, `SetEnabled()` and friends. For
example, slow-mo → `SetStepRate(1.0)`, combat → `SetStepRate(2.0)`.

Which setting wins, strongest first: the **component**, then a **style asset**, then
the **preset**, then the node's own fields.

**Upgrading from 0.2:**

- If you wired node pins to the component by hand (`StepRate` ← `GetStepRate()`,
  `bEnabled` ← `IsStepEnabled()`), either remove those bindings or turn **Drive Node**
  off on the component. With Drive Node on, the component's values win over anything
  on the node.
- The component's old individual step settings (step rate, reference FPS, smart
  selection, pose metric, blend fraction, keyframe bias) moved into **Style**. Values
  you set on a 0.2 component instance are **not carried over**; set them again.
- Editing one value from Blueprint (for example `SetStepRate`) keeps the rest of the
  current look and switches the component to Custom with a copy of it.

Other component settings:

| Setting | What it does |
|---|---|
| **Drive Node** | On by default. Off = the node uses its own values. |
| **Enabled** | Master on/off. The node also has its own Enabled; both must be on. |
| **Phase Offset** | Shifts this actor's beat when the node uses the global clock. |
| **Step Custom Data Slot** | A mesh *Custom Primitive Data* slot that receives the step number (wraps at 1024), so a material can react to each step. -1 = off. |

## The look settings

All of these live in **Style** (on a preset, a style asset, the component, or the
node's Custom fields). Defaults are "no change".

| Setting | Range | Default | What it does |
|---|---|---|---|
| **Step Rate** | 0 and up | 2 | Source frames held per step. 1 = smooth, 2 = on twos, 4 = chunky, 0 = off. |
| **Reference FPS** | 1 and up | 24 | Frame rate the beat is built on, so it looks the same at any game framerate. |
| **Blend Fraction** | 0 – 0.95 | 0 | Ease into each pose over this part of the step. 0 = hard pop. |
| **Blend Easing** | | Ease Out | Shape of that ease. |
| **Smart Selection** | on/off | off | Hold the strongest pose in each step instead of the first. |
| **Pose Metric** | | Velocity Minima | How the strongest pose is chosen. |
| **Keyframe Bias** | 0 and up | 0 | Pull toward frames you marked as key poses (needs Smart Selection). |
| **Exaggeration** | 0 – 2 | 0 | Push each pose past where the motion was heading. |
| **Max Exaggeration Degrees** | 0 – 90 | 20 | Most any bone may be pushed. |
| **Jitter Degrees** | 0 – 10 | 0 | Hand-placed wobble, new every step. |
| **World Hold** | 0 – 1 | 0 | Hold the whole body still in the world between steps. 1 = fully held. |
| **World Hold Max Distance** | 1 cm and up | 150 | Past this distance (a teleport) the body catches up at once. |
| **World Hold Max Step** | 0 cm and up | 0 (no limit) | Largest jump World Hold may make per step. Set it so fast movement does not turn jittery. |
| **Adaptive Rate** | on/off | off | Pick the step rate from how fast the character moves. |
| **Slow Speed / Fast Speed** | 0 and up | 150 / 500 cm/s | At or below Slow Speed use Slow Step Rate; at or above Fast Speed use Fast Step Rate. |
| **Slow Step Rate / Fast Step Rate** | 1 and up | 3 / 1 | Whole frames held per step at each end. |

Exaggeration and jitter are not applied to the root, the pelvis or the foot-fix leg
chains.

### Limits to know about

- **Crisper snaps:** Unreal's motion blur and temporal anti-aliasing can leave a faint smear on the frame
  where a pose changes. If you see it, turn Motion Blur off and try FXAA (Project Settings → Rendering).
- **World Hold** snaps with each step. It is **not softened by the blend**.
- **Adaptive Rate** needs the character to **actually move** in the world. An in-place
  preview (or a character standing still) always shows the slow rate. It changes the
  rate of the whole-body region only; per-part overrides keep their own rates.
- **`OnStep`** arrives **one frame after** the step.
- **Skip Held Evaluation** (below) **drops custom animation attributes** on the frames it skips.

## Control it from the animation

Two float curves on your animation sequences control the beat per frame. Names are
exact:

| Curve | Effect |
|---|---|
| **`S2ALStepRate`** | While above 0, its value is the step rate (the body region only; overrides keep their own). Beats Adaptive Rate and the style's Step Rate. |
| **`S2ALHold`** | While above 0.5, the pose is frozen. |

The control component adds:

- **`TriggerImpactHold(Seconds)`**: freeze the pose for that long (a hit-stop). A longer
  hold wins over a shorter one; 0 or less is ignored. `IsImpactHolding()` tells you if
  one is active.
- **`OnStep`** event (one frame after each step): sync VFX or sound to the beat.

## More options on the node

Each is off by default.

| Feature | What it does | Turn on |
|---|---|---|
| **Per-part rates** | Step the head on ones while the body holds on twos. | `Overrides` array (bone + rate) |
| **Global sync** | Make a whole scene pop on the same beat. | `bUseGlobalClock` |
| **Sequencer control** | Drive the beat from a Level Sequence. | add a **Step Clock** track |
| **Skip Held Evaluation** | Saves CPU by not evaluating the graph above the node while a pose is held. | `Skip Held Evaluation` |

**Skip Held Evaluation** turns itself off for a frame (and evaluates normally) when
Smart Selection, an `S2ALHold` curve hold, or any foot fix is in use. Turn it off if
something above the node must run every frame.

### Foot fixes

Because the body freezes for a few frames while the character keeps moving, feet can
skate or ignore the ground. Enable the layers you want on the node; they stack:

| Toggle | Fixes |
|---|---|
| `bFootLock` | Foot sliding: pins a planted foot in place. |
| `bGroundConform` | Foot floating over bumps: drops it onto the ground.\* |
| `bConformFootRotation` | Flat feet on slopes: tilts the foot to match. |
| `bPelvisLower` | Legs snapping straight on deep steps: lowers the hips. |
| `bSwingConform` | A pop when a foot lands: eases it down before touchdown. |

Feet are **found by name** when **Foot Bones** is empty: bone names ending in
`foot_l` / `foot_r`, `LeftFoot` / `RightFoot`, `l_foot` / `r_foot` and similar (for
example `mixamorig:RightFoot`). IK and virtual bones are skipped. Fill in **Foot
Bones** yourself if your rig uses other names.

\* The ground features (conform, slope, pelvis, swing) need the **Skip 2 a Loop
Control** component on the actor with **Ground Trace turned on**. Its **Ground Trace
Foot Bones** list can stay empty: it finds the same feet by name. Tune **Foot Height
Offset** so the sole, not the ankle, rests on the ground.

## Help and bug reports

Found a bug or stuck? [Open an issue](https://github.com/PixelPeanut/Skip2ALoop-Docs/issues)
and include your Unreal Engine version, the plugin version (1.0.0), and the steps that
show the problem.
