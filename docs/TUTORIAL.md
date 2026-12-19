# Skip 2 a Loop — Tutorial

So you want your characters to move like they're hand-drawn: that snappy "holds a
pose, then pops to the next one" look from comic-book animation and a hundred great
2D shows. That's what this plugin does. This page walks you through it from scratch.

We'll start with the one-click setup, then pick a look, then drive it from
gameplay. The [README](../README.md) has every setting laid out, but you won't need
most of them.

> You'll need Unreal Engine 5.7 or 5.8 on Windows, with **Skip 2 a Loop** turned on
> under **Edit → Plugins**.

---

## The one-click way

1. In the Content Browser, right-click your **Skeletal Mesh**.
2. Choose **Make Stepped (Skip 2 a Loop)**.
3. Save your assets (File → Save All).

That's it. Here's what just happened:

- A new animation blueprint called `<your mesh>_Stepped` was created next to the
  mesh. It uses the **Comic (on twos)** preset.
- It was set as the mesh's **Post Process Anim Blueprint**, so it runs after all
  your normal animation logic. Your gameplay blueprints are untouched.
- Because the setting is on the *mesh*, **every character using that mesh** is now
  stepped.

Good to know:

- If the mesh **already has a post-process blueprint**, Make Stepped refuses and
  tells you so. It never overwrites your work. Open that blueprint and add a
  **Step Animation (Skip 2 a Loop)** node yourself.
- **Undo** clears the mesh's setting but leaves the new blueprint asset behind. Delete
  it by hand if you don't want it.
- You have to **save** the new blueprint and the mesh yourself.

---

## Just look at it

The plugin ships with a little demo level. In the Content Browser, find
**`Plugins/Skip2ALoop Content/Demo/`**. If you don't see plugin folders, open the
browser's **Settings** and tick *Show Plugin Content*. Open **`L_Skip2ALoopDemo`**.

Two characters walk side by side with the same walk:

| Anim Blueprint | What you're seeing |
|---|---|
| `ABP_Demo` | The stepped one. |
| `no_Step`  | The plain, smoothly-interpolated version, for comparison. |

---

## Doing it by hand

If you'd rather build it yourself: open an Anim Blueprint, go into the
**AnimGraph**, right-click and search for **"Step Animation (Skip 2 a Loop)"**, and
run your pose through it:

```
... your pose ...  →  Step Animation (Skip 2 a Loop)  →  Output Pose
```

Where you put the node matters. Before your jiggle, physics or IK nodes, all that
secondary motion steps too. After them, it stays smooth while the body pops.

---

## Pick a look

Click the node and set **Preset**:

| Preset | Feel |
|---|---|
| **Comic (on twos)** | Classic on-twos with a little push into each pose. |
| **Anime (on threes)** | Chunkier, holds the strongest pose, a bigger push. |
| **Stop Motion** | On twos with a tiny wobble, and the body held still in the world between steps. |
| **Soft Step** | On twos with a gentle ease into each pose. |
| **Action (adaptive)** | Steps faster when the character moves faster. |
| **Custom** | You set every value. |

These are starting points: you're the one who has to see them move and decide.

To make a look you can reuse, create a **Skip 2 a Loop Style Asset** in the Content
Browser, set its values, and assign it to the node. A style asset beats a preset.

The individual settings (Step Rate, Exaggeration, Jitter, World Hold, Adaptive Rate
and so on) are listed with their ranges and defaults in the
[README](../README.md#the-look-settings). A few things worth knowing now:

- **World Hold** snaps with each step; the blend doesn't soften it.
- **Faint smear on each snap?** That is Unreal's motion blur or temporal anti-aliasing. Turn
  Motion Blur off and try FXAA in Project Settings → Rendering.
- **Adaptive Rate** needs the character to actually move. In a preview where it
  stands still, you'll only see the slow rate.

---

## Controlling it from gameplay

Add the **Skip 2 a Loop Control** component to your actor. There's **no pin wiring**:
the component drives the Step Animation node on that actor by itself.

Now from gameplay you can call `SetPreset()`, `SetStyleAsset()`, `SetStepRate()`,
`SetEnabled()` and more. For example, `SetStepRate(1.0)` for a smooth slow-mo moment,
back to `SetStepRate(2.0)` when the punches land.

If the component is present, its values win over the node's. A new component starts on
**Custom**, plain on-twos, so adding one to a character you set up with Make Stepped
replaces the Comic look: pick the **Preset** you want on the component. To set values on
the node yourself, turn **Drive Node** off on the component.

**Coming from 0.2?** If you bound the node's pins to the component by hand, remove
those bindings or turn Drive Node off. And the component's old step settings moved
into **Style**, so any values you set on a 0.2 component need setting again.

### Syncing things to the beat

- **`OnStep`** fires each time the pose steps (one frame after it happens). Use it
  to spawn dust, play a sound or flash a material.
- **Step Custom Data Slot**: set it to a mesh Custom Primitive Data slot and the
  step number (wrapping at 1024) is written there for materials to read.
- **`TriggerImpactHold(Seconds)`** freezes the pose for a hit-stop.

### Controlling it from the animation itself

Put a float curve named **`S2ALStepRate`** on an animation to set the step rate for
as long as the curve is above 0. Put one named **`S2ALHold`** on it to freeze the
pose while the curve is above 0.5.

---

## "My character's feet are sliding!"

While the body is frozen for a few frames, the character keeps moving across the
floor, so a planted foot skates. On the Step Animation node, turn on **`bFootLock`**.
Feet are found automatically by bone name (`foot_l`, `LeftFoot`,
`mixamorig:RightFoot` and similar); fill in **`FootBones`** only if your rig uses
other names.

For bumpy or sloped ground, the node also has `bGroundConform`,
`bConformFootRotation`, `bPelvisLower` and `bSwingConform`. Those need the Control
component on the actor with **Ground Trace turned on**. See **Foot fixes** in the
[README](../README.md#foot-fixes).

---

## Saving CPU

**Skip Held Evaluation** on the node stops Unreal from evaluating the animation
above the node while a pose is held. It's off by default, because on the frames it
skips, custom animation attributes are dropped. It also turns itself off while Smart
Selection, an `S2ALHold` curve hold, or a foot fix is in use.

---

## Where to go from here

Per-part rates (step the head on ones while the body holds on twos), global sync of a
whole scene to one beat, driving the rhythm from Sequencer: it's all in the
[README](../README.md#more-options-on-the-node).

None of this touches your animation assets. The whole effect happens at evaluation
time, so you can always turn it off and your originals are exactly as they were.
