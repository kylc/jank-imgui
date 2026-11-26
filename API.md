# Table of contents
-  [`imgui.backend.glfw-opengl2`](#imgui.backend.glfw-opengl2) 
    -  [`draw-fps`](#imgui.backend.glfw-opengl2/draw-fps)
    -  [`run`](#imgui.backend.glfw-opengl2/run) - Run the application, blocking until the window is closed.
-  [`imgui.plot`](#imgui.plot) 
    -  [`begin-plot`](#imgui.plot/begin-plot)
    -  [`create-context`](#imgui.plot/create-context)
    -  [`end-plot`](#imgui.plot/end-plot)
    -  [`plot-line`](#imgui.plot/plot-line)
    -  [`with-plot`](#imgui.plot/with-plot)
-  [`imgui.ui`](#imgui.ui) 
    -  [`begin`](#imgui.ui/begin) - Push a new window to the stack.
    -  [`begin-child`](#imgui.ui/begin-child)
    -  [`begin-combo`](#imgui.ui/begin-combo)
    -  [`bullet`](#imgui.ui/bullet)
    -  [`button`](#imgui.ui/button)
    -  [`calc-text-size`](#imgui.ui/calc-text-size)
    -  [`checkbox`](#imgui.ui/checkbox)
    -  [`content-region-avail`](#imgui.ui/content-region-avail)
    -  [`cursor-screen-pos`](#imgui.ui/cursor-screen-pos)
    -  [`display-size`](#imgui.ui/display-size)
    -  [`dummy`](#imgui.ui/dummy)
    -  [`end`](#imgui.ui/end) - Pop the current window from the stack.
    -  [`end-child`](#imgui.ui/end-child)
    -  [`end-combo`](#imgui.ui/end-combo)
    -  [`input-text`](#imgui.ui/input-text)
    -  [`input-text-multiline`](#imgui.ui/input-text-multiline)
    -  [`new-line`](#imgui.ui/new-line)
    -  [`pop-id`](#imgui.ui/pop-id)
    -  [`pop-style-color`](#imgui.ui/pop-style-color)
    -  [`pop-style-var`](#imgui.ui/pop-style-var)
    -  [`progress-bar`](#imgui.ui/progress-bar)
    -  [`push-id`](#imgui.ui/push-id)
    -  [`push-style-color`](#imgui.ui/push-style-color)
    -  [`push-style-var`](#imgui.ui/push-style-var)
    -  [`radio-button`](#imgui.ui/radio-button)
    -  [`same-line`](#imgui.ui/same-line)
    -  [`selectable`](#imgui.ui/selectable)
    -  [`separator`](#imgui.ui/separator)
    -  [`set-cursor-pos`](#imgui.ui/set-cursor-pos)
    -  [`set-cursor-pos-x`](#imgui.ui/set-cursor-pos-x)
    -  [`set-cursor-pos-y`](#imgui.ui/set-cursor-pos-y)
    -  [`small-button`](#imgui.ui/small-button)
    -  [`text`](#imgui.ui/text)
    -  [`text-link`](#imgui.ui/text-link)
    -  [`vec2`](#imgui.ui/vec2) - Coerce to ImVec2.
    -  [`vec2->`](#imgui.ui/vec2->)
    -  [`vec4`](#imgui.ui/vec4) - Coerce to ImVec4.
    -  [`vec4->`](#imgui.ui/vec4->)
    -  [`with-child`](#imgui.ui/with-child)
    -  [`with-combo`](#imgui.ui/with-combo)
    -  [`with-scope`](#imgui.ui/with-scope) - Supported keys are are :id (see [<code>push-id</code>](#imgui.ui/push-id)), :style (see [<code>push-style-var</code>](#imgui.ui/push-style-var) for options), :color (see [<code>push-style-color</code>](#imgui.ui/push-style-color) for options), etc.
    -  [`with-window`](#imgui.ui/with-window) - Wrap an expression inside a new window.

-----
# <a name="imgui.backend.glfw-opengl2">imgui.backend.glfw-opengl2</a>






## <a name="imgui.backend.glfw-opengl2/draw-fps">`draw-fps`</a>
``` clojure
(draw-fps)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/backend/glfw_opengl2.jank#L49-L56">Source</a></sub></p>

## <a name="imgui.backend.glfw-opengl2/run">`run`</a>
``` clojure
(run
 {:keys [name width height clear-color idle-frame-rate show-fps? on-init],
  :or {name "", width 200, height 200, clear-color [0.0 0.0 0.0 1.0]},
  :as opts}
 app)
```
Function.

Run the application, blocking until the window is closed.

  When :idle-frame-rate is specified, it is used as a target for the
  frame rate when there are no incoming events. Otherwise, the
  application will re-render at the monitor refresh rate at all
  times.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/backend/glfw_opengl2.jank#L58-L104">Source</a></sub></p>

-----
# <a name="imgui.plot">imgui.plot</a>






## <a name="imgui.plot/begin-plot">`begin-plot`</a>
``` clojure
(begin-plot {:keys [title size], :or {title "", size [0.0 0.0]}})
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/plot.jank#L9-L11">Source</a></sub></p>

## <a name="imgui.plot/create-context">`create-context`</a>
``` clojure
(create-context)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/plot.jank#L5-L7">Source</a></sub></p>

## <a name="imgui.plot/end-plot">`end-plot`</a>
``` clojure
(end-plot)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/plot.jank#L13-L14">Source</a></sub></p>

## <a name="imgui.plot/plot-line">`plot-line`</a>
``` clojure
(plot-line {:keys [label xs ys], :or {label ""}})
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/plot.jank#L23-L31">Source</a></sub></p>

## <a name="imgui.plot/with-plot">`with-plot`</a>
``` clojure
(with-plot attrs & body)
```
Macro.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/plot.jank#L16-L21">Source</a></sub></p>

-----
# <a name="imgui.ui">imgui.ui</a>






## <a name="imgui.ui/begin">`begin`</a>
``` clojure
(begin {:keys [name pos size collapsed? min-size max-size bg-alpha window-flags]})
```
Function.

Push a new window to the stack.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L71-L83">Source</a></sub></p>

## <a name="imgui.ui/begin-child">`begin-child`</a>
``` clojure
(begin-child {:keys [name size child-flags window-flags], :or {name "", size [0.0 0.0]}, :as attrs})
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L116-L124">Source</a></sub></p>

## <a name="imgui.ui/begin-combo">`begin-combo`</a>
``` clojure
(begin-combo {:keys [label preview-value], :or {preview-value ""}})
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L180-L182">Source</a></sub></p>

## <a name="imgui.ui/bullet">`bullet`</a>
``` clojure
(bullet)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L170-L171">Source</a></sub></p>

## <a name="imgui.ui/button">`button`</a>
``` clojure
(button {:keys [label size on-click], :or {label "", size [0.0 0.0]}})
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L146-L151">Source</a></sub></p>

## <a name="imgui.ui/calc-text-size">`calc-text-size`</a>
``` clojure
(calc-text-size s)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L41-L42">Source</a></sub></p>

## <a name="imgui.ui/checkbox">`checkbox`</a>
``` clojure
(checkbox {:keys [label checked?]})
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L156-L159">Source</a></sub></p>

## <a name="imgui.ui/content-region-avail">`content-region-avail`</a>
``` clojure
(content-region-avail)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L29-L30">Source</a></sub></p>

## <a name="imgui.ui/cursor-screen-pos">`cursor-screen-pos`</a>
``` clojure
(cursor-screen-pos)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L26-L27">Source</a></sub></p>

## <a name="imgui.ui/display-size">`display-size`</a>
``` clojure
(display-size)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L22-L24">Source</a></sub></p>

## <a name="imgui.ui/dummy">`dummy`</a>
``` clojure
(dummy size)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L249-L250">Source</a></sub></p>

## <a name="imgui.ui/end">`end`</a>
``` clojure
(end)
```
Function.

Pop the current window from the stack.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L85-L88">Source</a></sub></p>

## <a name="imgui.ui/end-child">`end-child`</a>
``` clojure
(end-child)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L126-L128">Source</a></sub></p>

## <a name="imgui.ui/end-combo">`end-combo`</a>
``` clojure
(end-combo)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L184-L185">Source</a></sub></p>

## <a name="imgui.ui/input-text">`input-text`</a>
``` clojure
(input-text label text)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L214-L217">Source</a></sub></p>

## <a name="imgui.ui/input-text-multiline">`input-text-multiline`</a>
``` clojure
(input-text-multiline label text)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L219-L222">Source</a></sub></p>

## <a name="imgui.ui/new-line">`new-line`</a>
``` clojure
(new-line)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L246-L247">Source</a></sub></p>

## <a name="imgui.ui/pop-id">`pop-id`</a>
``` clojure
(pop-id)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L386-L387">Source</a></sub></p>

## <a name="imgui.ui/pop-style-color">`pop-style-color`</a>
``` clojure
(pop-style-color)
(pop-style-color n)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L379-L381">Source</a></sub></p>

## <a name="imgui.ui/pop-style-var">`pop-style-var`</a>
``` clojure
(pop-style-var)
(pop-style-var n)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L306-L308">Source</a></sub></p>

## <a name="imgui.ui/progress-bar">`progress-bar`</a>
``` clojure
(progress-bar fraction)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L167-L168">Source</a></sub></p>

## <a name="imgui.ui/push-id">`push-id`</a>
``` clojure
(push-id id)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L383-L384">Source</a></sub></p>

## <a name="imgui.ui/push-style-color">`push-style-color`</a>
``` clojure
(push-style-color var value)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L373-L377">Source</a></sub></p>

## <a name="imgui.ui/push-style-var">`push-style-var`</a>
``` clojure
(push-style-var var value)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L298-L304">Source</a></sub></p>

## <a name="imgui.ui/radio-button">`radio-button`</a>
``` clojure
(radio-button {:keys [label active?], :or {active? false}})
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L161-L165">Source</a></sub></p>

## <a name="imgui.ui/same-line">`same-line`</a>
``` clojure
(same-line)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L243-L244">Source</a></sub></p>

## <a name="imgui.ui/selectable">`selectable`</a>
``` clojure
(selectable label selected?)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L228-L231">Source</a></sub></p>

## <a name="imgui.ui/separator">`separator`</a>
``` clojure
(separator)
(separator text)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L239-L241">Source</a></sub></p>

## <a name="imgui.ui/set-cursor-pos">`set-cursor-pos`</a>
``` clojure
(set-cursor-pos v)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L32-L33">Source</a></sub></p>

## <a name="imgui.ui/set-cursor-pos-x">`set-cursor-pos-x`</a>
``` clojure
(set-cursor-pos-x x)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L35-L36">Source</a></sub></p>

## <a name="imgui.ui/set-cursor-pos-y">`set-cursor-pos-y`</a>
``` clojure
(set-cursor-pos-y y)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L38-L39">Source</a></sub></p>

## <a name="imgui.ui/small-button">`small-button`</a>
``` clojure
(small-button {:keys [label]})
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L153-L154">Source</a></sub></p>

## <a name="imgui.ui/text">`text`</a>
``` clojure
(text s)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L141-L142">Source</a></sub></p>

## <a name="imgui.ui/text-link">`text-link`</a>
``` clojure
(text-link label)
(text-link label url)
```
Function.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L173-L175">Source</a></sub></p>

## <a name="imgui.ui/vec2">`vec2`</a>
``` clojure
(vec2 xy)
(vec2 x y)
```
Macro.

Coerce to ImVec2.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L6-L9">Source</a></sub></p>

## <a name="imgui.ui/vec2->">`vec2->`</a>
``` clojure
(vec2-> v)
```
Macro.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L11-L12">Source</a></sub></p>

## <a name="imgui.ui/vec4">`vec4`</a>
``` clojure
(vec4 xyzw)
(vec4 x y z w)
```
Macro.

Coerce to ImVec4.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L14-L17">Source</a></sub></p>

## <a name="imgui.ui/vec4->">`vec4->`</a>
``` clojure
(vec4-> v)
```
Macro.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L19-L20">Source</a></sub></p>

## <a name="imgui.ui/with-child">`with-child`</a>
``` clojure
(with-child attrs & body)
```
Macro.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L130-L137">Source</a></sub></p>

## <a name="imgui.ui/with-combo">`with-combo`</a>
``` clojure
(with-combo attrs & body)
```
Macro.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L187-L190">Source</a></sub></p>

## <a name="imgui.ui/with-scope">`with-scope`</a>
``` clojure
(with-scope attrs & body)
```
Macro.

Supported keys are are :id (see [`push-id`](#imgui.ui/push-id)), :style (see
  [`push-style-var`](#imgui.ui/push-style-var) for options), :color (see [`push-style-color`](#imgui.ui/push-style-color) for
  options), etc.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L389-L401">Source</a></sub></p>

## <a name="imgui.ui/with-window">`with-window`</a>
``` clojure
(with-window attrs & body)
```
Macro.

Wrap an expression inside a new window.

  If the window is closed then the body will not be evaluated. Prefer
  this over manual calls to [`begin`](#imgui.ui/begin) and [`end`](#imgui.ui/end). See [`begin`](#imgui.ui/begin) for allowed
  options.

  Returns true/false to indicate the window is open/closed.
<p><sub><a href="https://github.com/kylc/jank-imgui/blob/main/src/imgui/ui.jank#L90-L103">Source</a></sub></p>
