The &lt;groups&gt; element (required)
===============================

In this section, we'll find elements that pertain to samples and sample-mapping.

You can also set all of this up in [the Preset Editor](the-preset-editor), without writing the XML by hand.

Every **dspreset** file should have one and only one `<groups>` element. This is where you specify the samples that make up your sample library. This element lives right underneath the top-level `<DecentSampler>` element. The basic structure is this:

```xml    
<DecentSampler>
    <groups>
        <group>
            <sample /> <!-- This is where -->
            <sample /> <!-- the samples   -->
            <sample /> <!-- get defined   -->
        </group>
    </groups>
</DecentSampler>
```

| Attribute          |            | Description       |
|--------------------|------------| ------------------|
| **`volume`**       | (optional) | The volume of the instrument as a whole. This will be reflected in the UI in the top-right corner. Value can be in linear 0.0-1.0 or in decibels. If it's in decibels you must append dB after the value (example: "3dB"). Default: 1.0 (no volume change)  |
| **`globalVolume`** | (optional) | A clearer name for `volume` at this level. It does exactly the same thing. If you set both on the same element, `globalVolume` is the one that applies. |
| **`globalPan`**    | (optional) | A pan position for the instrument as a whole, from -100 (hard left) to 100 (hard right). This is separate from `pan`, and is added to it rather than replacing it. Default: 0 |
| **`globalTuning`** | (optional) | Global pitch adjustment for changing note pitch. In semitones. For example 1.0 would be a half-step up. Default: 0 |
| **`globalTranspose`** | (optional) | Transposes the whole instrument by a whole number of semitones, from -48 to 48. Unlike `globalTuning`, which plays the same sample faster or slower, a transpose plays whichever sample is mapped to the shifted note, at that sample's own pitch: with `globalTranspose="2"`, pressing C3 plays the sample mapped to D3, exactly as if you had pressed D3. Positive values sound higher. See [Transpose](#transpose) below. Default: 0. Requires Decent Sampler 1.41.0. |
| **`tuningIgnoresKeyTrack`** | (optional) | Whether tuning still applies when `pitchKeyTrack` is below 1. Normally tuning is added to the played note before key tracking, so it shrinks along with `pitchKeyTrack` and has no effect at all when `pitchKeyTrack` is 0. Set this to `true` to apply `globalTuning`, `groupTuning` and `tuning` in full whatever `pitchKeyTrack` is set to. Useful for unpitched or fixed-pitch groups that still need tuning. Can be set on `<groups>`, `<group>` or `<sample>`. Default: false. Requires Decent Sampler 1.36.1. |
| **`loChannel`** | (optional) | The lowest MIDI channel (1 to 16) whose notes trigger this zone. Together with `hiChannel` it restricts a group or sample to particular channels, so that channel 1 can play one group and channel 2 another. Can be set on `<groups>`, `<group>`, `<sample>` or `<oscillator>`, and is inherited like `loNote`. Ignored in MPE mode. See [Restricting groups to MIDI channels](#restricting-groups-to-midi-channels). Default: 1. Requires Decent Sampler 1.41.0. |
| **`hiChannel`** | (optional) | The highest MIDI channel (1 to 16) whose notes trigger this zone. For a single channel, set `loChannel` and `hiChannel` to the same number. Can be set on `<groups>`, `<group>`, `<sample>` or `<oscillator>`. Ignored in MPE mode. Default: 16. Requires Decent Sampler 1.41.0. |
| **`glideTime`** | (optional) | The glide/portamento time in seconds. A value of 0.0 would mean no portamento. This value can also be set at the `<group>` and `<sample>` levels, although most people will want to set it globally at the `<groups>` level. Default: 0.0 |
| **`glideMode`** | (optional) | Controls the glide/portamento behavior. Possible values are: `always` (glide is always performed), `legato` (glide is performed only when transitioning from one note to another),  and `off`. This value can also be set at the `<group>` and `<sample>` levels, although most people will want to set it globally at the `<groups>` level. Default: `legato` |
| **`returnToHeldNote`** | (optional) | For monophonic instruments: when the note that is sounding is released while other keys are still held, play the most recently pressed of those keys again, the way a mono synth does. See [Monophonic instruments: returning to a held note](#monophonic-instruments-returning-to-a-held-note). Can also be set on `<group>`, `<sample>` and `<oscillator>`. Default: `false` |
| **`glideRetrigger`** | (optional) | For monophonic instruments with glide: set to `false` and a legato glide to a newly pressed key carries on the note that is already sounding instead of starting it again. The pitch glides, and the amp envelope, voice-level envelopes and LFOs keep running, with no new attack. See [Monophonic instruments: legato glides without retriggering](#monophonic-instruments-legato-glides-without-retriggering). Can also be set on `<group>`, `<sample>` and `<oscillator>`. Default: `true`. Requires Decent Sampler 1.41.0. |

## A note about volume and pan

There is a `volume` attribute on `<groups>`, another on `<group>`, and a third on `<sample>`. Unlike most attributes in a preset, these do not inherit downwards. They are three separate settings that get multiplied together, so a preset with `<groups volume="0.5">` and `<sample volume="0.5">` plays at 0.25.

Because one name is doing three different jobs, this is easy to misread. `globalVolume` and `groupVolume` are available as clearer names for the first two. They are aliases and nothing more, so `volume` keeps working exactly as it always has and existing presets need no changes. Use whichever spelling you find easier to read.

Pan works differently, and it is worth knowing which of the two patterns you are dealing with. `pan` is inherited in the ordinary way. Setting it on `<groups>`, on `<group>` or on a `<sample>` all set the same single pan position for that sample, and the most specific one wins, so `<groups pan="-100">` with `<sample pan="0">` plays in the centre.

Alongside it there are `globalPan` on `<groups>` and `groupPan` on `<group>`. These are separate pan offsets belonging to the instrument and to the group. They are added to the sample's pan position rather than replacing it, and the total is clamped to the -100 to 100 range. So `<groups globalPan="-50">` together with `<group groupPan="-50">` plays hard left.

## Transpose

`globalTranspose` on `<groups>` and `transpose` on `<group>` shift the incoming note before Decent Sampler decides which samples to play. The two are added together, so `<groups globalTranspose="-12">` with `<group transpose="12">` leaves that group where it was.

```xml
<groups globalTranspose="0">
  <group name="Strings">
    <!-- samples mapped across the keyboard -->
  </group>
  <group name="Strings, octave up" transpose="12">
    <!-- the same samples again: each key also plays what is mapped an octave higher -->
  </group>
</groups>
```

A few things worth knowing:

- **It picks samples, it doesn't retune them.** A transposed key plays the sample mapped to the shifted note at the pitch it would have there, following that sample's `rootNote` and `pitchKeyTrack` as usual. On a drum kit, a transpose of 1 makes each key play the drum one key up, at its natural pitch. To change pitch without changing which sample plays, use `globalTuning` or `groupTuning` instead.
- **The on-screen keyboard follows it.** The highlighted keys show which keys reach each group's samples, so turning a transpose up moves the highlight down. Colours you set yourself with `<keyboard><color>` don't move.
- **Keyswitches stay put.** `<midi>` note bindings, including keyswitches and keys that start a note sequence, respond to the key that was actually pressed.
- **Generated notes are transposed too.** Notes from the arpeggiator and from note sequences are played through the transpose like notes from the keyboard.
- **Changing it while keys are held is safe.** Notes already sounding keep playing what they started with and stop when their key comes up. Release samples (`trigger="release"`) come from the samples the key reached when it was pressed. So does a return to a key that is still held (`returnToHeldNote`), including the note a glide back lands on. Only notes played after the change use the new value.
- **Notes shifted past either end of the keyboard are dropped.** A note that would land below 0 or above 127 plays nothing.
- **Players can change it.** The instrument-level value is also the **Transpose** setting in **File > MIDI Input Settings...**, which players can change for themselves, and it is saved with the DAW project and in snapshots, like Tuning. Changing it there doesn't move a knob bound to `GLOBAL_TRANSPOSE`, and turning the knob updates the setting the next time that window opens.
- **It can be controlled from the interface.** Bind a knob or menu to `GLOBAL_TRANSPOSE` (level `instrument`) or `GROUP_TRANSPOSE` (level `group`); see Appendix B. Values are rounded to whole semitones. These bindings respond to knobs, menus, buttons and MIDI CCs; LFOs and envelopes can't drive a transpose.

## Monophonic instruments: returning to a held note

A monophonic instrument is one where a new note silences the previous one. In Decent Sampler that is
a `<tag>` with `polyphony="1"` (see [The &lt;tags&gt; element](the-tags-element.md)), an oscillator
with `polyphony="1"`, or groups that silence each other with `silencedByTags`. By default, when you
let go of the note that is sounding, the instrument goes quiet, even if you are still holding down
an earlier key.

Set `returnToHeldNote="true"` to make it behave like a mono synth instead: when the sounding note is
released and other keys are still held, the most recently pressed of those keys plays again. Hold
C, play and release E, and you are back on C. This is what makes trills on a held note, wind
instruments and classic analog-style leads feel natural.

```xml
<groups glideMode="legato" glideTime="0.15" returnToHeldNote="true">
  <group tags="lead" silencingMode="normal">
    <sample path="Samples/Lead_C3.wav" rootNote="C3" loNote="0" hiNote="127" loopEnabled="true"/>
  </group>
</groups>
<tags>
  <tag name="lead" polyphony="1"/>
</tags>
```

How the return behaves:

- **It is a transition from the released note.** The returning note plays the way it would if you
  had pressed it while the released note was still down: `trigger="legato"` sounds are chosen rather
  than `trigger="first"` ones, `previousNote` and `legatoInterval` compare against the released note,
  and if `glideMode` lets the note glide, it glides back from the released note's pitch over
  `glideTime`.
- **With glide, nothing restarts.** The sound that was playing simply slides back to the held
  note: there is no new attack, and its amp envelope, voice-level envelopes and LFOs carry on
  where they were. With glide off (or `glideTime="0"`), the held note starts again as a fresh
  note, with its own attack.
- **When it starts again, it plays at its original velocity**, the velocity the key was first
  pressed with. A sound that glides back keeps the level it already had.
- **Only the same sound glides back.** If the held key plays a different sample from the one
  that was sounding (a different zone, or a `trigger="legato"` transition sample), that sample
  starts as usual.
- **Only keys that are physically held count.** A key that is held only by the sustain pedal is
  not returned to. If the released note was itself being held by the pedal, the return happens when
  the pedal comes up and that note actually stops.
- **It stays within the released note's groups**: the groups it was sounding in, and any group
  tied to them by a tag (the same mono tag, or `silencedByTags`). Other groups, such as a
  polyphonic pad layered underneath, are not retriggered. Within those groups the held key plays
  what it normally would, so in groups split by `loChannel`/`hiChannel` it returns into the group
  for its own MIDI channel. A held key that has nothing to play there (outside the group's key or
  channel range, or already sounding, as in a group with `polyphony="2"`) is passed over for the
  next most recent one.
- **Round robins don't advance.** The returning note uses the same round-robin position as the note
  that was released.
- **Release samples.** The released note's `trigger="release"` sounds play exactly as they always
  do. The returning note's release sounds play once, when its own key comes up.
- **MPE** works the same way: each note keeps its own channel, pitch bend and pressure.

`returnToHeldNote` can be set on `<groups>`, `<group>`, `<sample>` and `<oscillator>`; the innermost
setting wins. It has no effect on a polyphonic group, since nothing there was silenced.

## Monophonic instruments: legato glides without retriggering

*Requires Decent Sampler 1.41.0.*

In a monophonic instrument with glide, pressing a new key while another is held glides up (or down)
to it, but by default the new note still starts from the beginning: its sample starts again, its amp
envelope goes back to the attack, and voice-level envelopes and LFOs start over. Set
`glideRetrigger="false"` to make it behave like the legato mode of a mono synth instead: the note
that is sounding simply glides to the new key and keeps going.

```xml
<groups glideMode="legato" glideTime="0.15" glideRetrigger="false" returnToHeldNote="true">
  <group tags="lead" silencingMode="normal">
    <sample path="Samples/Lead_C3.wav" rootNote="C3" loNote="0" hiNote="127" loopEnabled="true"/>
  </group>
</groups>
<tags>
  <tag name="lead" polyphony="1"/>
</tags>
```

How it behaves:

- **Only for legato glides in a monophonic setup.** It applies when a key is pressed while another
  is sounding, in a group that is monophonic through a tag with `polyphony="1"`, an oscillator with
  `polyphony="1"`, or `silencedByTags`, and when `glideMode` is `legato` or `always` with a
  `glideTime` above 0. A polyphonic group, a first note, or glide turned off play exactly as before.
- **Nothing restarts.** The sample keeps its playback position, and the amp envelope, voice-level
  envelopes and LFOs carry on where they were. The note keeps the velocity it started with.
- **Only the same sample carries on.** The sound continues only if the new key plays the same
  `<sample>` (or oscillator) that is sounding. If the new key reaches a different zone, a
  different velocity layer, or a `trigger="legato"` transition sample, that sample starts with its
  own attack, as before. So this suits instruments where one zone covers the range you play legato
  in, such as a looped synth or wind sample, or an oscillator.
- **Transpose** is applied as usual: the note glides to the transposed pitch of the new key.
- **Release samples** are unchanged: each key's `trigger="release"` sounds play when that key comes
  up.
- **Together with `returnToHeldNote`**, the whole line is one continuous note: hold C, play E and
  the sound glides up to E; release E and it glides back to C.

`glideRetrigger` can be set on `<groups>`, `<group>`, `<sample>` and `<oscillator>`; the innermost
setting wins. It can also be changed with a binding (`GLIDE_RETRIGGER`).

## The &lt;group&gt; element
Samples and oscillators live in groups. There can be many group elements under the `<groups>` element. It can be useful to sort your samples into groups in order to apply similar settings to them or to control them with a knob. Each group can contain `<sample>` elements, an `<oscillator>` element, or both together. The order of groups in a file matters insofar as bindings will often reference groups by using an index. The first group in a file is group 0, the second is group 1, etc.

| Attribute         | Description                                                                                                                                                                                                                                                                                                                                        |            |
|:------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------|
| **`enabled`**     | Whether or not this group is enabled. Possible values: true, false. Default: true                                                                                                                                                                                                                                                                  | (optional) |
| **`volume`**      | The volume of the group. Value can be in linear 0.0-1.0 or in decibels. If it's in decibels you must append dB after the value (example: "3dB"). Default: 1.0                                                                                                                                                                                      | (optional) |
| **`groupVolume`** | A clearer name for `volume` at this level. It does exactly the same thing. If you set both on the same element, `groupVolume` is the one that applies. | (optional) |
| **`groupPan`**    | A pan position for this group, from -100 (hard left) to 100 (hard right). This is separate from `pan`, and is added to it rather than replacing it. Default: 0 | (optional) |
| **`ampVelTrack`** | The degree to which the velocity of the incoming notes affects the volume of the samples in this group. 0 = not at all. 1 = volume is completely determined by incoming velocity. When the value is 1, a velocity of 127 (max velocity) yields a gain 1.0 (full volume), a velocity of 63 (half velocity) yields a gain of 0.5 (half volume), etc. | (optional) |
| **`groupTuning`** | Group-level pitch adjustment for changing note pitch. In semitones. For example 1.0 would be a half-step up and -1 would a half-step down. Default: 0                                                                                                                                                                                              | (optional) |
| **`transpose`** | Transposes this group by a whole number of semitones, from -48 to 48, added to the instrument's `globalTranspose`. The group answers each key with the sample it has mapped that many keys away, so a group with `transpose="12"` layered over an untransposed copy of itself plays octaves. Unlike most group attributes this one is not inherited from `<groups>`; use `globalTranspose` there. See [Transpose](#transpose) below. Default: 0. Requires Decent Sampler 1.41.0. | (optional) |
| **`pitchKeyTrack`** | A number from 0.0 to 1.0. 0 means that the pitch will stay the same regardless of what note is played. 1 means that the pitch will increase by one semitone when the note increases by one semitone (normal key pitch tracking). Applies to all samples and oscillators in the group. Default: 1 | (optional) |
| **`tuningIgnoresKeyTrack`** | Whether tuning still applies when `pitchKeyTrack` is below 1. Normally tuning is added to the played note before key tracking, so it shrinks along with `pitchKeyTrack` and has no effect at all when `pitchKeyTrack` is 0. Set this to `true` to apply `globalTuning`, `groupTuning` and `tuning` in full whatever `pitchKeyTrack` is set to. Useful for unpitched or fixed-pitch groups that still need tuning. Can be set on `<groups>`, `<group>` or `<sample>`. Default: false. Requires Decent Sampler 1.36.1. | (optional) |
| **`loChannel`** | The lowest MIDI channel (1 to 16) whose notes trigger this zone. Together with `hiChannel` it restricts a group or sample to particular channels, so that channel 1 can play one group and channel 2 another. Can be set on `<groups>`, `<group>`, `<sample>` or `<oscillator>`, and is inherited like `loNote`. Ignored in MPE mode. See [Restricting groups to MIDI channels](#restricting-groups-to-midi-channels). Default: 1. Requires Decent Sampler 1.41.0. | (optional) |
| **`hiChannel`** | The highest MIDI channel (1 to 16) whose notes trigger this zone. For a single channel, set `loChannel` and `hiChannel` to the same number. Can be set on `<groups>`, `<group>`, `<sample>` or `<oscillator>`. Ignored in MPE mode. Default: 16. Requires Decent Sampler 1.41.0. | (optional) |
| **`glideTime`** | The glide/portamento time in seconds for samples and oscillators in this group. A value of 0.0 means no portamento. Can be overridden at the \`<sample>\` level. Inherits from \`<groups>\` level if not specified. Default: 0.0 | (optional) |
| **`glideMode`** | Controls the glide/portamento behavior for samples and oscillators in this group. Possible values: \`always\` (glide is always performed), \`legato\` (glide only when transitioning from one note to another), \`off\` (no glide). Inherits from \`<groups>\` level if not specified. Default: \`legato\` | (optional) |
| **`returnToHeldNote`** | For monophonic groups: when the sounding note is released while other keys are still held, the most recently pressed of them plays again. See [Monophonic instruments: returning to a held note](#monophonic-instruments-returning-to-a-held-note). Inherits from `<groups>` level if not specified. Default: `false` | (optional) |
| **`glideRetrigger`** | For monophonic groups with glide: `false` makes a legato glide to a new key carry on the sounding note, with no new attack. See [Monophonic instruments: legato glides without retriggering](#monophonic-instruments-legato-glides-without-retriggering). Inherits from `<groups>` level if not specified. Default: `true`. Requires Decent Sampler 1.41.0. | (optional) |
| **`ampEnvEnabled`** | Turns the outer amplitude envelope on and off for everything in this group. Setting it to `false` makes the group's samples play as one-shots, running to the end of the file regardless of when the key is released. Can also be set per sample. Possible values: true, false. Default: true | (optional) |

### Restricting groups to MIDI channels

Normally every group plays whatever MIDI channel a note arrives on. `loChannel` and `hiChannel` restrict a group (or a single sample or oscillator) to a range of channels, so that one instrument can play different sounds on different channels. For example, a bass on channel 1 and a lead on channel 2:

```xml
<groups>
    <group name="Bass" loChannel="1" hiChannel="1">
        <sample path="Samples/Bass C2.wav" rootNote="36"/>
    </group>
    <group name="Lead" loChannel="2" hiChannel="2">
        <sample path="Samples/Lead C4.wav" rootNote="60"/>
    </group>
</groups>
```

Things to know:

- **Release triggers** (`trigger="release"`) follow the channel of the note being released, so a channel 2 note-off only plays release samples whose range includes channel 2. **First** and **legato** groups follow the channel of the new note.
- **Note-off and the sustain pedal** are not affected. A note always stops when its own note-off arrives, and the sustain pedal holds the notes on its own channel, as before.
- **Round robins and legato** are still counted across the whole instrument, the same way they are for groups in different note ranges. A note on channel 1 moves a round robin on to its next position for channel 2 as well, and a note held on channel 1 counts as "already playing" for a legato group on channel 2.
- **Samples triggered by MIDI CCs** follow the channel of the CC message.
- **MPE mode**: the restriction is ignored, and every group plays as if no channels were set. In MPE every note arrives on a channel of its own, chosen by the controller, so restricting a group to a channel would make it play some notes and not others.
- **The MIDI input channel setting** (in the instrument's settings) is applied first. If it is set to channel 1, notes on other channels never reach the groups at all. Leave it on **All** to use per-group channels.
- **The arpeggiator and note sequences** play their notes on channel 1, so they only reach groups whose range includes channel 1. The on-screen keyboard also plays on channel 1.
- MIDI note bindings in the `<midi>` section (keyswitches and the like) respond to every channel, as before.
- The `LO_CHANNEL` and `HI_CHANNEL` binding parameters change the range from a control (see [Appendix B](appendix-b-the-binding-element)).

### The &lt;sample&gt; element

Underneath the `<group>` elements are `<sample>` elements. Each sample corresponds to a playable "zone" of your instrument. Attributes:

| Attribute                   |            | Description       |
|-----------------------------|------------| ------------------|
| **`path`**                  | (required) | The relative path of the sample file to play for this zone. Supported audio formats are WAV (`.wav`), AIFF (`.aif`, `.aiff`), and FLAC (`.flac`). Decent Sampler 1.39.0 and later also play ReCycle loops: REX2 (`.rx2`), the older REX (`.rex`) and ReCycle documents (`.rcy`); see **REX loops** under Slice Stretch below.  |
| **`rootNote`**              | (required) | The MIDI note number (from 1 to 127) of the note. |
| **`loNote`**                | (optional) | The MIDI note number (from 1 to 127) of the lowest note for which the zone should be triggered. Default: 0. |
| **`hiNote`**                | (optional) | The MIDI note number (from 1 to 127) of the highest note for which the zone should be triggered. Default: 127. |
| **`loVel`**                 | (optional) | The lowest velocity for which this zone should be triggered. Default: 0 |
| **`hiVel`**                 | (optional) | The highest velocity for which this zone should be triggered. Default: 127 |
| **`loChannel`**             | (optional) | The lowest MIDI channel (1 to 16) whose notes trigger this zone. Inherited from `<group>` or `<groups>`. Ignored in MPE mode. See [Restricting groups to MIDI channels](#restricting-groups-to-midi-channels). Default: 1. Requires Decent Sampler 1.41.0. |
| **`hiChannel`**             | (optional) | The highest MIDI channel (1 to 16) whose notes trigger this zone. Inherited from `<group>` or `<groups>`. Default: 16. Requires Decent Sampler 1.41.0. |
| **`loCCN`** **`hiCCN`** | (optional) | Using these parameter, you can use MIDI continuous controllers to filter whether or not a note should be played. This lets you, for example, have one set of samples that get played when the piano sustain pedal is down and another set that get played when it is up. Each time a MIDI CC value comes for a specific CC#, the engine stores that value. When a "note on" signal is received, the engine makes a decision (based on the last received value and the range defined by these attributes) about whether or not this sample should be played. If you use `loCCN`, you must also use a corresponding `hiCCN` for the same MIDI CC number so that you are defining a range of values. Example: `loCC64="90"` and `hiCC64="127"` would mean that a "note on" message will only trigger this sample if the last received value for CC64 (Sustain Pedal) is between 90 and 127. This can also be set at the `<group>` level. Default:-1 (off) |
| **`start`**                 | (optional) | The frame/sample position of the start of the sample audio. This is useful if the sample starts midway through the audio file. Default: 0 |
| **`end`**                   | (optional) | The frame/sample position of the end of the sample audio. The is useful is the zone ends before the end of the audio file. Default: the file's length in samples minus 1. |
| **`tuning`**                | (optional) | A fine-tuning number (in semitones) for changing the note pitch. e.g 1.0 would be a half-step up. Default: 0 |
| **`volume`**                | (optional) | The volume of the sample. Value can be in linear 0.0-1.0 or in decibels. If it's in decibels you must append dB after the value (example: "3dB"). Default: 1.0  |
| **`pan`**                   | (optional) | A number of -100 to 100. -100 in panned all the way to the left, 100 is panned all the way to the right. This can also be set at the `<group>` or `<groups>` levels. Default: 0 |
| **`pitchKeyTrack`**         | (optional) | A number from 0.0 to 1.0. 0 means that the pitch will stay the same regardless of what note is played. 1 means that the pitch will increase by one semitone when the note increases by one semitone (i.e. normal key pitch tracking). This can also be set at the `<group>` level. Default: 1 |
| **`tuningIgnoresKeyTrack`** | (optional) | Whether tuning still applies when `pitchKeyTrack` is below 1. Normally tuning is added to the played note before key tracking, so it shrinks along with `pitchKeyTrack` and has no effect at all when `pitchKeyTrack` is 0. Set this to `true` to apply `globalTuning`, `groupTuning` and `tuning` in full whatever `pitchKeyTrack` is set to. Useful for unpitched or fixed-pitch groups that still need tuning. Can be set on `<groups>`, `<group>` or `<sample>`. Default: false. Requires Decent Sampler 1.36.1. |
| **`glideTime`** | (optional) | The glide/portamento time in seconds for this sample. A value of 0.0 means no portamento. Inherits from \`<group>\` or \`<groups>\` level if not specified. Default: 0.0 |
| **`glideMode`** | (optional) | Controls the glide/portamento behavior for this sample. Possible values: \`always\`, \`legato\`, or \`off\`. Inherits from \`<group>\` or \`<groups>\` level if not specified. Default: \`legato\` |
| **`returnToHeldNote`** | (optional) | See [Monophonic instruments: returning to a held note](#monophonic-instruments-returning-to-a-held-note). Inherits from `<group>` or `<groups>` level if not specified. Default: `false` |
| **`glideRetrigger`** | (optional) | See [Monophonic instruments: legato glides without retriggering](#monophonic-instruments-legato-glides-without-retriggering). Inherits from `<group>` or `<groups>` level if not specified. Default: `true`. Requires Decent Sampler 1.41.0. |
| **`trigger`**               | (optional) | Valid values: `attack` means a sample is played when the *note on* message is received. `release` means the sample is played when the *note off* message is received (aka a release trigger). `first` means that the sample will only be played if no other notes are playing. `legato` means that the sample will only be played if _some_ other notes are already playing. `continuous` means that the sample will always play. This can also be set at the `<group>` level. Default: `attack`. |  
| **`releaseTriggerDecay`**   | (optional) | Controls the volume decay rate for release-triggered samples based on how long the note was held. When a release trigger sample plays, its volume decreases based on the time elapsed since the note was initially pressed. That time runs until the release sample starts: when the key comes up or, if the sustain pedal is down, when the pedal lifts. It is measured in audio time, so offline bounces (which render faster than real time) sound the same as real-time playback; before Decent Sampler 1.41.0 they had almost no decay. The value can be specified in two formats: **Decibel format (recommended):** Append "dB" to specify decay in decibels per second. For example, `"3dB"` means the volume decreases by 3dB for each second the note was held. If you specify a positive dB value, it will be automatically converted to negative (decay direction). **Linear format:** A decimal value between 0.0 and 1.0 specifying the linear gain decay factor per second. For example, `0.3` means the volume decreases by a factor of 0.3 each second. This is useful for piano pedal-up samples and other release triggers where shorter notes should have louder release samples. This can also be set at the `<group>` or `<groups>` levels. Default: 0.0 (no decay). |
| **`loHoldTime`** **`hiHoldTime`** | (optional) | For release-triggered samples (`trigger="release"`) only: a range, in seconds, of how long the key must have been held for this sample to play. This works like `loVel`/`hiVel` for velocity, and lets you play one release sample after short notes and another after long ones. The range includes `loHoldTime` and excludes `hiHoldTime`, so adjacent ranges such as `hiHoldTime="0.5"` on one group and `loHoldTime="0.5"` on another never both play: a note held for exactly 0.5 seconds plays only the second. The hold time runs from the key going down to the key coming up. If the sustain pedal is down, the release sample still waits for the pedal to lift, as it always has, but which sample plays is decided by how long the key itself was held. Each note is timed separately, so the other notes held around it (legato playing) make no difference, and a note played again on the same key starts a new hold time. On samples with any other trigger these attributes are ignored. They can also be set at the `<group>` or `<groups>` levels. Default: no limit (`loHoldTime` 0, no `hiHoldTime`). Requires Decent Sampler 1.41.0. |
| **`tags`**                  | (optional) | A command-separated list of tags. Example: tags="rt,mic1". These are useful when controlling volumes using tags. See Appendix D. |  
| **`onLoCCN`** **`onHiCCN`** | (optional) | If you want a sample to be triggered when a MIDI CC controller message comes in, for example for piano pedal down and pedal up samples, you use these attributes to specify the range of values that should trigger the sample. If you use `onLoCCN`, you must also use a corresponding `onHiCCN` for the same MIDI CC number. Example: `onLoCC64="90"` and `onHiCC64="127"` would mean that values of CC64 (Sustain Pedal) between 90 and 127 will trigger the given sample. This can also be set at the `<group>` level. Default:-1 (off) |
| **`playbackMode`**          | (optional) | By default, the choice of playback engine is left up to the discretion of the user–they can set this in the Preferences screen. However, a sample creator can override this setting by setting the playbackMode for a specific sample, a group, or the entire instrument. Possible values are `memory`, `disk_streaming`, and `auto` (default). |
| **`sampleMode`**            | (optional) | How the sample is played. `normal` (the default) plays it as usual. `slice_stretch` plays it as a loop that keeps in time with the host's tempo; see **Slice Stretch** below. `slice_keys` plays one slice of it on each key; see **Slice Keys** below. `spectral_stretch` and `solo_stretch` make the key change only the pitch, so the sample plays for the same length on every key (or follows the host's tempo); see **Spectral Stretch and Solo Stretch** below. This can also be set at the `<group>` or `<groups>` level. Requires Decent Sampler 1.37.0 (`slice_keys`: 1.39.0; `spectral_stretch` and `solo_stretch`: 1.42.0). |
| **`delay`**                 | (optional) | A delay time before the sample starts playing. The value is a decimal number (integer or float) that specifies the delay amount. The unit of measurement is controlled by the `delayUnit` attribute. A control or modulator can change it through the `SAMPLE_DELAY` binding parameter; see [Appendix B](appendix-b-the-binding-element). Default: 0 |
| **`delayUnit`**             | (optional) | Specifies the unit of measurement for the `delay` attribute. Valid values are: `seconds` (time-based delay), `beats` (tempo-based delay), and `samples` (sample-accurate delay). Default: `seconds` |
| **`retriggerEnabled`**      | (optional) | Enables pattern retriggering for creating repeating sample sequences. When enabled, after the initial delay sequence completes, all samples in the group will retrigger according to the retriggerInterval. This allows creating looping drum patterns and rhythmic sequences from delayed samples. This can also be set at the `<group>` or `<groups>` levels. Default: `false` |
| **`retriggerInterval`**     | (optional) | The time interval between pattern repetitions when retriggerEnabled is true. This determines how long to wait before retriggering the entire delay sequence. The unit is specified by the retriggerIntervalUnit attribute. This can also be set at the `<group>` or `<groups>` levels. Default: 4.0 |
| **`retriggerIntervalUnit`** | (optional) | Specifies the unit of measurement for the `retriggerInterval` attribute. Valid values are: `seconds` (interval in seconds), `beats` (interval in musical beats - stays synchronized with host tempo), and `samples` (interval in audio samples). This can also be set at the `<group>` or `<groups>` levels. Default: `beats` |

**Looping**

| Attribute                |            | Description       |
|--------------------------|------------| ------------------|
| **`loopStart`**          | (optional) | The frame/sample position of the start of the sample's loop. If this is not specified, but the sample is a wave file with embedded loop markers, those will be used instead. Default: 0 |
| **`loopEnd`**            | (optional) | The frame/sample position of the end of the sample's loop. If this is not specified, but the sample is a wave file with embedded loop markers, those will be used instead. Default: the file's length in samples minus 1. |
| **`loopCrossfade`**      | (optional) | When loop crossfades are used, instead of simply looping at a specific end point, a portion of the audio from before the loop point is faded in just as the audio from the end of the loop is faded out. In this way, smooth audio loops can be achieved on samples that weren't specifically prepared as looping. This parameter is used for specifying the length of the crossade region in frames/samples. This can also be set at the `<group>` level. Default: 0 (crossfades off). |
| **`loopCrossfadeMode`**  | (optional) | This parameter is used to specify the curve used for crossfading when loop crossfades are turned on. This can also be set at the `<group>` level. Value values: `linear`,  `equal_power`. Default: `equal_power`. |
| **`loopEnabled`**        | (optional) | A boolean value indicating whether or not the loop should be used. Valid values: true, false |
| **`loopDuringRelease`**  | (optional) | Whether the loop keeps playing after the note is released. Set this to `false` for samples that have a recorded ending after the loop, such as a sustained note followed by its natural decay: when the note is released, the sample leaves the loop and plays on through the audio after the loop end. If the note is released partway through the loop's crossfade, the loop goes round once more before it lets go, so the change is always smooth. The release envelope still applies, so make the `release` time long enough for the ending to be heard. This can also be set at the `<group>` or `<groups>` level. Valid values: true, false. Default: true. Requires Decent Sampler 1.36.1. |

**Slice Stretch (loops that follow the tempo)**

Setting `sampleMode="slice_stretch"` turns a sample into a loop that plays in time with the host's tempo, like the Beats warp mode in Ableton Live. Drum loops are the obvious use. The loop is cut into slices, and each slice starts on its own beat at the current tempo, so the groove speeds up and slows down with the song while its pitch stays the same.

The note you play sets the pitch of every slice. Playing the `rootNote` plays the loop as recorded. Playing an octave higher plays each slice an octave up and twice as fast, but the slices still land on the same beats, so the rhythm doesn't change.

Pressing a key plays the loop from the beginning, and it repeats for as long as the key is held. When the key is released, the release envelope fades it out as usual. `start` and `end` set the part of the file that makes up the loop. Slice-stretch samples always play from memory, whatever `playbackMode` says. Requires Decent Sampler 1.37.0.

Decent Sampler needs to know two things: how long the loop is, and where the slices are.

- **How long the loop is.** Set `beats` to the loop's length in beats, or `originalTempo` to the tempo it was recorded at. If you set neither, Decent Sampler guesses, assuming the loop is 1, 2, 4, 8, 16... beats long and picking the length that puts its tempo closest to 120 BPM. Setting one of them is more reliable.
- **Where the slices are.** Decent Sampler uses the `slices` attribute if there is one. Otherwise it uses the cue points (markers) saved in the WAV file, which many audio editors and hardware samplers can write. Otherwise it cuts the loop into equal slices on a grid, every 16th note by default (`sliceGrid`).

**REX loops.** A loop saved by ReCycle (`.rx2`, `.rex` or `.rcy`) already knows its length, its loop points and where its slices are, so with `sampleMode="slice_stretch"` it needs nothing else: Decent Sampler takes `beats`, `start`/`end` and the slices from the file. Anything the preset sets itself (`beats`, `originalTempo`, `start`, `end`, `slices`) still takes priority. REX loops also default to `sliceLoopMode="off"`, because ReCycle stores the silence after each hit and the loop sounds as it did in ReCycle that way. A REX file can also be used with `sampleMode="normal"`, like any other sample. Requires Decent Sampler 1.39.0.

```xml
<group sampleMode="slice_stretch">
  <sample path="Samples/Funky Break.rx2" rootNote="60" loNote="48" hiNote="72"/>
</group>
```

When the host tempo is slower than the loop's own tempo, or a note above the `rootNote` makes each slice play faster, a slice runs out before the next one is due. `sliceLoopMode` decides what fills that gap, and `sliceEnvelope` shapes each slice. The Preset Editor (**File > Developer Tools > Preset Editor...**) can set all of this up for you: choose **Slice Stretch** as the sample's mode, and then drag, add and remove slice markers on the waveform, or slice the loop at its transients.

| Attribute            |            | Description       |
|----------------------|------------| ------------------|
| **`beats`**          | (optional) | The length of the loop in beats (quarter notes). A two-bar loop in 4/4 is `beats="8"`. Takes priority over `originalTempo`. This can also be set at the `<group>` or `<groups>` level. |
| **`originalTempo`**  | (optional) | The tempo, in BPM, the loop was recorded at. Used to work out the loop's length when `beats` isn't set. This can also be set at the `<group>` or `<groups>` level. |
| **`slices`**         | (optional) | Where each slice starts, as a list of frame/sample positions in the file, separated by spaces (commas also work). Example: `slices="0 11025 22050 33075"`. The start of the loop is always the start of the first slice, so it doesn't need to be listed. Points outside `start` and `end` are ignored. This can also be set at the `<group>` or `<groups>` level. |
| **`sliceGrid`**      | (optional) | The note length used to slice the loop when it has neither a `slices` attribute nor cue points, written as a fraction of a bar: `1/4`, `1/8`, `1/16`, `1/32` and so on. Coarser slices keep more of each hit intact; finer ones follow the tempo more closely. This can also be set at the `<group>` or `<groups>` level. Default: `1/16` |
| **`sliceLoopMode`**  | (optional) | What fills the gap when a slice ends before the next one is due. `off` leaves silence. `forward` loops the second half of the slice until the next one starts. `back_and_forth` plays that part forwards and backwards in turn. This can also be set at the `<group>` or `<groups>` level. Default: `forward`, or `off` for REX loops |
| **`sliceEnvelope`**  | (optional) | A fade applied to every slice, from 0 to 100. At 100 the slices play at full level until the next one starts. Lower values make each slice die away sooner, for a tighter, choppier sound; at slow tempos this also hides the gaps. This can also be set at the `<group>` or `<groups>` level. Default: 100 |

```xml
<groups attack="0" decay="0" sustain="1" release="0.1">
  <!-- A two-bar drum loop. Play note 60 to hear it as recorded, at any tempo. -->
  <group sampleMode="slice_stretch" beats="8" sliceGrid="1/16" sliceLoopMode="forward">
    <sample path="Samples/Drum Loop.wav" rootNote="60" loNote="48" hiNote="72"/>
  </group>
</groups>
```

`sliceEnvelope`, `sliceLoopMode` and `sliceGrid` can be controlled from the user interface through bindings, and `sliceEnvelope` can be modulated by LFOs and envelopes. See `SLICE_ENVELOPE`, `SLICE_LOOP_MODE` and `SLICE_GRID` in [Appendix B](appendix-b-the-binding-element).

**Slice Keys (one slice per key)**

Setting `sampleMode="slice_keys"` spreads a sliced loop across the keyboard, the way REX players and many hardware samplers do: the zone's `loNote` plays the first slice, the next key up plays the second, and so on. Each slice plays at its original pitch, whichever key plays it, so the hits can be played and re-sequenced individually. Keys past the last slice are silent. Requires Decent Sampler 1.39.0.

The slices come from the same places as in Slice Stretch: the `slices` attribute, then the cue points in a WAV file or the slices in a REX file, then a grid (`sliceGrid`, which needs the loop's length from `beats` or `originalTempo`). A slice plays to its own end, or until the key is released, when the release envelope fades it out. `sliceEnvelope` shortens every slice, as it does in Slice Stretch; `sliceLoopMode` doesn't apply. Pitch bend, `tuning` and pitch modulation still change the pitch. Slice-keys samples always play from memory.

Set `hiNote` to cover as many keys as there are slices. In the Preset Editor, choosing **Slice Keys** as the sample's mode does this for you.

```xml
<groups attack="0" decay="0" sustain="1" release="0.05">
  <!-- A REX loop with 8 slices: C1 to G1 play them in order. -->
  <group sampleMode="slice_keys">
    <sample path="Samples/Funky Break.rx2" rootNote="60" loNote="36" hiNote="43"/>
  </group>
</groups>
```

**Spectral Stretch and Solo Stretch (the same length on every key)**

Normally a sample played above its `rootNote` plays faster and shorter, and below it slower and longer. With `sampleMode="spectral_stretch"` or `sampleMode="solo_stretch"`, the key changes only the pitch: every key plays the sample for its own length, the way a real instrument's notes last as long as they're held, not shorter as they go up. Everything else that changes the pitch (`pitchKeyTrack`, `tuning` and its modulation, pitch bend, glide, MPE) also changes only the pitch. Requires Decent Sampler 1.42.0.

The two modes differ in how they do it:

- **Spectral Stretch** works on anything: chords, pads, drum loops, whole mixes. Each note starts with the sample as recorded and changes over to the stretched sound about 60 ms in, so attacks stay crisp.
- **Solo Stretch** is for a single pitched voice: a solo instrument or a singer, one note at a time per sample. It keeps the sound's waveform, attack and vibrato more faithfully than Spectral Stretch, and costs less to play, but each sample has to be analysed first. That happens in the background when the preset loads, usually in well under a second per sample; until it's done, notes play as Spectral Stretch. The result is saved on the user's computer, so the next load is immediate. A sample with no clear pitch, such as a drum loop, always plays as Spectral Stretch, and the Preset Editor's Validate Preset says so. A stereo sample keeps its stereo image, though a stereo sample costs about twice as much to play as a mono one.

```xml
<groups attack="0" decay="0" sustain="1" release="0.3">
  <group sampleMode="solo_stretch">
    <sample path="Samples/Violin G3.wav" rootNote="55" loNote="48" hiNote="72"/>
  </group>
</groups>
```

**Following the host's tempo.** If a sample has `beats` or `originalTempo` (the same attributes as Slice Stretch, see the table above), its length follows the host's tempo instead: an 8-beat loop lasts 8 beats at any tempo, and keeps up when the tempo changes during a note. Unlike Slice Stretch, nothing is guessed: without `beats` or `originalTempo`, a sample keeps its own length. A REX loop's own length counts. As in Slice Stretch, a note starts at the beginning of the sample when it's played, not lined up with the host's bar.

```xml
<group sampleMode="spectral_stretch" beats="8">
  <sample path="Samples/Pad Loop.wav" rootNote="60" loNote="48" hiNote="72"/>
</group>
```

**Loops and release.** `loopStart`, `loopEnd`, `loopEnabled`, `loopCrossfade` and `loopDuringRelease` work as usual, in the sample's own time: a sustain loop holds the note for as long as the key is down, at the stretched speed. With `loopDuringRelease="false"`, releasing the key leaves the loop and plays the rest of the sample, still stretched.

Things to know:

- Both modes always play from memory, whatever `playbackMode` says.
- Both cost more processor time than normal playback. Spectral Stretch is the more expensive of the two: on a Raspberry Pi 5, 16 notes at once take about a third of one core. Up to 32 Spectral Stretch notes play at once; a 33rd takes over from the oldest.
- Solo Stretch's analysis takes memory as well as the sample itself: about 100 to 160 KB per second of audio, so a library with 25 minutes of Solo Stretch samples needs roughly another 150 to 250 MB.
- Notes can't be started partway through the sample by modulating its start, and the samples can't be played in reverse. Samples longer than 100 seconds are cut off at 100 seconds, as in the other modes that play from memory.
- In the Preset Editor, choose **Spectral Stretch** or **Solo Stretch** as the sample's **Mode**. The **Tempo** section that appears then switches between **Own length** and **Follows tempo**, with the beats and original tempo.

**Amplitude Envelope**

Each sample has its own ADSR amplitude envelope. 

| Attribute         |            | Description       |
|-------------------|------------| ------------------|
| **`ampEnvEnabled`**      | (optional) | Turns the outer amplitude envelope (the `attack`/`decay`/`sustain`/`release` attributes) on and off. Setting it to `false` makes a sample play as a one-shot: it runs to the end of the file and is unaffected by when you release the key, which is usually what you want for drums, percussion and sound effects. Without it, the usual way people approximate this is a very long decay or release with a logarithmic curve, which is fiddly and never quite right. On an oscillator this is only honoured for `waveform="fm6op"` with DX7 operator envelopes, which can end the note by themselves; other waveforms have no internal envelope, so the request is ignored rather than leaving the note sounding forever. Valid values are: `false` and `true` (default).  |
| **`ampEnvDelay`** | (optional) | The length in seconds of the amplitude envelope's delay stage: the note starts on time but stays silent for this long, then its attack begins. Because the sample is already playing, it fades in partway through. This is different from `delay`, which starts the whole note later. This can also be set at the `<group>` or `<groups>` levels. Default: 0 |
| **`attack`**      | (optional) | The attack time in seconds of the amplitude envelope of this zone. This can also be set at the `<group>` or `<groups>` levels. Can also be written `ampEnvAttack`; if an element has both, `ampEnvAttack` wins. |
| **`ampEnvHold`**  | (optional) | The length in seconds of the amplitude envelope's hold stage: after the attack, the note stays at full level for this long before its decay begins. This can also be set at the `<group>` or `<groups>` levels. Default: 0 |
| **`decay`**       | (optional) | The decay time in seconds of the amplitude envelope of this zone.  This can also be set at the `<group>` or `<groups>` levels. Can also be written `ampEnvDecay`; if an element has both, `ampEnvDecay` wins. |
| **`sustain`**     | (optional) | The sustain level (0.0 - 1.0) of the amplitude envelope of this zone.  This can also be set at the `<group>` or `<groups>` levels. Can also be written `ampEnvSustain`; if an element has both, `ampEnvSustain` wins. |
| **`release`**     | (optional) | The release time in seconds of the amplitude envelope of this zone. This can also be set at the `<group>` or `<groups>` levels. Can also be written `ampEnvRelease`; if an element has both, `ampEnvRelease` wins. |

The curve shapes of the attack, decay, and release zones can be changed as well. All three of the of the following parameters use the same system: a value from -100 to 100 that determines the shape of the curve. **-100 is a logarithmic curve, 0 is a linear curve, and 100 is an exponential curve.**

<p align="center">
<img alt="-100 is a logarithmic curve, 0 is a linear curve, and 100 is an exponential curve" src="_static/images/adsr-curves.png" title="ADSR Curves" style="max-width: 535px;" />
</p>

| Attribute          |            | Description                                                                                                                           | Default Value      |
|--------------------|------------| --------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| **`attackCurve`**  | (optional) | A value from -100 to 100 that determines the shape of the attack curve. This can also be set at the `<group>` or `<groups>` levels. Note that setting this on a group stops an instrument-level `ENV_ATTACK_CURVE` binding from having any effect on that group; see Appendix B.   | -100 (logarithmic) |
| **`decayCurve`**   | (optional) | A value from -100 to 100 that determines the shape of the decay curve. This can also be set at the `<group>` or `<groups>` levels.    |  100 (exponential) |
| **`releaseCurve`** | (optional) | A value from -100 to 100 that determines the shape of the release curves. This can also be set at the `<group>` or `<groups>` levels. |  100 (exponential) |

**Round Robins**

Round robins allow different samples to be played each time a zone is triggered. This is especially useful with sounds that have short attacks (such as drums), and is a great way to keep your sample libraries from sounding fake. In order for round robins to work, you must specify both a `seqMode` and a `seqPosition` for all samples. If you have several different sets of round robins with different lengths, you'll want to set the `seqLength` value as well. There are several round-robin modes:

- `round_robin`: This causes samples to be triggered sequentially according to their `seqPosition` values.
- `random`: This causes random samples to be chosen from within the group of samples. If there are more than two round robins, then the algorithm makes sure not to hit the same one twice in a row.
- `true_random`: This causes random samples to be chosen from within the group of samples.
- `always`: This just turns round robins off.

| Attribute         |            | Description                                                                                                                                                                                                                                    |
|:------------------|:-----------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`seqMode`**     | (optional) | Valid values are `random`, `true_random`, `round_robin`, and `always`. A value indicating the desired round robin behavior for this sample or group of samples. This can also be set at the `<group>` and `<groups>` levels. Default: `always` |
| **`seqLength`**   | (optional) | The length of the round robin queue. This can also be set at the `<group>` or `<groups>` levels. If this is left out, then the engine will try to auto-detect the length of the roudn robin sequence. Default: 0                               |
| **`seqPosition`** | (optional) | A number indicating this zone's position in the round robin queue. This can also be set at the `<group>` level. Default: 1                                                                                                                     |

**Voice-Muting / Legato**

**Looping**

| Attribute            |            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|:---------------------|:-----------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`silencedByTags`** | (optional) | A command-separated list of tags. Example: tags="rt,mic1". If a sample containing one of these tags gets triggered, then this sample will be stopped. This is useful when setting up drums as it will allow you mute one hi-hat when another hi-hat plays. See Appendix D.                                                                                                                                                                                                  |
| **`silencingMode`**  | (optional) | Controls how quickly voices get silenced. `fast` = within a few milliseconds (a 5 ms fade, so the cut doesn't click; a voice with `ampEnvEnabled="false"` stops at once); `normal` = triggers the sample's release phase. This second option, when used in conjunction with the `release` attribute, allows you to specify a longer release time. Values: `fast`, `normal`. Default: `fast`                                                                                                                                                                                           |
| **`silencingDecay`** | (optional) | Specifies a custom fade-out time in seconds when a voice is silenced by the `silencedByTags` mechanism or tag polyphony limits. When set to a value greater than 0, this overrides the `silencingMode` behavior and uses the specified decay time for the fade-out. This provides precise control over silencing transitions. For example, `silencingDecay="0.05"` creates a 50ms fade-out. Default: 0 (uses `silencingMode` instead)                                      |
| **`previousNotes`**  | (optional) | Only play this sample if the previously triggered note equals one of these notes. Format: a comma-separated list of MIDI note numbers (from 1 to 127) of the note.                                                                                                                                                                                                                                                                                                          |
| **`legatoInterval`** | (optional) | This is similar to the `previousNote` attribute. This causes the engine to only play the sample if the previously triggered note is exactly this semitone distance from the previous note. For example, if the note for which this sample is being triggered is a C3 and the `legatoInterval` is set to `-2`, then the sample will only play if the previous note was a D3 because D3 minus 2 semitones equals C3. Format: This can be a positive or negative whole number. |

**Routing Audio**

My default all audio is routed to the main output. However, using the attributes below you can route audio to any of the 16 buses or directly to any one of the 16 auxiliary outputs. You can also specify the volume of the audio being sent to each output.

| Attribute         |            | Description       |
|-------------------|------------| ------------------|
| **`output1Target`** | (optional) | The first audio output for this sample. This is a string that specifies the audio output that the sample should be routed to. The available options are `MAIN_OUTPUT` (the main audio output), `NO_OUTPUT` (audio is not routed anywhere), `BUS_1` (the first bus defined in the `<buses>` element), `BUS_2` (the second bus), ..., `BUS_16` (bus 16), `AUX_STEREO_OUTPUT_1` (auxiliary output 1), `AUX_STEREO_OUTPUT_2` (auxiliary output 2), ..., `AUX_STEREO_OUTPUT_16` (auxiliary output 16). Default: `MAIN_OUTPUT` |
| **`output2Target`** | (optional) | The second audio output for this sample. This is a string that specifies the audio output that the sample should be routed to. The available options are the same as for `output1Target`. Default: `NO_OUTPUT` |
| **`output3Target`** | (optional) | The third audio output for this sample. This is a string that specifies the audio output that the sample should be routed to. The available options are the same as for `output1Target`. Default: `NO_OUTPUT` |
| **`output4Target`** | (optional) | The fourth audio output for this sample. This is a string that specifies the audio output that the sample should be routed to. The available options are the same as for `output1Target`. Default: `NO_OUTPUT` |
| **`output5Target`** | (optional) | The fifth audio output for this sample. This is a string that specifies the audio output that the sample should be routed to. The available options are the same as for `output1Target`. Default: `NO_OUTPUT` |
| **`output6Target`** | (optional) | The sixth audio output for this sample. This is a string that specifies the audio output that the sample should be routed to. The available options are the same as for `output1Target`. Default: `NO_OUTPUT` |
| **`output7Target`** | (optional) | The seventh audio output for this sample. This is a string that specifies the audio output that the sample should be routed to. The available options are the same as for `output1Target`. Default: `NO_OUTPUT` |
| **`output8Target`** | (optional) | The eighth audio output for this sample. This is a string that specifies the audio output that the sample should be routed to. The available options are the same as for `output1Target`. Default: `NO_OUTPUT` |
| **`output1Volume`** | (optional) | The volume of the audio being sent to the sample's first output. This is a floating-point number between 0.0 and 1.0, where 0.0 is silent and 1.0 is full volume. Default: 1.0 |
| **`output2Volume`** | (optional) | The volume of the audio being sent to the sample's second output. This is a floating-point number between 0.0 and 1.0, where 0.0 is silent and 1.0 is full volume. Default: 1.0 |
| **`output3Volume`** | (optional) | The volume of the audio being sent to the sample's third output. This is a floating-point number between 0.0 and 1.0, where 0.0 is silent and 1.0 is full volume. Default: 1.0 |
| **`output4Volume`** | (optional) | The volume of the audio being sent to the sample's fourth output. This is a floating-point number between 0.0 and 1.0, where 0.0 is silent and 1.0 is full volume. Default: 1.0 |
| **`output5Volume`** | (optional) | The volume of the audio being sent to the sample's fifth output. This is a floating-point number between 0.0 and 1.0, where 0.0 is silent and 1.0 is full volume. Default: 1.0 |
| **`output6Volume`** | (optional) | The volume of the audio being sent to the sample's sixth output. This is a floating-point number between 0.0 and 1.0, where 0.0 is silent and 1.0 is full volume. Default: 1.0 |
| **`output7Volume`** | (optional) | The volume of the audio being sent to the sample's seventh output. This is a floating-point number between 0.0 and 1.0, where 0.0 is silent and 1.0 is full volume. Default: 1.0 |
| **`output8Volume`** | (optional) | The volume of the audio being sent to the sample's eighth output. This is a floating-point number between 0.0 and 1.0, where 0.0 is silent and 1.0 is full volume. Default: 1.0 |

### The &lt;oscillator&gt; element

The `<oscillator>` element allows you to add synthesized waveforms to your instrument, which can be used alongside or instead of traditional audio samples. Oscillators are useful for creating sub-bass layers, adding harmonic content, or building entirely synthesized instruments within DecentSampler.

Oscillators live inside `<group>` elements, just like `<sample>` elements. Each group can contain samples, an oscillator, or both, allowing you to layer oscillators with samples within the same group or create multi-oscillator patches by using multiple groups.

**Basic Usage:**

The simplest oscillator configuration requires only a waveform type:

```xml
<group name="Sub Bass" volume="0.6" groupTuning="-12">
    <oscillator waveform="sine" />
</group>
```

This creates a sine wave oscillator tuned one octave below the played note.

**Attributes:**

The `<oscillator>` element itself has only one attribute:

| Attribute | Required/Optional | Description | Default |
|-----------|-------------------|-------------|---------|
| **`waveform`** | (optional) | The waveform shape. Valid values: `sine`, `saw`, `square`, `triangle`, `noise` (or `white_noise`), `pluck1`, `wavetable`, `harmonic`, `formant`, `fm6op`. | `sine` |
| **`polyphony`** | (optional) | How many voices this oscillator may sound at once. Omit for no limit. Set it to `1` to make the oscillator monophonic, which is what makes `glideMode` behave like portamento on a classic synth. See [Polyphony and glide](#polyphony-and-glide) below. | (no limit) |
| **`returnToHeldNote`** | (optional) | With `polyphony="1"`: releasing the sounding note goes back to the most recently pressed key still held, gliding back if `glideMode` allows it. See [Monophonic instruments: returning to a held note](#monophonic-instruments-returning-to-a-held-note). | `false` |
| **`glideRetrigger`** | (optional) | With `polyphony="1"` and glide on: `false` makes a legato glide to a new key carry on the sounding note, with no new attack. See [Monophonic instruments: legato glides without retriggering](#monophonic-instruments-legato-glides-without-retriggering). Requires Decent Sampler 1.41.0. | `true` |
| **`damping`** | (optional) | **Only for `pluck1` waveform.** Controls the decay time of the plucked string. Range: 0.0 to 1.0. Lower values (closer to 0.0) create heavily damped, shorter sounds. Higher values (closer to 1.0) create minimal damping with longer, more resonant decay. This simulates the natural damping characteristics of string materials and playing techniques. | `0.5` |
| **`pluckType`** | (optional) | **Only for `pluck1` waveform.** Blends between different excitation signals to control the timbral character. Range: 0.0 to 1.0. At 0.0, the oscillator uses a smooth triangle wave excitation producing a softer, mellower tone. At 1.0, it uses a noise burst excitation producing a brighter, more aggressive attack with richer harmonics. Intermediate values blend between the two extremes. | `0.5` |
| **`wavetableFile`** | (optional) | **Only for `wavetable` waveform.** Path to the multi-frame wavetable `.wav` file, relative to the `.dspreset` file. The file should contain all wavetable frames concatenated in a single audio file. If the file contains a `clm ` RIFF chunk (Serum-compatible format), the frame size is detected automatically. | (none) |
| **`wavetableFrameSize`** | (optional) | **Only for `wavetable` waveform.** Number of audio samples per wavetable frame. When the wavetable file contains a `clm ` RIFF chunk, this value is read automatically and any explicit setting is overridden. | `2048` |
| **`wavetablePosition`** | (optional) | **Only for `wavetable` waveform.** The initial playback position within the wavetable, expressed as a normalized value from 0.0 (first frame) to 1.0 (last frame). Intermediate values produce a linear crossfade between adjacent frames. Can be animated using the `OSCILLATOR_WAVETABLE_POSITION` binding parameter. | `0.0` |
| **`randomPhase`** | (optional) | **Only for `wavetable` waveform.** When `true`, each note-on randomizes the oscillator's start phase instead of always resetting to zero. Strongly recommended when layering multiple wavetable groups (e.g. detuned unison voices) to prevent phase cancellation between voices. Has no effect on other waveform types. | `false` |
| **`wavetableFrameInterpolation`** | (optional) | **Only for `wavetable` waveform.** Controls whether adjacent wavetable frames are linearly crossfaded as the position moves. When `true` (default), the position knob smoothly interpolates between adjacent frames — ideal for morphing wavetables where intermediate timbres are musically meaningful. When `false`, the oscillator snaps to the nearest integer frame with no crossfading — useful for wavetables that contain discrete, unrelated shapes (e.g. sine, triangle, saw, square) where blended intermediates are unwanted. Can be changed at runtime via the `OSCILLATOR_WAVETABLE_FRAME_INTERPOLATION` binding parameter. | `true` |

When using `waveform="harmonic"`, you can define additive harmonic content using these optional attributes (typically set on the parent `<group>` element):

| Attribute | Description | Default |
|-----------|-------------|----------|
| **`numPartials`** | Number of active harmonic partials. Integer range: 1–64. | `8` |
| **`harmonicTilt`** | Spectral tilt control for harmonic partials. Range: -1.0 to 1.0. Positive values reduce higher partials (darker tone), negative values emphasize higher partials (brighter tone). | `0.0` |
| **`harmonicOddEvenBalance`** | Crossfades between odd and even partial emphasis. Range: 0.0 to 1.0. `0.0` emphasizes odd partials, `1.0` emphasizes even partials, `0.5` is balanced. | `0.5` |
| **`harmonicNormalization`** | Loudness compensation amount for summed harmonic energy. Range: 0.0 to 1.0. `0.0` disables compensation, `1.0` applies full compensation. | `0.0` |
| **`harmonicPartial1Level`** … **`harmonicPartial64Level`** | Per-partial amplitude controls for partials 1–64. Each level is a floating-point value from 0.0 to 1.0. | `0.0` |

`harmonicPartial1Level` controls the fundamental, `harmonicPartial2Level` controls the first overtone, and so on.

When using `waveform="fm6op"`, set the FM parameters on the parent `<group>` element (they are inherited by the oscillator). All FM attributes are optional:

| Attribute | Description | Default |
|-----------|-------------|----------|
| **`fmAlgorithm`** | DX7-compatible algorithm number (1–32). Selects the operator routing topology—which operators are carriers (produce audio) and which are modulators. | `1` |
| **`fmOp1Ratio`** | Frequency ratio for operator 1 (primary carrier in most algorithms). Multiplies the played note frequency. `2.0` = one octave up, `0.5` = one octave down. | `1.0` |
| **`fmOp1Detune`** | DX7-compatible pitch detune for operator 1. Range -7 to +7. Uses the classic DX7 detune algorithm: higher pitch offsets at lower notes, smaller offsets at higher notes. `0` = no detune, positive values sharpen, negative values flatten. | `0` |
| **`fmOp1Mode`** | Frequency mode for operator 1. `ratio` (default) = frequency is a ratio of the played note. `fixed` = absolute frequency in Hz specified by `fmOp1FixedFreq`. | `ratio` |
| **`fmOp1FixedFreq`** | Fixed frequency in Hz for operator 1 when `fmOp1Mode="fixed"`. Ignored when mode is `ratio`. Useful for metallic/bell-like timbres. | `440.0` |
| **`fmOp1Level`** | Output/modulation level for operator 1. Range 0.0–1.0. | `1.0` |
| **`fmOp1VelocitySensitivity`** | Velocity sensitivity for operator 1. Range 0–7 (DX7 convention). `0` = no velocity response (full level regardless of velocity). `7` = maximum velocity scaling (level varies from 0 at vel=1 to full at vel=127). | `0` |
| **`fmOp1Feedback`** | Self-feedback amount for operator 1. Range 0.0–1.0. Note: only the physically correct feedback operator for each algorithm produces sound (usually Op6). | `0.0` |
| **`fmOp1Attack`** | ADSR attack time (seconds) for operator 1's internal envelope. A value of `-1` means the operator has no independent envelope and is gated only by the outer group ADSR. | `0.0` |
| **`fmOp1Decay`** | ADSR decay time (seconds) for operator 1. | `0.0` |
| **`fmOp1Sustain`** | ADSR sustain level (0.0–1.0) for operator 1. | `1.0` |
| **`fmOp1Release`** | ADSR release time (seconds) for operator 1. A value of `-1` (sentinel) lets the outer group ADSR control the release. | `-1.0` |
| **`fmOp2Ratio`** … **`fmOp6Ratio`** | Frequency ratios for operators 2–6. Same semantics as `fmOp1Ratio`. | `1.0` |
| **`fmOp2Detune`** … **`fmOp6Detune`** | Pitch detune for operators 2–6. Range -7 to +7. Same semantics as `fmOp1Detune`. | `0` |
| **`fmOp2Mode`** … **`fmOp6Mode`** | Frequency modes for operators 2–6. `ratio` or `fixed`. Same semantics as `fmOp1Mode`. | `ratio` |
| **`fmOp2FixedFreq`** … **`fmOp6FixedFreq`** | Fixed frequencies in Hz for operators 2–6 when respective mode is `fixed`. | `440.0` |
| **`fmOp2Level`** … **`fmOp6Level`** | Output/modulation levels for operators 2–6. Range 0.0–1.0. | `1.0` |
| **`fmOp2VelocitySensitivity`** … **`fmOp6VelocitySensitivity`** | Velocity sensitivity for operators 2–6. Range 0–7. Same semantics as `fmOp1VelocitySensitivity`. | `0` |
| **`fmOp2Feedback`** … **`fmOp6Feedback`** | Self-feedback amounts for operators 2–6. `fmOp6Feedback` is the primary feedback and affects all algorithms. | `0.0` |
| **`fmOp2Attack`** … **`fmOp6Attack`** | ADSR attack times for operators 2–6. | `0.0` |
| **`fmOp2Decay`** … **`fmOp6Decay`** | ADSR decay times for operators 2–6. | `0.0` |
| **`fmOp2Sustain`** … **`fmOp6Sustain`** | ADSR sustain levels for operators 2–6. Range 0.0–1.0. | `1.0` |
| **`fmOp2Release`** … **`fmOp6Release`** | ADSR release times for operators 2–6. `-1` = sentinel (outer ADSR controls). | `-1.0` |

**DX7-compatible operator envelope (optional).** Each operator can alternatively use a 4-stage DX7-style envelope instead of the ADSR above. Set `fmOpNEgType="dx7"` on the group to activate it, then provide the eight rate/level parameters:

| Attribute | Description | Default |
|-----------|-------------|----------|
| **`fmOp1EgType`** | Envelope type for operator 1. `adsr` = standard ADSR (default). `dx7` = 4-stage DX7-compatible envelope using integer rate/level parameters below. | `adsr` |
| **`fmOp1EgRate1`** … **`fmOp1EgRate4`** | Envelope rates R1–R4 for operator 1 (DX7 mode only). Range 0–99. Higher values are faster. R1 = attack rate, R2 = decay rate, R3 = sustain rate (holds at L3 while key is held), R4 = release rate. | `99, 99, 0, 99` |
| **`fmOp1EgLevel1`** … **`fmOp1EgLevel4`** | Envelope target levels L1–L4 for operator 1 (DX7 mode only). Range 0–99. L1 = peak after attack, L2 = level after first decay, L3 = sustain level (held while key is down), L4 = level after release. | `99, 99, 99, 0` |
| **`fmOp2EgType`** … **`fmOp6EgType`** | Envelope types for operators 2–6. Same as `fmOp1EgType`. | `adsr` |
| **`fmOp2EgRate1`** … **`fmOp6EgRate4`** | Envelope rates R1–R4 for operators 2–6 (DX7 mode only). Same semantics as `fmOp1EgRate1`–`fmOp1EgRate4`. | `99, 99, 0, 99` |
| **`fmOp2EgLevel1`** … **`fmOp6EgLevel4`** | Envelope levels L1–L4 for operators 2–6 (DX7 mode only). Same semantics as `fmOp1EgLevel1`–`fmOp1EgLevel4`. | `99, 99, 99, 0` |

#### Polyphony and glide

An oscillator takes a `polyphony` attribute: how many voices it may sound at once. Leave it off for
no limit - the same way a `<tag>` expresses it. Like the rest of an oscillator's attributes it can be
set on the `<oscillator>`, the `<group>` or `<groups>`, and the innermost one wins.

Set it to `1` to make the oscillator monophonic. This is what you want alongside `glideMode`: on a
classic synth, portamento assumes one voice sliding from note to note, whereas without a limit
every voice glides independently, which is rarely what a portamento control is expected to do.

```xml
<oscillator waveform="saw" polyphony="1" glideMode="legato" glideTime="0.4" />
```

This is a different thing from the `polyphony` on a `<tag>`. A tag's limit is cross-cutting and
spans groups, which is what tags are for; this one is a property of the sound itself. If both
apply, each is enforced independently, so the stricter of the two is what you hear.

The DX7 rate/level envelope uses the same integer parameter conventions as classic 6-operator DX7 synthesizers: rates and levels are both in the range 0–99, and the values are directly compatible with patch data from vintage hardware and standard DX7 patch banks. See [How to Use FM Synthesis](topic-how-to-use-fm-synthesis.md) for worked examples.

**DX7-compatible operator envelope (optional).** Each operator can alternatively use a 4-stage DX7-style envelope instead of the ADSR above. Set `fmOpNEgType="dx7"` on the group to activate it, then provide the eight rate/level parameters:

| Attribute | Description | Default |
|-----------|-------------|----------|
| **`fmOp1EgType`** | Envelope type for operator 1. `adsr` = standard ADSR (default). `dx7` = 4-stage DX7-compatible envelope using integer rate/level parameters below. | `adsr` |
| **`fmOp1EgRate1`** … **`fmOp1EgRate4`** | Envelope rates R1–R4 for operator 1 (DX7 mode only). Range 0–99. Higher values are faster. R1 = attack rate, R2 = decay rate, R3 = sustain rate (holds at L3 while key is held), R4 = release rate. | `99, 99, 0, 99` |
| **`fmOp1EgLevel1`** … **`fmOp1EgLevel4`** | Envelope target levels L1–L4 for operator 1 (DX7 mode only). Range 0–99. L1 = peak after attack, L2 = level after first decay, L3 = sustain level (held while key is down), L4 = level after release. | `99, 99, 99, 0` |
| **`fmOp2EgType`** … **`fmOp6EgType`** | Envelope types for operators 2–6. Same as `fmOp1EgType`. | `adsr` |
| **`fmOp2EgRate1`** … **`fmOp6EgRate4`** | Envelope rates R1–R4 for operators 2–6 (DX7 mode only). Same semantics as `fmOp1EgRate1`–`fmOp1EgRate4`. | `99, 99, 0, 99` |
| **`fmOp2EgLevel1`** … **`fmOp6EgLevel4`** | Envelope levels L1–L4 for operators 2–6 (DX7 mode only). Same semantics as `fmOp1EgLevel1`–`fmOp1EgLevel4`. | `99, 99, 99, 0` |

The DX7 rate/level envelope uses the same integer parameter conventions as classic 6-operator DX7 synthesizers: rates and levels are both in the range 0–99, and the values are directly compatible with patch data from vintage hardware and standard DX7 patch banks. See [How to Use FM Synthesis](topic-how-to-use-fm-synthesis.md) for worked examples.

All FM operator parameters can be modulated in real time using bindings with the parameter names `OSCILLATOR_FM_ALGORITHM`, `OSCILLATOR_FM_OP1_LEVEL` … `OSCILLATOR_FM_OP6_LEVEL`, `OSCILLATOR_FM_OP1_RATIO` … `OSCILLATOR_FM_OP6_RATIO`, and `OSCILLATOR_FM_OP1_FEEDBACK` … `OSCILLATOR_FM_OP6_FEEDBACK`. See [Appendix B](appendix-b-the-binding-element) fo independent per-operator ADSR envelope, and an optional DX7-compatible 4-stage rate/level

All other oscillator parameters are inherited from the parent `<group>` element.

**Waveform Types:**

- **\`sine\`**: A pure sine wave with no harmonics. Ideal for sub-bass and clean tones.
- **\`saw\`**: A sawtooth wave with rich harmonics. Great for bright, cutting sounds.
- **\`square\`**: A square wave with odd harmonics. Useful for hollow, reed-like tones.
- **\`triangle\`**: A triangle wave with fewer harmonics than saw. Produces a mellower tone.
- **\`noise\`** (or **\`white_noise\`**): White noise generator. Perfect for percussion textures, hi-hats, snares, wind sounds, and adding grit to other sounds.
- **`pluck1`**: A physical modeling oscillator based on digital waveguide synthesis that simulates plucked string behavior. Unlike traditional waveforms that cycle continuously, pluck1 generates a single excitation (like plucking a string) that decays naturally over time. Ideal for synthesizing plucked string instruments like guitar, bass, harp, koto, gayageum, and other stringed instruments. This oscillator includes two parameters for controlling the sound character: `damping` and `pluckType`.
- **`wavetable`**: A user-defined wavetable oscillator that reads frames from a multi-frame `.wav` file. The playback position (which frame is played) is controlled by the `wavetablePosition` attribute and can be scanned in real time using the `OSCILLATOR_WAVETABLE_POSITION` binding parameter—allowing LFOs, envelopes, MIDI CCs, or UI knobs to sweep through timbres. Supports Serum-compatible wavetable files with automatic frame size detection via the `clm ` RIFF chunk.
- **`harmonic`**: An additive oscillator that sums harmonic partials. Use `numPartials` to control how many partials are active (1–64), and `harmonicPartial1Level` … `harmonicPartial64Level` (0.0–1.0) to set each partial's level. Use `harmonicTilt` for brightness shaping, `harmonicOddEvenBalance` to bias odd/even harmonics, and `harmonicNormalization` for loudness compensation. These parameters are bindable and modulatable via oscillator harmonic binding parameters in [Appendix B](appendix-b-the-binding-element).
- **`fm6op`**: A 6-operator FM synthesizer implementing the 32 classic Yamaha DX7 algorithm topologies. Each algorithm defines which operators are carriers (they produce the final audio output) and which are modulators (they phase-modulate another operator to add harmonics). Every operator has its own frequency ratio, output level, feedback amount, an independent per-operator ADSR envelope, and an optional DX7-compatible 4-stage rate/level envelope. Set `fmAlgorithm` plus the `fmOp1`–`fmOp6` family of attributes on the parent `<group>` element. See [How to Use FM Synthesis](topic-how-to-use-fm-synthesis.md) for a full guide.
**Group-Level Parameters:**

Oscillators inherit and respect most of the same parameters as samples when set at the `<group>` level, including:
- \`groupTuning\` - Pitch adjustment in semitones
- \`loNote\` / \`hiNote\` - Note range triggering
- `loChannel` / `hiChannel` - MIDI channel range (ignored in MPE mode)
- \`attack\`, \`decay\`, \`sustain\`, \`release\` - ADSR envelope parameters
- \`attackCurve\`, \`decayCurve\`, \`releaseCurve\` - Envelope curve shapes
- \`volume\` - Oscillator group volume
- \`pan\` - Stereo positioning
- \`ampVelTrack\` - Velocity sensitivity
- \`pitchKeyTrack\` - Keyboard pitch tracking (0.0 to 1.0). A value of 0 means the oscillator stays at a fixed pitch regardless of which key is pressed. A value of 1 means normal keyboard tracking (default)
- \`glideTime\` - Portamento/glide time in seconds (inherited from \`<groups>\` level if not specified)
- \`glideMode\` - Portamento behavior: \`always\`, \`legato\`, or \`off\` (inherited from \`<groups>\` level if not specified)

**Modulation Support:**

Oscillators fully support modulation through bindings and modulators, just like samples:
- **GROUP_TUNING** - Modulate oscillator pitch (e.g., for vibrato LFOs)
- **GLOBAL_TUNING** - Global pitch modulation affects all oscillators
- **GROUP_VOLUME** - Modulate oscillator amplitude
- **AMP_VOLUME** - Control oscillator volume with UI controls or MIDI

Example with LFO vibrato:
```xml
<modulators>
    <lfo shape="sine" frequency="5.0" modAmount="0.15" scope="global">
        <binding type="amp" level="group" position="0" parameter="GROUP_TUNING" 
                 modBehavior="add" translation="linear" 
                 translationOutputMin="-0.5" translationOutputMax="0.5"/>
    </lfo>
</modulators>
```

**Multi-Oscillator Example:**

Here's a practical example showing how to layer multiple oscillators to create a rich synthesized sound:

```xml
<DecentSampler minVersion="1.15.0">
    <groups>
        <!-- Fundamental saw wave -->
        <group name="Fundamental" volume="0.5" attack="0.01" decay="0.3" sustain="0.7" release="0.5">
            <oscillator waveform="saw" />
        </group>
        
        <!-- Sine wave octave up for brightness -->
        <group name="Octave Up" volume="0.3" groupTuning="12" attack="0.02" decay="0.3" sustain="0.7" release="0.5">
            <oscillator waveform="sine" />
        </group>
        
        <!-- Sub bass (limited to lower notes) -->
        <group name="Sub Bass" volume="0.6" groupTuning="-12" loNote="0" hiNote="60" 
               attack="0.01" decay="0.3" sustain="0.7" release="0.8">
            <oscillator waveform="sine" />
        </group>
        
        <!-- Detuned oscillators for stereo width -->
        <group name="Detuned Left" volume="0.25" pan="-50" groupTuning="-0.1" 
               attack="0.01" decay="0.3" sustain="0.7" release="0.5">
            <oscillator waveform="saw" />
        </group>
        
        <group name="Detuned Right" volume="0.25" pan="50" groupTuning="0.1" 
               attack="0.01" decay="0.3" sustain="0.7" release="0.5">
            <oscillator waveform="saw" />
        </group>
    </groups>
    
    <effects>
        <effect type="lowpass" frequency="8000.0" resonance="1.0"/>
        <effect type="reverb" wetLevel="0.15" roomSize="0.5"/>
    </effects>
</DecentSampler>
```

**Monophonic Lead Synth with Portamento:**

Here's a complete example of a Moog-style monophonic lead synthesizer with portamento:

```xml
<DecentSampler minVersion="1.30.0">
  <ui width="812" height="375">
    <tab name="main">
      <labeled-knob x="10" y="20" width="90" label="Attack" valueType="float" 
                    minValue="0.0" maxValue="2.0" value="0.01">
        <binding type="amp" level="instrument" position="0" parameter="ENV_ATTACK"/>
      </labeled-knob>
      <labeled-knob x="110" y="20" width="90" label="Glide Time" valueType="float" 
                    minValue="0.0" maxValue="2.0" value="0.3">
        <binding type="amp" level="instrument" position="0" parameter="GLIDE_TIME"/>
      </labeled-knob>
      <labeled-knob x="210" y="20" width="90" label="Cutoff" valueType="float" 
                    minValue="20" maxValue="22000" value="800">
        <binding type="effect" level="instrument" position="0" parameter="FX_FILTER_FREQUENCY"/>
      </labeled-knob>
      <labeled-knob x="310" y="20" width="90" label="Resonance" valueType="float" 
                    minValue="0.1" maxValue="5.0" value="2.0">
        <binding type="effect" level="instrument" position="0" parameter="FX_FILTER_RESONANCE"/>
      </labeled-knob>
      <!-- Depth of the filter envelope (modulator 1) -->
      <labeled-knob x="410" y="20" width="90" label="Env Amount" valueType="float" 
                    minValue="0.0" maxValue="1.0" value="0.5">
        <binding type="modulator" level="instrument" modulatorIndex="1" parameter="MOD_AMOUNT"/>
      </labeled-knob>
      <labeled-knob x="10" y="130" width="90" label="Detune" valueType="float" 
                    minValue="-1" maxValue="1" value="0.1">
        <binding type="amp" level="group" position="1" parameter="GROUP_TUNING"/>
      </labeled-knob>
      <!-- Rate and depth of the vibrato LFO (modulator 0) -->
      <labeled-knob x="110" y="130" width="90" label="LFO Rate" valueType="float" 
                    minValue="0.1" maxValue="10.0" value="5.0">
        <binding type="modulator" level="instrument" modulatorIndex="0" parameter="FREQUENCY"/>
      </labeled-knob>
      <labeled-knob x="210" y="130" width="90" label="Vibrato" valueType="float" 
                    minValue="0.0" maxValue="1.0" value="0.15">
        <binding type="modulator" level="instrument" modulatorIndex="0" parameter="MOD_AMOUNT"/>
      </labeled-knob>
    </tab>
  </ui>
  
  <!-- glideTime and glideMode set at groups level apply to all oscillators.
       polyphony="1" makes each oscillator monophonic, so overlapping notes glide. -->
  <groups glideTime="0.3" glideMode="legato" polyphony="1" attack="0.01" decay="0.3" 
          sustain="0.7" release="0.5" volume="0.8">
    <!-- Two detuned saw oscillators for thickness -->
    <group name="Osc1" tags="osc1">
      <oscillator waveform="saw" />
    </group>
    <group name="Osc2" tags="osc2" groupTuning="0.1">
      <oscillator waveform="saw" />
    </group>
  </groups>
  
  <effects>
    <effect type="lowpass" frequency="800" resonance="2.0"/>
  </effects>
  
  <modulators>
    <!-- Modulator 0: LFO vibrato -->
    <lfo shape="sine" frequency="5.0" modAmount="0.15" scope="global">
      <binding type="amp" level="group" tags="osc1,osc2" parameter="GROUP_TUNING" 
               modBehavior="add" translation="linear" 
               translationOutputMin="-0.5" translationOutputMax="0.5"/>
    </lfo>
    <!-- Modulator 1: filter envelope, adding up to 6000 Hz to the cutoff -->
    <envelope attack="0.01" decay="0.4" sustain="0.2" release="0.5" modAmount="0.5" scope="global">
      <binding type="effect" level="instrument" position="0" parameter="FX_FILTER_FREQUENCY" 
               modBehavior="add" translation="linear" 
               translationOutputMin="0" translationOutputMax="6000"/>
    </envelope>
  </modulators>
</DecentSampler>
```

This preset demonstrates:
- **Portamento/Glide**: Set via \`glideTime\` (0.3 seconds) and \`glideMode\` (legato - only glides between connected notes)
- **Monophonic behavior**: Achieved with oscillator polyphony (\`polyphony="1"\`), which is what makes glide behave like portamento
- **Detuned oscillators**: Two saw waves with slightly different tuning for a fatter sound
- **Modulation**: LFO vibrato applied to both oscillators via GROUP_TUNING binding, with knobs for its rate and depth
- **Filter envelope**: An \`<envelope>\` modulator sweeps the lowpass cutoff on each note; the Env Amount knob sets how far

**Combining Oscillators with Samples:**

You can combine oscillators and samples within the same group or across separate groups. Here's an example mixing them in a single group to add a sub-bass layer to piano samples:

```xml
<groups>
    <!-- Piano samples with built-in sine wave sub-bass -->
    <group name="Piano with Sub" volume="1.0">
        <sample path="Samples/Piano/C3.wav" rootNote="60" loNote="59" hiNote="61" />
        <sample path="Samples/Piano/D3.wav" rootNote="62" loNote="61" hiNote="63" />
        <!-- more samples... -->
        <!-- Oscillator mixed in the same group -->
        <oscillator waveform="sine" />
    </group>
</groups>
```

Or use separate groups for independent control:

```xml
<groups>
    <!-- Sample-based piano sound -->
    <group name="Piano Samples" volume="1.0">
        <sample path="Samples/Piano/C3.wav" rootNote="60" loNote="59" hiNote="61" />
        <!-- more samples... -->
    </group>
    
    <!-- Sine wave sub-bass layer -->
    <group name="Sub Layer" volume="0.3" groupTuning="-12" hiNote="60">
        <oscillator waveform="sine" />
    </group>
</groups>
```

**Physical Modeling with pluck1:**

The \`pluck1\` waveform uses digital waveguide synthesis to simulate plucked string instruments. Unlike traditional oscillator waveforms that cycle continuously, pluck1 generates a transient excitation that decays naturally, making it ideal for realistic plucked string sounds:

```xml
<DecentSampler minVersion="1.15.0">
    <ui width="812" height="375">
        <tab name="main">
            <labeled-knob x="10" y="20" width="90" label="Damping" valueType="float" 
                          minValue="0.0" maxValue="1.0" value="0.5">
                <binding type="general" level="group" position="0" 
                         parameter="OSCILLATOR_DAMPING"/>
            </labeled-knob>
            <labeled-knob x="110" y="20" width="90" label="Pluck Type" valueType="float" 
                          minValue="0.0" maxValue="1.0" value="0.5">
                <binding type="general" level="group" position="0" 
                         parameter="OSCILLATOR_PLUCK_TYPE"/>
            </labeled-knob>
        </tab>
    </ui>
    
    <groups attack="0.001" decay="0.1" sustain="0.8" release="0.2">
        <group name="Plucked String" volume="0.8">
            <oscillator waveform="pluck1" damping="0.5" pluckType="0.5" />
        </group>
    </groups>
</DecentSampler>
```

In this example:
- **\`damping="0.5"\`**: Moderate decay time - the string sustains for a reasonable duration
- **\`pluckType="0.5"\`**: Balanced between smooth (triangle wave) and bright (noise burst) excitation
- **OSCILLATOR_DAMPING** and **OSCILLATOR_PLUCK_TYPE** binding parameters allow real-time control from the UI

The pluck1 oscillator is particularly effective for:
- **Bass guitars**: Use lower \`damping\` values (0.3-0.5) with higher \`pluckType\` (0.6-0.8) for percussive attack
- **Acoustic guitars**: Medium \`damping\` (0.5-0.7) with balanced \`pluckType\` (0.4-0.6)
- **Harps and lyres**: Higher \`damping\` (0.7-0.9) with lower \`pluckType\` (0.2-0.4) for softer, sustained tones
- **Ethnic stringed instruments**: Experiment with \`pluckType\` to match the excitation character of traditional instruments like koto, sitar, gayageum, etc.
**User-Defined Wavetable Oscillator:**

The `wavetable` waveform lets you load any multi-frame `.wav` file as a wavetable. Each frame is a fixed-size window of samples that the oscillator cycles through at the correct pitch. Moving the position between frames transitions between different timbres, enabling classic wavetable scanning effects.

**Wavetable File Format:**

- The file must be a standard `.wav` containing all frames concatenated in sequence (e.g., 128 frames × 2048 samples = 262144 samples total).
- If the file contains a **`clm ` RIFF chunk** (Serum-compatible format), the frame size is detected automatically. Files exported from Serum or other compatible tools include this chunk.
- If no `clm ` chunk is present, the frame size defaults to 2048 samples. You can override this by setting `wavetableFrameSize` on the `<oscillator>` element.

**Wavetable Scanning with a Knob:**

```xml
<DecentSampler minVersion="1.15.0">
    <ui width="812" height="375">
        <tab name="main">
            <labeled-knob x="10" y="20" width="90" label="Position" valueType="float"
                          minValue="0.0" maxValue="1.0" value="0.0">
                <binding type="general" level="group" position="0"
                         parameter="OSCILLATOR_WAVETABLE_POSITION"
                         translation="linear"
                         translationOutputMin="0.0" translationOutputMax="1.0"/>
            </labeled-knob>
        </tab>
    </ui>

    <groups attack="0.01" decay="0.5" sustain="1.0" release="0.5">
        <group name="Wavetable Oscillator">
            <oscillator waveform="wavetable"
                        wavetableFile="Wavetables/MyWavetable.wav"
                        wavetablePosition="0.0"/>
        </group>
    </groups>
</DecentSampler>
```

**Wavetable Scanning with an LFO:**

```xml
<DecentSampler minVersion="1.15.0">
    <ui width="812" height="375">
        <tab name="main">
            <labeled-knob x="10" y="20" width="90" label="LFO Rate" valueType="float"
                          minValue="0.1" maxValue="10.0" value="1.0">
                <binding type="modulator" level="instrument" modulatorIndex="0"
                         parameter="FREQUENCY"/>
            </labeled-knob>
            <labeled-knob x="110" y="20" width="90" label="LFO Depth" valueType="float"
                          minValue="0.0" maxValue="1.0" value="0.5">
                <binding type="modulator" level="instrument" modulatorIndex="0"
                         parameter="MOD_AMOUNT"/>
            </labeled-knob>
        </tab>
    </ui>

    <groups attack="0.01" decay="0.5" sustain="1.0" release="0.5">
        <group name="Wavetable Oscillator" wavetablePosition="0.5">
            <oscillator waveform="wavetable"
                        wavetableFile="Wavetables/MyWavetable.wav"/>
        </group>
    </groups>

    <modulators>
        <lfo shape="sine" frequency="1.0" modAmount="0.5" scope="voice">
            <binding type="general" level="group" position="0"
                     parameter="OSCILLATOR_WAVETABLE_POSITION"
                     modBehavior="add"
                     translationOutputMin="0.0" translationOutputMax="0.5"/>
        </lfo>
    </modulators>
</DecentSampler>
```

In this example, the LFO continuously sweeps the wavetable position around a center value of `0.5`, scanning through timbres at the LFO rate. The `modBehavior="add"` means the LFO value is added on top of the static `wavetablePosition` set on the group.

**Selecting the active wavetable from a menu:**

Because `wavetableFile` cannot be changed at runtime via a binding, the way to offer a wavetable selector is to define one `<group>` per wavetable (each with a unique tag) and use a `<menu>` with `TAG_ENABLED` bindings to switch between them:

```xml
<ui width="812" height="375">
    <tab name="main">
        <menu x="20" y="68" width="220" height="26" value="1">
            <option name="Growl 01">
                <binding type="amp" level="tag" identifier="growl" parameter="TAG_ENABLED"
                         translation="fixed_value" translationValue="true"/>
                <binding type="amp" level="tag" identifier="fm"    parameter="TAG_ENABLED"
                         translation="fixed_value" translationValue="false"/>
            </option>
            <option name="FM 01">
                <binding type="amp" level="tag" identifier="growl" parameter="TAG_ENABLED"
                         translation="fixed_value" translationValue="false"/>
                <binding type="amp" level="tag" identifier="fm"    parameter="TAG_ENABLED"
                         translation="fixed_value" translationValue="true"/>
            </option>
        </menu>
    </tab>
</ui>

<groups>
    <group tags="growl">
        <oscillator waveform="wavetable" wavetableFile="Wavetables/Growl/Growl 01.wav" randomPhase="true"/>
    </group>
    <group tags="fm" enabled="false">
        <oscillator waveform="wavetable" wavetableFile="Wavetables/FM/FM 01.wav" randomPhase="true"/>
    </group>
</groups>
```

Each menu option enables exactly one tag and disables all others. The initial `enabled="false"` on non-default groups matches the menu's default selection (value="1" = first option).

**Tips for Wavetable Sounds:**

- Use **Serum-format** wavetables (exported from Serum or compatible tools) for automatic frame size detection.
- A **knob** scanning the position gives manual timbral control, while an **LFO** creates evolving, animated textures.
- Combine with envelope modulation on `OSCILLATOR_WAVETABLE_POSITION` for timbral sweeps triggered by note velocity or the amplitude envelope.
- Pair with `groupTuning` detuning and panning for unison-style / supersaw-like layering.
- Always set **`randomPhase="true"`** when layering multiple wavetable groups. Without it, all voices start at phase zero and cancel each other.
**UI Control for Oscillators:**

You can create UI controls to switch waveforms dynamically:

```xml
<ui width="812" height="375">
    <tab name="main">
        <menu x="10" y="70" width="150" height="30" value="1">
            <option name="Sine">
                <binding type="general" level="group" position="0" 
                         parameter="OSCILLATOR_WAVEFORM" 
                         translation="fixed_value" translationValue="sine"/>
            </option>
            <option name="Saw">
                <binding type="general" level="group" position="0" 
                         parameter="OSCILLATOR_WAVEFORM" 
                         translation="fixed_value" translationValue="saw"/>
            </option>
            <option name="Square">
                <binding type="general" level="group" position="0" 
                         parameter="OSCILLATOR_WAVEFORM" 
                         translation="fixed_value" translationValue="square"/>
            </option>
        </menu>
    </tab>
</ui>
```

**Tips and Best Practices:**

1. **Layer multiple waveforms**: Combine different waveform types at different octaves for complexity.
2. **Use detuning**: Create stereo width by layering slightly detuned oscillators panned left and right.
3. **Limit note ranges**: Use \`loNote\` and \`hiNote\` to restrict certain oscillators to specific registers (e.g., sub-bass only on low notes).
4. **Add envelope variation**: Use different ADSR settings on each oscillator group for evolving textures.
5. **Monophonic leads**: Use tag polyphony (\`polyphony="1"\`) combined with \`glideMode="legato"\` for classic synthesizer lead sounds.
6. **Modulation**: Apply LFOs and envelopes to \`GROUP_TUNING\` for vibrato, tremolo, and evolving textures.

**Feature Parity with Samples:**

As of DecentSampler 1.15.0, oscillators support most sample features including:
- **Pitch key tracking** (`pitchKeyTrack`) - Control how oscillators respond to keyboard pitch
- **Portamento/Glide** (`glideTime`, `glideMode`) - Smooth pitch transitions between notes
- **Modulation bindings** - Full support for GROUP_TUNING, GLOBAL_TUNING, and GROUP_VOLUME modulation
- **Tag-based polyphony** - Use tags with polyphony limits for monophonic/polyphonic control
- **ADSR envelopes** - Complete amplitude envelope control with curve shaping
- **Effects chains** - Group-level and global effects apply to oscillators
- **Velocity tracking** - `ampVelTrack` for velocity-sensitive volume
- **Note range filtering** - `loNote`/`hiNote` for keyboard zones

**Limitations:**

- Oscillators do not support looping parameters (\`loopStart\`, \`loopEnd\`, etc.) since they generate continuous waveforms.
- Round-robin sequencing (\`seqMode\`, \`seqPosition\`) is not applicable to oscillators.
- Sample-specific features like \`start\`/\`end\` positions and embedded loop markers don't apply.

**Version Requirements:**

Oscillators were introduced in **DecentSampler version 1.15.0**. All oscillator features including portamento and modulation support require **version 1.15.0 or higher**. Set the appropriate \`minVersion\` attribute:

```xml
<DecentSampler minVersion="1.15.0">
```
