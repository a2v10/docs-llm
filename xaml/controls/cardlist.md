# CardList and CardColumn

> A list of cards whose zones are columns aligned across all cards; a click on a card expands its details. .NET Core and the Tabbed layout only.

## Overview

`CardList` shows one card per item of a bound array. A card is made of zones — `CardColumn` elements. Their widths are set once for the whole list, so the zones of all cards line up vertically, as columns do in a table. A click on a card expands its details (`Details`) under it; a click again collapses them.

Any number of cards can be expanded at once. There is no item selection: `$selected` does not change and the arrow keys expand nothing. To open the record, place a button in a zone or in `Details`.

`CardList` inherits `UIElement → UIElementBase`; `CardColumn` is a zone of a `CardList` and is used only inside it.

## Use When

- A list of records where each one reads as a card with a few aligned parts — a name, a progress line, a deadline — and its details are shown in place on demand.

## Do Not Use When

- The records are rows of fields to compare, sort or edit — use [DataGrid](https://docs-llm.a2v10.com/xaml/controls/datagrid.md) instead.
- An item has to be selected (`$selected`) or the list is navigated by the keyboard — use [List](https://docs-llm.a2v10.com/xaml/controls/list.md) instead.

## Syntax

```xml
<CardList ItemsSource="{Bind Documents}" Mark="{Bind Mark}">
  <CardColumn Width="1*">
    <Span Content="{Bind Name}" Bold="True" />
  </CardColumn>
  <CardColumn Width="Auto" Align="Right">
    <TagLabel Content="{Bind Date, DataType=Date}" />
  </CardColumn>
  <CardList.Details>
    <Text Content="{Bind Memo}" />
  </CardList.Details>
</CardList>
```

## Properties

### CardList

| Property | Type | Description |
|----------|------|-------------|
| `ItemsSource` | Array | Always a binding. The list items, one card per item |
| `Columns` | CardColumn[] | Content property. The zones of a card. At least one zone must take the free space (`Width="1*"`) |
| `Mark` | Object | Binding only. The marker — a bar at the left of the card. The values are those of [List](https://docs-llm.a2v10.com/xaml/controls/list.md): `"danger"`, `"warning"`, `"success"`, `"info"` and their synonyms |
| `Details` | UIElementBase | The details of a card: any markup, the binding context is the list item. Without `Details` cards do not expand |
| `EmptyPanel` | UIElement | The panel shown when the list is empty |

See [Base Classes](https://docs-llm.a2v10.com/xaml/base-classes.md) for inherited properties.

### CardColumn

| Property | Type | Description |
|----------|------|-------------|
| `Content` | UIElementBase | Content property. The content of the zone, the binding context is the list item |
| `Width` | GridLength | The zone width, `1*` by default. For example `1*`, `Auto`, `280px`, `MinMax(200px;1*)` |
| `MinWidth` | Length | The minimal width of the zone. Below it the list scrolls horizontally |
| `Align` | TextAlign | Alignment of the zone content |

`CardColumn` has no `If`, `Show` or `Hide`.

### Zone widths

`CardColumn.Width` is a `GridLength`, as for the columns of a [Grid](https://docs-llm.a2v10.com/xaml/layouts/grid.md):

- `Auto` — the width of the widest content of the zone in all cards, as a table column.
- `1*` — the free space. Long text in a `1*` zone wraps and does not widen the zone.
- `MinWidth` — when the sum of the minimal widths does not fit, the list itself scrolls horizontally, not the whole page.

## Example

Documents: the name and the author, the line of stages ([Steps](https://docs-llm.a2v10.com/xaml/controls/steps.md)), the date. An expanded card shows the progress vertically and a button that opens the document.

```xml
<CardList ItemsSource="{Bind Documents}" Mark="{Bind Mark}" Grid.VAlign="Stretch">
  <CardColumn Width="1*" MinWidth="360px">
    <StackPanel Gap=".375rem">
      <Span Content="{Bind Name}" Bold="True" />
      <Span Content="{Bind Agent.Name}" Small="True" />
    </StackPanel>
  </CardColumn>
  <CardColumn Width="420px">
    <Steps ItemsSource="{Bind Root.Stages}" Value="{Bind Stage}">
      <Span Content="{Bind Name}" Small="True" />
    </Steps>
  </CardColumn>
  <CardColumn Width="Auto" Align="Right">
    <TagLabel Content="{Bind Date, DataType=Date}" />
  </CardColumn>
  <CardList.Details>
    <StackPanel Gap=".75rem">
      <Steps ItemsSource="{Bind Root.Stages}" Value="{Bind Stage}" Orientation="Vertical">
        <Span Content="{Bind Name}" />
      </Steps>
      <Button Content="Open" Command="{BindCmd Execute, CommandName=open, Argument={Bind}}" />
    </StackPanel>
  </CardList.Details>
  <CardList.EmptyPanel>
    <Text>No documents in progress</Text>
  </CardList.EmptyPanel>
</CardList>
```

A list and another view of the same data, switched by a [RadioGroup](https://docs-llm.a2v10.com/xaml/controls/radiogroup.md) on a client property of the root and a [Switch](https://docs-llm.a2v10.com/xaml/switch.md), are shown on the `RadioGroup` page.

## Notes

- Without a `1*` zone the view does not load and the platform reports a markup error: otherwise an expanded card would widen the `Auto` zones of all cards.
- The horizontal scrollbar is at the bottom of the list, so the list needs a bounded height — for example the `1*` row of a parent `Grid` and `Grid.VAlign="Stretch"`.
- A zone has no `If`/`Show`/`Hide` because a zone missing in one card would shift the following zones of that card. Hide the content inside the zone: an empty zone keeps its place.
- A click on a button, a link, an input or a list inside a card does not expand the card: the button command runs, the card stays as it was. A click in `Details` does not collapse the card, nor does selecting text with the mouse.
- `Details` are built only for an expanded card. Expanded cards stay expanded after the data is reloaded — a card is matched to its item by `$id`.
