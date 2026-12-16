# Steps

> A line of stages, horizontal or vertical — passed stages, the current one and those ahead. .NET Core and the Tabbed layout only.

## Overview

`Steps` shows the stages of a process in order and marks where the record is: the stages before the current one are passed (a green mark with a tick), the current one is highlighted, the following ones are ahead (grey). It is display only — a click on a stage does nothing.

The stages come from a bound array, the current stage from a bound value. The content of `Steps` is the template of one stage, the same for both orientations; inside it the state of the stage is available through three flags — `$done`, `$current`, `$pending`.

It inherits `UIElement → UIElementBase`.

## Use When

- A record moves through a fixed sequence of stages and the view shows how far it has got — in a form, or in a zone of a [CardList](https://docs-llm.a2v10.com/xaml/controls/cardlist.md).

## Do Not Use When

- The user picks the stage — a click on `Steps` does nothing; use [RadioGroup](https://docs-llm.a2v10.com/xaml/controls/radiogroup.md) or [ComboBox](https://docs-llm.a2v10.com/xaml/controls/combobox.md) instead.

## Syntax

```xml
<Steps ItemsSource="{Bind Root.Stages}" Value="{Bind Document.Stage}">
  <Span Content="{Bind Name}" Small="True" />
</Steps>
```

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `ItemsSource` | Array | Always a binding. The stages, in order |
| `Value` | Object | Binding only. The current stage: a reference to an `ItemsSource` item or the value of its key. The stage is found by `$id`. An empty value, or a value not among the stages — all stages are ahead |
| `Orientation` | Orientation | `Horizontal` (default) — the stages share the width equally, the content is under the mark; `Vertical` — the stages one under another, the content to the right of the mark |
| `Content` | UIElementBase | Content property. The template of a stage; the binding context is the stage (an `ItemsSource` item) |

See [Base Classes](https://docs-llm.a2v10.com/xaml/base-classes.md) for inherited properties.

### Stage state

| Flag | Meaning |
|------|---------|
| `$done` | The stage is passed |
| `$current` | The current stage |
| `$pending` | The stage is ahead |

## Example

### Horizontal line

The set of stages is in the root, the current stage is a reference in the record.

```xml
<Steps ItemsSource="{Bind Root.Stages}" Value="{Bind Document.Stage}">
  <Span Content="{Bind Name}" Small="True" />
</Steps>
```

### Vertical line with several lines per stage

```xml
<Steps ItemsSource="{Bind Root.Stages}" Value="{Bind Document.Stage}" Orientation="Vertical">
  <StackPanel>
    <Span Content="{Bind Name}" />
    <Span Small="True" If="{Bind $done}">done</Span>
    <Span Small="True" If="{Bind $current}">now</Span>
    <Span Small="True" If="{Bind $pending}">ahead</Span>
  </StackPanel>
</Steps>
```

## Notes

- `$done`, `$current` and `$pending` are reserved: a stage field with the same name is not reachable in the template.
- To show data of this record in a stage (who and when), the source must be an array of the record with a row per stage, and the `$id` of the row must be the key of the stage — otherwise `Value` does not find the current stage.
