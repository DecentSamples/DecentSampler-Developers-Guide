The &lt;ui&gt; element
======================

The `<ui>` element is how you specify a user interface for your instrument. You can write it by hand, as this chapter describes, or build it visually in the [UI Designer](the-ui-designer.md). Each **dspreset** should have at most one `<ui>` element. There are several important attributes:

- **`coverArt`** (optional): A relative or absolutely path to a cover art image to use. After the first time this library is opened, this will get displayed on the "My Libraries" tab.
- **`bgImage`** (optional): A relative or absolutely path to a background image to use. 
- **`bgColor`** (required): An eight digit hex value indicating the background color to be used for the background of the UI. This color will be drawn underneath any background image specified by `bgimage`.
- **`width`** (required): The width of your user interface. Recommended value: 812.
- **`height`** (required): The height of your user interface. Recommended value: 375.

Besides its `<tab>`, `<ui>` can hold a `<keyboard>` element (see below) and a `<controlStyles>` element, which holds your own designs for knobs, sliders and buttons; see [Control Styles](the-controlStyles-element.md).

Example:

```xml
<DecentSampler>
  <ui width="812" height="375">
    <tab name="main">
      <labeled-knob x="560" y="0" label="Tone" valueType="float" minValue="60" maxValue="22000"
                    textColor="FF000000" value="22000.0" uid="y8AA4uuURh3">
        <binding type="effect" level="instrument" position="0" parameter="FX_FILTER_FREQUENCY"/>
      </labeled-knob>
      <label x="360" y="0" width="50" height="30" text="Reverb"/>
      <control x="360" y="30" parameterName="Reverb" valueType="float" minValue="0" maxValue="1" textColor="FF000000" value="0.5">
      <!-- Your <binding /> elements should go here -->
      </control>
    </tab>
  </ui>
</DecentSampler>
```

## The &lt;tab&gt; element

The `<tab>` element lives underneath the `<ui>` element. Every `<ui>` must have at most one `<tab>` element.

Attributes:

- **`name`** (optional): An optional name to be associated with this tab. This is currently not displayed anywhere.

## The &lt;button&gt; element
The `<button>` element allows you to create a button within your UI. It lives underneath the `<tab>` element. There are two styles of buttons: text buttons and image buttons.

Attributes:

| Attribute             | Required                       | Description                                                                                                                                                                                             | Default |
|:----------------------|:-------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|
| **`x`**               | (required)                     | The x position of the menu                                                                                                                                                                              | None    |
| **`y`**               | (required)                     | The y position of the menu                                                                                                                                                                              | None    |
| **`width`**           | (required)                     | The width of the menu                                                                                                                                                                                   | None    |
| **`height`**          | (required)                     | The height of the menu                                                                                                                                                                                  | None    |
| **`value`**           | (optional)                     | The is the 0-based index of the button state that is currently selected. A value of 0 means that the first state is active.                                                                             | 0       |
| **`style`**           | (optional)                     | The type of button we want. There are two valid values: `text`, `image`.                                                                                                                                | `text`  |
| **`controlStyle`**    | (optional)                     | The `id` of a button style to draw this button with, instead of its usual text or image look. See [Control Styles](the-controlStyles-element.md). Requires version 1.43.0 or later.                     | None    |
| **`mainImage`**       | (required for `image` buttons) | For `image` buttons only. The path of the main image to display for this button. This can also be set at the state level so that it only applies to a specific state.                                   | None    |
| **`hoverImage`**      | (optional)                     | For `image` buttons only. The path of the main image to display when the user hovers their mouse over this button. This can also be set at the state level so that it only applies to a specific state. | None    |
| **`clickImage`**      | (optional)                     | For `image` buttons only. The path of the main image to display when the user clicks down on this button. This can also be set at the state level so that it only applies to a specific state.          | None    |
| **`disabledOpacity`** | (optional)                     | The opacity of the button when it is disabled. This is a floating point value between 0 and 1. Default: 0.5                                                                                                 | 0.5     |
| **`visible`**         | (optional)                     | This controls whether or not this button is visible. There are two valid values: `true`, `false`.                                                                                                       | `true`  |
| **`enabled`**         | (optional)                     | This controls whether or not this button is enabled. There are two valid values: `true`, `false`.                                                                                                       | `true`  |
| **`tags`**            | (optional)                     | A comma-separated list of tags to be associated with this button. These can be used in conjunction with any binding that takes a `controlIndex` (instead of the `controlIndex`)                          | None    |
| **`tooltip`**         | (optional)                     | A tool tip to display when the user hovers over this control.  |   |

Example:
```xml
<button x="10" y="40"  width="120" height="30" style="image" value="0" mainImage="samples/ButtonMainImage.png" hoverImage="samples/ButtonHoverImage.png" clickImage="samples/ButtonSelectedImage.png">
    <!-- Your button states go here -->
</button>
```
### The &lt;state&gt; element

