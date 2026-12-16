# RadioGroup and RadioItem

> A choice of one value from several options visible at once — a strip of segments with the chosen one highlighted. .NET Core and the Tabbed layout only.

## Overview

`RadioGroup` is a strip of segments, one per option; the chosen segment is highlighted. The options are `RadioItem` elements — written out in the markup, or built from a bound array by a single `RadioItem` template. The `Value` of the chosen option is written into the bound scalar property of the group.

Typical uses are a filter value inside a [CollectionView](https://docs-llm.a2v10.com/xaml/collection-view.md) (mine / all, with a counter on an option) and a view switch (list / board) on a client property of the root. An option can have an icon, a tooltip and a counter.

The options are ordinary browser radio buttons: the arrow keys move the choice, the keyboard and screen readers work as for any group of radio buttons.

`RadioGroup` inherits `ValuedControl → Control → UIElement → UIElementBase`; `RadioItem` inherits `UIElementBase` and is used only inside a `RadioGroup`.

## Use When

- One value out of a few options, all visible at once, in a filter row or a toolbar — the scope of a list, a view mode.

## Do Not Use When

- The value is a reference to an object — options are compared with the value for equality, so use [Selector](https://docs-llm.a2v10.com/xaml/controls/selector.md) with `Style="Chip"` instead.
- The choice sits inside a repeated row (DataGrid, Repeater) — not supported; use [Radio](https://docs-llm.a2v10.com/xaml/controls/radio.md) or [ComboBox](https://docs-llm.a2v10.com/xaml/controls/combobox.md) instead.
- A field of a form edited with classic radio buttons, outside the Tabbed layout — use [Radio](https://docs-llm.a2v10.com/xaml/controls/radio.md) instead.

## Syntax

```xml
<RadioGroup Value="{Bind Parent.Filter.Scope}">
  <RadioItem Value="mine">Mine</RadioItem>
  <RadioItem Value="">All</RadioItem>
</RadioGroup>
```

## Properties

### RadioGroup

| Property | Type | Description |
|----------|------|-------------|
| `Value` | [Bind](https://docs-llm.a2v10.com/xaml/bind.md) | Required, always a binding. A scalar property (a string, a number) that receives the `Value` of the chosen option |
| `Children` | RadioItem[] | Content property. The options |
| `ItemsSource` | Array | A binding. Options from an array. The content is then exactly one `RadioItem` — the template of every option: its `Value`, `Content`, `Badge` are bound in the context of the array item |
| `Label` | String | A caption before the strip |
| `Disabled` | Boolean | Forbid choosing any option |

See [Base Classes](https://docs-llm.a2v10.com/xaml/base-classes.md) for inherited properties.

### RadioItem

| Property | Type | Description |
|----------|------|-------------|
| `Value` | Scalar (String, Number, …) | Required. The value written into the group's `Value` when the option is chosen. A literal value is always a string; for a number use a binding |
| `Content` | Object | Content property. The text of the option, a binding or an element |
| `Icon` | Icon | An icon before the text. An option may consist of the icon alone |
| `Badge` | Badge | A counter after the text — a `Badge` element, see [Text Elements](https://docs-llm.a2v10.com/xaml/text.md) |
| `Tip` | String | A tooltip over the whole segment. For an icon-only option it is also its name for screen readers |

## Example

### Filter

An option with a counter: the counter is a `Badge`, an empty counter is hidden by its own `If`. The full row of filters together with `Style="Chip"` is on the [CollectionView](https://docs-llm.a2v10.com/xaml/collection-view.md) page.

```xml
<RadioGroup Value="{Bind Parent.Filter.Scope}">
  <RadioItem Value="attention">
    Need attention
    <RadioItem.Badge>
      <Badge Content="{Bind Root.$AttentionCount}" If="{Bind Root.$AttentionCount}" />
    </RadioItem.Badge>
  </RadioItem>
  <RadioItem Value="mine">My documents</RadioItem>
  <RadioItem Value="">All documents</RadioItem>
</RadioGroup>
```

### Options from an array

One `RadioItem` is the template of every option.

```xml
<RadioGroup Value="{Bind Parent.Filter.Group}" ItemsSource="{Bind Root.Groups}">
  <RadioItem Value="{Bind Id}" Content="{Bind Name}">
    <RadioItem.Badge>
      <Badge Content="{Bind Count}" If="{Bind Count}" />
    </RadioItem.Badge>
  </RadioItem>
</RadioGroup>
```

### View switch

The view of the page is a client property of the root; the options are icons with a tooltip. The empty value is the list.

```js
const template = {
  properties: {
    'TRoot.$$ViewMode': String
  }
};

module.exports = template;
```

```xml
<RadioGroup Value="{Bind Root.$$ViewMode}">
  <RadioItem Value="" Icon="List" Tip="List" />
  <RadioItem Value="table" Icon="Table" Tip="Table" />
</RadioGroup>
<Switch Expression="{Bind Root.$$ViewMode}">
  <Case Value="table">
    <DataGrid ItemsSource="{Bind Documents}">
      <DataGridColumn Header="Name" Content="{Bind Name}" />
    </DataGrid>
  </Case>
  <Else>
    <CardList ItemsSource="{Bind Documents}">
      <CardColumn Width="1*">
        <Span Content="{Bind Name}" Bold="True" />
      </CardColumn>
    </CardList>
  </Else>
</Switch>
```

## Notes

- Without a binding of `Value` the view does not load and the platform reports a markup error.
- Values are scalars only: an option is compared with the value for equality.
- The "all" option in a filter is `Value=""`: an empty string `FilterItem` starts with `''`, so "all" is chosen at once.
- The `Hint`, `Popover`, `Link`, `AddOns` and `Description` properties of the base element are not displayed.
- An empty `Badge` does not hide by itself — give it an `If`, for example `If="{Bind Root.$Count}"`.
