# SAO Modding Library

A declarative, reactive UI component library for **Minecraft 1.21.4 Fabric** mods, written in **Java 21**. Build screens by composing components instead of subclassing `Screen` and writing imperative `init()` / `render()` boilerplate.

```java
import static org.triggersstudio.moddinglib.client.ui.api.Components.*;
import static org.triggersstudio.moddinglib.client.ui.styling.Styles.*;

State<Integer> counter = State.of(0);

UIScreen screen = Screen(Column(
        padding(20).backgroundColor(0xFF_1A_1A_1A).build(),

        Text(counter.map(v -> "Counter: " + v),
             fontSize(16).textColor(WHITE).build()),

        Button("+1", height(28)
                .onClick((x, y, btn) -> counter.set(counter.get() + 1))
                .build())
));

MinecraftClient.getInstance().setScreen(screen);
```

## What's inside

- **Composition API** — `Components.Row(...)`, `Components.Column(...)`, vararg children or `Consumer<ContainerScope>` builders.
- **Reactive state** — `State<T>` with `map`, `combine`, `bindBidirectional`, automatic threading hop to the render thread.
- **Rich components** — Text, Button, Image, TextField, TextArea, Sliders (5 numeric types), ProgressBar, Pagination, Accordion, ComboBox, SelectList, Calendar, ColorPicker, Skeleton, Spinner, Tooltip, Toast, Charts (Line/Bar/Pie), PlayerRender.
- **Animations** — Tween (time-based) and Spring (physics) interpolators, full Penner easing family, Bezier and step curves, ColorTween for ARGB. `FadeIn`, `FadeOut`, `SlideIn` shortcuts.
- **Styling** — `Style.Builder` with size, padding, margin, background, border, radius, opacity, font, alignment, click handler.

## Read next

- **[Getting Started](Getting-Started)** — install + your first screen.
- **[Concepts](Concepts)** — `UIComponent`, `State<T>`, lifecycle, focus, layout flow.
- **[Styling](Styling)** — `Style.Builder`, helpers, color constants.
- **[Components](Components)** — index of every component, organized by family.
- **[Animations](Animations)** — `Tween`, `Spring`, `Easing`, `ColorTween`.
- **[Devmode & Examples](Devmode-and-Examples)** — `/demomenu` subcommands and bundled example screens.

## Status

- Minecraft: **1.21.4**
- Fabric Loader: **0.17.2**
- Java: **21**

For the canonical roadmap (shipped / on side branch / planned / under discussion), see [`FEATURES.md`](https://github.com/SAOFR-DEV/Modding-Lib/blob/master/FEATURES.md) in the main repo.