In order for your button to work, it must contain at least one `<state>` elements. 

Attributes:

| Attribute        | Required                       | Description                                                                                                                                           |
|:-----------------|:-------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`name`**       | (required for `text` buttons)  | The text to display on a text button when this state is active                                                                                        |
| **`mainImage`**  | (required for `image` buttons) | For `image` buttons only. The path of the main image to display for this button when the button is in the current state.                              |
| **`hoverImage`** | (optional)                     | For `image` buttons only. The path of the image to display when the user hovers their mouse over this button when the button is in the current state. |
| **`clickImage`** | (optional)                     | For `image` buttons only. The path of the image to display when the user clicks down on this button when the button is in the current state.          |

In order to have your `<button>` elements actually do something useful, you need to attach bindings to them. Here's an example:

```xml
<button x="10" y="30"  width="70" height="50" style="image" value="0" >
    <state name="English" mainImage="samples/EFlag_MainImage.png" hoverImage="samples/EFlag_HoverImage.png" clickImage="samples/EFlag_SelectedImage.png">
        <!-- Turn on this group -->
        <binding type="general" level="group" position="0" parameter="ENABLED" translation="fixed_value" translationValue="true" />
        <!-- Turn off this group -->
        <binding type="general" level="group" position="1" parameter="ENABLED" translation="fixed_value" translationValue="false" />
    </state>
    <state name="French" mainImage="Samples/FFlag_MainImage.png" hoverImage="Samples/FFlag_HoverImage.png" clickImage="Samples/FFlag_SelectedImage.png">
        <!-- Turn off this group -->
        <binding type="general" level="group" position="0" parameter="ENABLED" translation="fixed_value" translationValue="false" />
        <!-- Turn on this group -->
        <binding type="general" level="group" position="1" parameter="ENABLED" translation="fixed_value" translationValue="true" />
    </state>
</button>
```

As you can see, this example uses a button to switch between two groups. You'll note the liberal use of the `fixed_value` translation mode above. This means that when any of these options are selected, a fixed predetermined value is used for the value of that binding. 

## The &lt;image&gt; element
The `<image>` element allows you to place a static image into your user interface. It lives underneath the `<tab>` element. Attributes:

- **`x`** (required): The `x` position of your image where (0,0) is the top-left corner
- **`y`** (required): The `y` position of your image where (0,0) is the top-left corner
- **`width`** (required): The width in pixels of the image component
- **`height`** (required): The height in pixels of the image component
- **`path`** (required): The relative path of the image file to show in this component
- **`aspectRatioMode`** (required): Whether or not the engine should preserve the aspect ratio of the image. Note: regardless of these settings, you still need to specify a width and height for your image element. Valid values: `preserve`, `stretch`. Default value is `preserve`. 
- **`opacity`** (optional): The opacity of the image. This is a floating point value between 0 and 1. Default: 1
- **`visible`** (optional): This controls whether or not this image is visible. There are two valid values: `true` (default), `false`.
- **`tooltip`** (optional): A tool tip to display when the user hovers over this image.

## The &lt;multiFrameImage&gt; element

The `<multiFrameImage>` element allows you to play a sequence of images as an animation. The expectation is that all the frames of the animation will be loaded in a single image, arranged in a strip – either horizontal or vertical. This is the same format as is used by the custom knobs above. It lives underneath the `<tab>` element. Attributes:

- **`x`** (required): The `x` position of your image where (0,0) is the top-left corner
- **`y`** (required): The `y` position of your image where (0,0) is the top-left corner
- **`width`** (required): The width in pixels of the image component
- **`height`** (required): The height in pixels of the image component
- **`path`** (required): The relative path of the image file to show in this component
- **`numFrames`** (required): The number of frames in the animation
- **`frameRate`** (required): The frame rate of the animation in frames per second. The maximum supported frame rate is 24 frames per second.
- **`opacity`** (optional): The opacity of the animation. This is a floating point value between 0 and 1. Default: 1
- **`sourceFormat`** (required): The orientation of the frames within the image strip. Valid values: `horizontal_image_strip`, `vertical_image_strip`.
- **`playbackMode`** (optional): The direction in which the animation should play. Valid values: `forward_loop`, `forward_once`, `reverse_loop`, `reverse_once`, `ping_pong_loop` (forth and back), and `stopped`. Default value is `forward_loop`.
- **`visible`** (optional): This controls whether or not this image is visible. There are two valid values: `true` (default), `false`.
- **`tags`** (optional): A comma-separated list of tags to be associated with this image. These can be used in conjunction with any binding that takes a `controlIndex` (instead of the `controlIndex`)
- **`tooltip`** (optional): A tool tip to display when the user hovers over this image.

Example:

```xml
<multiFrameImage x="10" y="10" width="64" height="64" path="Images/Animation.png" numFrames="31" sourceFormat="vertical_image_strip" frameRate="24" playbackMode="forward_loop"/>
```

## The &lt;label&gt; element
The `<label>` element allows you to place a static block of text into yoru user interface. It lives underneath the `<tab>` element. Attributes:

- **`x`** (required): The `x` position of your control where (0,0) is the top-left corner
- **`y`** (required): The `y` position of your control where (0,0) is the top-left corner
- **`text`** (required): The actual text that should be displayed as part of the label.
- **`textColor`** (optional): An 8 digit hex value indicating the text color to be used for the label. See [Appendix A](#appendix-a-the-color-format) for an explanation on these hex values.
- **`textSize`** (optional): A font size for the text label. Default: 12
- **`outlineColor`** (optional): An 8 digit hex color for an outline drawn around the letters, which keeps text readable over a detailed background image. On its own it gives a 1 pixel outline. Requires version 1.33.0 or later.
- **`outlineWidth`** (optional): How far, in pixels, the outline extends outside the letters. On its own the outline is black. Requires version 1.33.0 or later.
- **`bold`** (optional): Set to `true` to make the label's text bold, for example to set section headings such as "Effects" apart from the other labels. Default: `false`. Requires version 1.45.0 or later.
- **`width`** (required): The width in pixels of the label.
- **`height`** (required): The height in pixels of the label.
- **`vAlign`** (optional): The vertical alignment of the text within the box described by the width and height attributes. Valid values: `top`,`bottom`, `center`. Default is `center`.
- **`hAlign`** (optional): The horizontal alignment of the text within the box described by the width and height attributes. Valid values: `left`,`right`, `center`. Default is `center`.
- **`orientation`** (optional): The orientation of the text within the box described by the width and height attributes. Valid values: `horizontal`, `vertical_up`, `vertical_down`. Default is `horizontal`.
- **`tags`** (optional): A comma-separated list of tags to be associated with this label. These can be used in conjunction with any binding that takes a `controlIndex` (instead of the `controlIndex`)
- **`visible`** (optional): This controls whether or not this text label is visible. There are two valid values: `true` (default), `false`.
- **`tooltip`** (optional): A tool tip to display when the user hovers over this label.

A label's text can also be set dynamically using bindings using the `TEXT` binding parameter name.

## The &lt;rectangle&gt; element

The `<rectangle>` element allows you to draw filled rectangles with optional borders in your UI. It lives underneath the `<tab>` element. This is useful for creating backgrounds, panels, dividers, or decorative elements.

Attributes:

| Attribute              | Required   | Description                                                                                                                                              | Default      |
|:-----------------------|:-----------|:---------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|
| **`x`**                | (required) | The x position of the rectangle's top-left corner                                                                                                         | None         |
| **`y`**                | (required) | The y position of the rectangle's top-left corner                                                                                                         | None         |
| **`width`**            | (required) | The width of the rectangle in pixels                                                                                                                      | None         |
| **`height`**           | (required) | The height of the rectangle in pixels                                                                                                                     | None         |
| **`fillColor`**        | (optional) | An 8-character hex value for the fill color. See [Appendix A](#appendix-a-the-color-format) for format details. Use `#00000000` for transparent fill.    | `#FF808080`  |
| **`borderColor`**      | (optional) | An 8-character hex value for the border color. See [Appendix A](#appendix-a-the-color-format) for format details.                                       | `#00000000`  |
| **`borderThickness`**  | (optional) | The thickness of the border in pixels. Set to 0 for no border.                                                                                           | 0            |
| **`visible`**          | (optional) | Controls whether the rectangle is visible. Valid values: `true`, `false`.                                                                                | `true`       |

Example:

```xml
<tab name="main">
  <!-- Background panel -->
  <rectangle x="0" y="0" width="812" height="375" fillColor="#FF2a2a2a"/>
  
  <!-- Panel with border -->
  <rectangle x="30" y="70" width="240" height="135" fillColor="#FF2d2d2d" borderColor="#FFe74c3c" borderThickness="1"/>
  
  <!-- Decorative stripe -->
  <rectangle x="0" y="0" width="8" height="255" fillColor="#FF4a90e2"/>
</tab>
```

## The &lt;line&gt; element

The `<line>` element allows you to draw lines in your UI. It lives underneath the `<tab>` element. This is useful for creating dividers, borders, or decorative elements.

Attributes:

| Attribute           | Required   | Description                                                                                                                     | Default      |
|:--------------------|:-----------|:--------------------------------------------------------------------------------------------------------------------------------|:-------------|
| **`x1`**            | (required) | The x coordinate of the line's start point                                                                                       | None         |
| **`y1`**            | (required) | The y coordinate of the line's start point                                                                                       | None         |
| **`x2`**            | (required) | The x coordinate of the line's end point                                                                                         | None         |
| **`y2`**            | (required) | The y coordinate of the line's end point                                                                                         | None         |
| **`lineColor`**     | (optional) | An 8-character hex value for the line color. See [Appendix A](#appendix-a-the-color-format) for format details.                | `#FFFFFFFF`  |
| **`lineThickness`** | (optional) | The thickness of the line in pixels                                                                                              | 1.0          |
| **`visible`**       | (optional) | Controls whether the line is visible. Valid values: `true`, `false`.                                                            | `true`       |

Example:

```xml
<tab name="main">
  <!-- Horizontal divider line -->
  <line x1="30" y1="95" x2="270" y2="95" lineColor="#FFe74c3c" lineThickness="2"/>
  
  <!-- Vertical divider line -->
  <line x1="280" y1="70" x2="280" y2="205" lineColor="#FF555555" lineThickness="1"/>
  
  <!-- Diagonal decorative line -->
  <line x1="790" y1="155" x2="804" y2="215" lineColor="#804a90e2" lineThickness="2"/>
</tab>
```

## The &lt;oscilloscope&gt; element

The `<oscilloscope>` element displays a live waveform of the plugin's audio output inside your UI. It lives underneath the `<tab>` element. The waveform is a mono mix of the left and right output channels and refreshes at approximately 20 fps.

Attributes:

| Attribute             | Required   | Description                                                                                                                                              | Default       |
|:----------------------|:-----------|:---------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|
| **`x`**               | (required) | The x position of the element's top-left corner                                                                                                          | None          |
| **`y`**               | (required) | The y position of the element's top-left corner                                                                                                          | None          |
| **`width`**           | (required) | The width of the element in pixels                                                                                                                       | None          |
| **`height`**          | (required) | The height of the element in pixels                                                                                                                      | None          |
| **`backgroundColor`** | (optional) | An 8-character hex value for the background fill color. See [Appendix A](appendix-a-the-color-format.md) for format details.                            | `#FF000000`   |
| **`waveColor`**       | (optional) | An 8-character hex value for the waveform line color. See [Appendix A](appendix-a-the-color-format.md) for format details.                              | `#FF00FF00`   |
| **`lineThickness`**   | (optional) | The stroke width of the waveform line in pixels                                                                                                          | `1.5`         |
| **`showCenterLine`**  | (optional) | When set to `true`, draws a faint horizontal center line at the zero-crossing level. Valid values: `true`, `false`.                                      | `false`       |
| **`visible`**         | (optional) | Controls whether the oscilloscope is visible. Valid values: `true`, `false`.                                                                             | `true`        |

Example:

```xml
<tab name="main">
  <oscilloscope x="10" y="10" width="300" height="80"
                backgroundColor="#FF101010"
                waveColor="#FF00FF88"
                lineThickness="1.5"
                showCenterLine="true"/>
</tab>
```

## The &lt;drawbars&gt; element

A row of vertical drawbars, dragged to shape a set of levels the way a drawbar organ does. It is
meant for the harmonic oscillator's partials.

Unlike every other control, a single `<binding>` covers all of the bars. Which partial a movement
applies to comes from the bar itself, so you do not write one binding per partial:

```xml
<tab name="main">
    <drawbars x="10" y="10" width="300" height="120" numBars="9">
        <binding type="general" level="group" tags="organ"
                 parameter="OSCILLATOR_HARMONIC_PARTIAL_LEVEL" />
    </drawbars>
</tab>
```

| Attribute | Required? | Description |
| --- | --- | --- |
| **`x`**, **`y`** | (required) | Position of the control's top-left corner, in pixels. |
| **`width`**, **`height`** | (required) | Size of the control, in pixels. |
| **`numBars`** | (optional) | How many bars are shown. Nine matches a drawbar organ; the harmonic oscillator supports up to 64 partials. Default: `9`. |
| **`enabled`** | (optional) | Whether the control responds to the mouse. Default: `true`. |
| **`visible`** | (optional) | Whether the control is shown. Default: `true`. |

Each bar's position is stored on the element as `level1`, `level2` and so on, from 0.0 to 1.0. You
do not normally write these by hand - the control saves them as they are dragged - but they are how
a preset remembers where its drawbars were left.

```{note}
A level written to a `<group>` is shadowed by the same attribute set directly on an `<oscillator>`,
following the usual inheritance order. So do not set `harmonicPartialNLevel` on the oscillator you
want the drawbars to control, or the control will appear to do nothing.
```

## The &lt;labeled-knob&gt; and &lt;control&gt; elements

The `<labeled-knob>` and `<control>` elements live underneath the `<tab>` element. These tags correspond to user controls (usually round radial dials) that can be used as part of a UI. These two element types are the same except that `<labeled-knob>` elements contain built-in labels, where as `<control>` elements do not.  Every tab can have many `<control>` or `<labeled-knob>` elements underneath it. 

For precise UI creation, it may be advisable to use a combination of `<control>` & `<label>` elements rather than `<labeled-knob>`.

Attributes:

- **`x`** (required): The `x` position of your control where (0,0) is the top-left corner
- **`y`** (required): The `y` position of your control where (0,0) is the top-left corner
- **`width`** (required): The width in pixels of the knob + label.
- **`height`** (required): The height in pixels of the knob + label.
- **`parameterName`** (optional): The name this control is given in your DAW's list of automatable parameters. It is also used as the on-screen label if you haven't set `label`, and as the name shown when assigning MIDI CCs. It is good practice to always include one. Without it, Decent Sampler works out a name from the control's other attributes; see [How a control is named in your DAW](#how-a-control-is-named-in-your-daw).
- **`style`** (optional): The specific kind of control that is created. The following values are supported: `linear_bar`, `linear_bar_vertical`, `linear_horizontal`, `linear_vertical`, `rotary`, `rotary_horizontal_drag`, `rotary_horizontal_vertical_drag`, `rotary_vertical_drag`, `custom_skin_vertical_drag`, `custom_skin_horizontal_drag`, `custom_skin_horizontal_vertical_drag`. Default: `rotary_vertical_drag`.
- **`showLabel`** (optional): A true/false value dictating whether or not a built-in label should be displayed. Default: true for `<labeled-knob>` and false for `<control>` elements
- **`label`** (optional): If `showLabel` is true, the actual text that should be displayed above the control.
- **`minValue`** (optional): The minimum value of your control. Default: 0
- **`maxValue`** (optional): The maximum value of your control. Default: 1
- **`value`** (optional): The initial value of your control. Default: 0
- **`defaultValue`** (optional): The value the control returns to when the user double-clicks it, or Cmd-clicks it (Ctrl-click on Windows and Linux). Without a default value, double-clicking a `float` or `integer` control opens a box for typing in a value. Users can always type in a value with Shift-double-click, or by right-clicking the control and choosing **Edit Value...**.
- **`valueType`** (optional): There are several possible values for this: `float` which yields numbers with two decimal points, `integer` which yields whole numbers, `multi_state`, which allows the user to choose between multiple states, and `musical_time` which yields musical time increments in beats and measures. In order to use the `multi_state` option, you must also specify several `<state name="something">` type elements. Default: float. Older presets sometimes spell this attribute `type`; that still works, but `valueType` is the correct name.
- **`textColor`** (optional): An 8 digit hex value indicating the text color to be used for the label. See [Appendix A](#appendix-a-the-color-format) for an explanation on these hex values.
- **`textSize`** (optional): A font size for the text label. Default: 12
- **`trackForegroundColor`** (optional): An 8 digit hex value indicating the foreground color to use for the knob track. See [Appendix A](#appendix-a-the-color-format) for an explanation on these hex values.
- **`trackBackgroundColor`** (optional): An 8 digit hex value indicating the background color to use for the knob track. See [Appendix A](#appendix-a-the-color-format) for an explanation on these hex values.
- **`tags`** (optional): A comma-separated list of tags to be associated with this control. These can be used in conjunction with any binding that takes a `controlIndex` (instead of the `controlIndex`)
- **`visible`** (optional): This controls whether or not this control is visible. There are two valid values: `true` (default), `false`.
- **`enabled`** (optional): This controls whether or not this control is enabled. There are two valid values: `true` (default), `false`.
- **`disabledOpacity`** (optional): The opacity of the control when it is disabled (see `enabled`). This is a floating point value between 0 and 1. Default: 0.5
- **`tooltip`** (optional): A tool tip to display when the user hovers over this control.
- **`snapMode`** (optional): This attribute controls how the control should snap to values. Valid values: `none`, `whole_numbers`, `tenths`, `hundredths`, `thousandths`, and `stop_points`. Default: none.
- **`snapStopPoints`** (optional): A comma-separated list of values that the control should snap to when `snapMode` is set to `stop_points`. Default: none.
- **`defeatSnapWithShift`** (optional): A true/false value indicating whether or not the user can defeat the snap-to-value behavior by holding down the shift key. Default: false.

It is also possible to use custom control graphics using the following attributes:

- **`controlStyle`** (optional): The `id` of a knob or slider style to draw this control with, instead of its built-in look or `customSkinImage`. A knob style applies while `style` is a round one, and a slider style while it's a linear one. See [Control Styles](the-controlStyles-element.md). Requires version 1.43.0 or later.
- **`customSkinImage`** (optional): This is path to an image to use for the control. This is expected to be a JPEG or PNG in KnobMan format. A huge gallery of compatible knobs can be found [here](https://www.g200kg.com/en/webknobman/gallery.php).
- **`customSkinHoverImage`** (optional): An alternate KnobMan-format image, matching `customSkinImage` in frame count and orientation, to display while the user's mouse is hovering over the control. If omitted, the control keeps using `customSkinImage` on hover.
- **`customSkinNumFrames`** (optional): The number of animation frames contained in the KnobMan image pointed to by `customSkinImage`.
- **`customSkinImageOrientation`** (optional): The orientation of the frames within the KnobMan image pointed to by `customSkinImage`. Valid values: `horizontal`, `vertical`. Default: vertical.
- **`mouseDragSensitivity`** (optional): An integer number describing how sensitive the control should be to mouse drags. The higher the number, the less sensitive the control will be to mouse movements.
- **`fillFrom`** (optional): Where a linear slider's filled part of the track starts. `min` fills from the minimum end, `center` fills from the middle, which reads correctly for pan and other bipolar controls, and `none` shows only the thumb. Requires version 1.33.0 or later. Default: `min`.
- **`reversed`** (optional): Runs the control the other way round: the minimum sits at the top of a vertical slider (or the right of a horizontal one), so dragging down raises the value, the way a drawbar works. The thumb, the filled part of the track and the drag direction all follow. Requires version 1.33.0 or later. Default: false.

If you are using custom knobs, it's important that you specify a `style=` value of `custom_skin_vertical_drag`, `custom_skin_horizontal_drag`, or `custom_skin_horizontal_vertical_drag`. 

Example: 

```xml
<DecentSampler>
  <ui>
    <tab>
      <labeled-knob x="560" y="0" label="Tone" valueType="float" minValue="60" maxValue="22000" textColor="FF000000" value="22000.0">
      <!-- Your <binding /> elements should go here -->
      </labeled-knob>
      <label x="360" y="0" width="50" height="30" text="Reverb"/>
      <control x="360" y="30" parameterName="Reverb" valueType="float" minValue="0" maxValue="1" textColor="FF000000" value="0.5" style="custom_skin_vertical_drag" customSkinImage="Samples/ENIGMA-nolight.png" customSkinHoverImage="Samples/ENIGMA-nolight-hover.png" customSkinNumFrames="31" customSkinImageOrientation="horizontal" mouseDragSensitivity="100">
      <!-- Your <binding /> elements should go here -->
      </control>
    </tab>
  </ui>
</DecentSampler>
```

To learn how to make knobs actually control parameters of your instrument, see "Appendix B: Bindings" section below.

### How a control is named in your DAW

Your DAW's list of automatable parameters, the MIDI Learn menu and the Raspberry Pi player all show each control by name. Decent Sampler uses the first of these that the control has:

1. `parameterName`.
2. `label`, if it isn't empty.
3. The start of `tooltip`, up to the first " - ". A tooltip such as `"Attack - How quickly the sound fades in"` names the control "Attack". A tooltip with no " - " in it is used only if it is short (20 characters or fewer).
4. What the control's bindings change. A knob bound to the filter's frequency is called "Filter Frequency", one bound to the amp envelope's attack is called "Attack", and one bound to an effect's mix is called by the effect and the parameter, for example "Chorus Mix". If its bindings change two different things, both are given, for example "Filter Frequency & Volume". Bindings that set a fixed value (`translation="fixed_value"`) count only if nothing else does.
5. "Parameter 1", "Parameter 2" and so on, by its position.

This matters most when the control's text is drawn into your background image and the control itself has no label. Giving each control a `parameterName` is still the best way to choose exactly what your users see. Requires version 1.44.0 or later; earlier versions use `label`, then `parameterName`.

### Multi-State Controls

As of 1.13.6, it is now possible to use the `multi_state` value type for controls. This allows you to create controls that can switch between multiple states, rather than just a continuous range of values. Here is an example of how you might use one of these:

```xml
<ui>
    <tab>
      <control x="80" y="10" style="rotary" width="84" height="84" trackForegroundColor="FFF06C55" trackBackgroundColor="66999999" parameterName="Language" valueType="multi_state" value="10.0">
        <state name="English" mainImage="samples/EFlag_MainImage.png" hoverImage="samples/EFlag_HoverImage.png" clickImage="samples/EFlag_SelectedImage.png">
          <!-- Various <binding />s that get triggered when the first state is selected -->
        </state>
        <state name="French" mainImage="Samples/FFlag_MainImage.png" hoverImage="Samples/FFlag_HoverImage.png" clickImage="Samples/FFlag_SelectedImage.png">
          <!-- Various <binding />s that get triggered when the second state is selected -->
        </state>
      </control>
    </tab>
  </ui>
```

## The &lt;menu&gt; element
The `<menu>` element allows you to create a drop-down menu within your UI.

Attributes:

| Attribute      | Required   | Description                                                                                                                                                             |        |
|:---------------|:-----------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|
| **x**          | (required) | The x position of the menu                                                                                                                                              |        |
| **y**          | (required) | The y position of the menu                                                                                                                                              |        |
| **width**      | (required) | The width of the menu                                                                                                                                                   |        |
| **height**     | (required) | The height of the menu                                                                                                                                                  |        |
| **value**      | (optional) | The is the 1-based index of the menu option that is currently selected. **NOTE: Index numbers for menu items start at 1.** A value of 0 means that no item is selected. |        |
| **tags**       | (optional) | A comma-separated list of tags to be associated with this menu. These can be used in conjunction with any binding that takes a `controlIndex` (instead of the `controlIndex`) |        |
| **visible**    | (optional) | This controls whether or not this menu is visible. There are two valid values: `true`, `false`.                                                                       | `true` |
| **enabled**    | (optional) | This controls whether or not this menu is enabled. There are two valid values: `true`, `false`.                                                                       | `true` |
| **textColor**  | (optional) | A hex ARGB color value for the menu text (e.g., "FFFFFFFF" for white text).                                                                                            |        |
| **backgroundColor** | (optional) | A hex ARGB color value for the menu background (e.g., "FF333333" for dark gray).                                                                                   |        |
| **highlightedTextColor** | (optional) | A hex ARGB color value for the highlighted (selected) menu text (e.g., "FF000000" for black text).                                                             |        |
| **highlightedBackgroundColor** | (optional) | A hex ARGB color value for the highlighted (selected) menu background (e.g., "FFCCCCCC" for light gray).                                               |        |
| **vAlign**     | (optional) | The vertical alignment of the menu text. Valid values are "top", "center", "bottom".                                                                               | "center" |
| **hAlign**     | (optional) | The horizontal alignment of the menu text. Valid values are "left", "center", "right".                                                                             | "left"   |
| **tooltip**    | (optional) | A tool tip to display when the user hovers over this control.                                                                                                           |        |
| **textSize**   | (optional) | The height of the menu's text, for both the box and its list. Without it the text is sized from the menu's height, and never larger than 16. Requires version 1.33.0 or later. |        |
| **placeholderText** | (optional) | The text shown while no option is selected, which is how the menu starts unless you set `value`. Once the user chooses an option this is replaced by that option's name. |        |

Example:
```xml
<menu x="10" y="40"  width="120" height="30" value="2">
    <!-- Your menu options go here -->
</menu>
```
### The &lt;option&gt; element

In order for your drop-down menu to have options, it must contain `<option>` elements.

Attributes:

| Attribute | Required   | Description              |
|:----------|:-----------|:-------------------------|
| name      | (required) | The name of this element |

That's right. The `<option>` element has only one attribute. In order to have your `<option>` elements actually do something useful, you need to attach bindings to them. Here's an example:

```xml
<menu x="10" y="40"  width="120" height="30" placeholderText="Choose...">
    <option name="Menu Option 1">
        <!-- Set the text of a label element -->
        <binding type="control" level="ui" position="2" parameter="TEXT" translation="fixed_value" translationValue="You chose the first option." />
        <!-- Turn on this group -->
        <binding type="general" level="group" position="0" parameter="ENABLED" translation="fixed_value" translationValue="true" />
        <!-- Turn off this group -->
        <binding type="general" level="group" position="1" parameter="ENABLED" translation="fixed_value" translationValue="false" />
    </option>
    <option name="Menu Option 2">
        <!-- Set the text of a label element -->
        <binding type="control" level="ui" position="2" parameter="TEXT" translation="fixed_value" translationValue="You chose the second option." />
        <!-- Turn off this group -->
        <binding type="general" level="group" position="0" parameter="ENABLED" translation="fixed_value" translationValue="false" />
        <!-- Turn on this group -->
        <binding type="general" level="group" position="1" parameter="ENABLED" translation="fixed_value" translationValue="true" />
    </option>
  </menu>
```

As you can see, this example uses a menu to switch between two groups. It also sets the text of a text label. You'll note the liberal use of the new `fixed_value` translation mode above. This means that when any of these options are selected, a fixed predetermined value is used for the value of that binding. 

## The &lt;xyPad&gt; element
The `<xyPad>` element allows you to create a two-dimensional pad control within your UI. This control functions almost like two sliders, one for the x-axis and one for the y-axis. Each axis has a range from 0.0 to 1.0. Each axis can be bound to a different parameter. The `<xyPad>` element lives underneath the `<tab>` element.

Attributes:
- **`x`** (required): The `x` position of your control where (0,0) is the top-left corner
- **`y`** (required): The `y` position of your control where (0,0) is the top-left corner
- **`width`** (required): The width in pixels of the control.
- **`height`** (required): The height in pixels of the control.
- **`markerDiameter`** (optional): The diameter of the marker that moves around the control. Default: 10
- **`markerOutlineColor`** (optional): An 8 digit hex value indicating the color of the marker's outline. See [Appendix A](#appendix-a-the-color-format) for an explanation on these hex values.
- **`markerFillColor`** (optional): An 8 digit hex value indicating the color of the marker's fill. See [Appendix A](#appendix-a-the-color-format) for an explanation on these hex values.
- **`outlineColor`** (optional): An 8 digit hex value indicating the color of the control's outline. See [Appendix A](#appendix-a-the-color-format) for an explanation on these hex values.
- **`bgColor`** (optional): An 8 digit hex value indicating the color of the control's background. See [Appendix A](#appendix-a-the-color-format) for an explanation on these hex values.
- **`tooltip`** (optional): A tool tip to display when the user hovers over this control.
- **`xValue`** (optional): The initial value of the x-axis. Default: 0
- **`yValue`** (optional): The initial value of the y-axis. Default: 0
- **`tags`** (optional): A comma-separated list of tags to be associated with this control. These can be used in conjunction with any binding that takes a `controlIndex` (instead of the `controlIndex`)
- **`visible`** (optional): This controls whether or not this control is visible. There are two valid values: `true` (default), `false`.
- **`enabled`** (optional): This controls whether or not this control is enabled. There are two valid values: `true` (default), `false`.

### The &lt;x&gt; and &lt;y&gt; elements

Below the `<xyPad>` element, you can specify `<x>` and `<y>` elements. These elements are used to specify the bindings for the x and y axes of the control.

Example:
```xml
<xyPad x="10" y="10" width="300" height="100" parameterName="Pad" xValue="0.5" yValue="0.5" bgColor="77FFCC00" markerFillColor="FFFFFFFF" outlineColor="77FFFFFF">
  <x>
    <binding type="amp" level="group" groupIndex="0" parameter="AMP_VOLUME" translation="linear" translationOutputMin="0" translationOutputMax="1" />
    <binding type="amp" level="group" groupIndex="1" parameter="AMP_VOLUME" translation="linear" translationOutputMin="1" translationOutputMax="0" />
  </x>
  <y>
    <binding type="effect" level="instrument" effectIndex="0" parameter="FX_FILTER_FREQUENCY"
        translation="table" 
        translationTable="0,33;0.3,150;0.4,450;0.5,1100;0.7,4100;0.9,11000;1.0001,22000"/>
    </y>
  </xyPad>
```

## The &lt;keyboard&gt; element

The `<keyboard>` element lives underneath the `<ui>` element. This is where you specify settings relating to the on-screen keyboard. There should be only one `<keyboard>` element in your preset file.

Attributes:

| Attribute        |            | Description                                                                                                                                                                                                                     |
|:-----------------|:-----------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`centerNote`** | (optional) | A MIDI note number (0-127) that the on-screen keyboard should be centered on when the preset loads. If omitted, DecentSampler auto-centers the keyboard based on the lowest and highest mapped notes in your instrument (including any keyswitches defined in `<midi><note>` elements). |

```xml
<DecentSampler>
    <ui>
        <!-- Other stuff here -->
        <keyboard centerNote="60">
        </keyboard>
    </ui>
    <!-- Other stuff here -->
</DecentSampler>
```

### The &lt;color&gt; element

You can use `<color>` elements to change the color of portions of the on-screen keyboard. You can have as many `<color>` elements as you like.  Only white keys are affected. It's worth noting that colors specified in the `<color>` elements are overlayed on top of the white keys using a 75% transparency, so choose your colors accordingly. This is done to preserve the readability of the key labels.

```xml    
<DecentSampler>
    <ui>
        <!-- Other stuff here -->
        <keyboard>
            <color loNote="36" hiNote="50" color="FF2C365E" />
            <color loNote="51" hiNote="57" color="FF6D9DC5" />
            <color loNote="58" hiNote="67" color="FFCCF3F5" />
            <color loNote="68" hiNote="73" color="FFE8DA9B" />
            <color loNote="74" hiNote="84" color="FFD19D61" />
        </keyboard>
    </ui>
    <!-- Other stuff here -->
</DecentSampler>

```

| Attribute    |            | Description                                                                                                                                              |
|:-------------|:-----------|:---------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`loNote`** | (required) | The bottom of the range for which this color should be displayed. Format: MIDI Note number.                                                              |
| **`hiNote`** | (required) | The top of the range for which this color should be displayed. Format: MIDI Note number.                                                                 |
| **`color`**  | (required) | A text representation of the color to be used for this key range. See [Appendix A](#appendix-a-the-color-format) for an explanation on these hex values. |
