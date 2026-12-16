# CollectionView

> A component with no visual of its own that sorts, filters and pages a collection — on the client, or on the server through the model — and hands the processed collection to its children as `Parent`.

## Overview

`CollectionView` wraps a collection and owns its view state: the sort order, the filter values and the current page. It renders nothing itself. Inside it, the processed collection and its state are available to the child elements through the `Parent` prefix: the grid binds to `Parent.ItemsSource`, the pager to `Parent.Pager`, the filter controls to `Parent.Filter.*`. It inherits `UIElementBase`; its content property is `Children`.

The collection is processed in one of three modes, set by `RunAt`. In `Client` mode the whole array is already in the model, and the component sorts, filters and pages it in the browser; filtering there is done by a template delegate. In `Server` and `ServerUrl` modes the stored procedure does the work: any change of the sort, the filter or the page reloads the data with new parameters, and the procedure returns one page — see [Paging & Filters](https://docs-llm.a2v10.com/sql/paging.md) for the SQL side. `ServerUrl` additionally writes the parameters into the page URL query string, so the state survives a browser refresh and back/forward navigation.

A `CollectionView` is usually attached to the whole page or dialog through the `CollectionView` property of [Page](https://docs-llm.a2v10.com/xaml/layouts/page.md) or [Dialog](https://docs-llm.a2v10.com/xaml/layouts/dialog.md). On a page, the toolbar, the taskpad, the pager and the main content then all sit inside it, and all of them can bind to `Parent`. It can also be placed in the content tree with its children inside it.

Collection-aware controls work with it directly. A click on a [DataGrid](https://docs-llm.a2v10.com/xaml/controls/datagrid.md) column header (with `Sort="True"`) changes the sort of the enclosing `CollectionView` — nothing else has to be written.

## Use When

- A list page or a browse dialog needs sorting, filtering or paging.
- `RunAt="ServerUrl"` — the index page of a catalog or a document journal: the state is in the URL.
- `RunAt="Server"` — a browse dialog, or a collection that is not the page's own (a nested or lazy array).
- `RunAt="Client"` — a small array loaded whole, sorted, filtered or paged in the browser.

## Do Not Use When

- The array is a part of the record being edited (document rows) and needs no filter or paging — bind the grid to the array directly, see [DataGrid](https://docs-llm.a2v10.com/xaml/controls/datagrid.md).
- The table is large and `RunAt="Client"` would load it whole — use `Server` or `ServerUrl` with [Paging & Filters](https://docs-llm.a2v10.com/sql/paging.md) instead.

## Syntax

```xml
<Page.CollectionView>
  <CollectionView ItemsSource="{Bind Documents}" RunAt="ServerUrl">
    <CollectionView.Filter>
      <FilterDescription>
        <FilterItem Property="Fragment" />
        <FilterItem Property="Agent" DataType="Object" />
      </FilterDescription>
    </CollectionView.Filter>
  </CollectionView>
</Page.CollectionView>
```

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `ItemsSource` | Array | The collection to process. Always a binding |
| `RunAt` | RunMode | `Client` (default) — processed in the browser; `Server` — processed by the stored procedure; `ServerUrl` — processed by the stored procedure, parameters also kept in the page URL. `ServerUrl` is not allowed in a dialog |
| `Filter` | FilterDescription | The filter properties and their initial values — see below. In `Client` mode requires `FilterDelegate` |
| `Sort` | SortDescription | The initial sort. `Client` only; on the server the model defines the sort |
| `PageSize` | Int32? | Page size. `Client` only; without it the whole collection is shown and the pager is hidden. On the server the model defines the page size |
| `FilterDelegate` | String | Name of a [template delegate](https://docs-llm.a2v10.com/template/delegates.md) that decides whether an item passes the filter. `Client` only, and required there whenever `Filter` is set |
| `Children` | UIElementCollection | Content property. The child elements |

In `Server` and `ServerUrl` modes the page size, the sort and the offset are not set in XAML: they come from the model, returned by the procedure through `$System` — see [Paging & Filters](https://docs-llm.a2v10.com/sql/paging.md).

See [Base Classes](https://docs-llm.a2v10.com/xaml/base-classes.md) for inherited properties.

### Properties available through Parent

| Property | Type | Description |
|----------|------|-------------|
| `Parent.ItemsSource` | Array | The visible part of the collection. On the client — the filtered and sorted items of the current page; on the server — the collection as the model returned it |
| `Parent.Filter` | Object | The current filter values, one property per filter item: `Parent.Filter.Fragment` |
| `Parent.Pager` | Object | The source for the `Source` property of [Pager](https://docs-llm.a2v10.com/xaml/controls/pager.md) |
| `Parent.ParentCollectionView` | Object | `Server` and `ServerUrl` only. The nearest enclosing `CollectionView` with server processing that this one sits inside |

### FilterDescription

A list of filter properties; at run time each one becomes a property of `Parent.Filter`. The short form is a string of property names separated by commas — every property is then a `String` with an empty initial value:

```xml
<CollectionView ItemsSource="{Bind Agents}" RunAt="Server" Filter="Fragment,Kind" />
```

The full form lists `FilterItem` elements (the content property of `FilterDescription` is `Items`):

| Property | Type | Description |
|----------|------|-------------|
| `Property` | String | Filter property name; it becomes `Parent.Filter.<Property>` |
| `DataType` | DataType | The value type; it sets the initial value when `Value` is not given: `String` (default) — an empty string; `Number`, `Currency` — `0`; `Boolean` — `false`; `Object` — `null`, a selected object (from a `Selector`); `Date` — an empty date; `Period` — the whole period. Any other type is not supported: the view fails to build |
| `Value` | Object | Initial value. A constant for `String`, `Number`, `Currency`, `Boolean` (`True` or `False`); for the other types a binding only |
| `Persistent` | Boolean | Server processing only. The value applies to every nested collection with the same path, not only the one this `CollectionView` works with — see Notes |

`Period` holds a period for a [PeriodPicker](https://docs-llm.a2v10.com/xaml/controls/periodpicker.md); `Object` holds a reference for a [Selector](https://docs-llm.a2v10.com/xaml/controls/selector.md) or a [SelectorSimple](https://docs-llm.a2v10.com/xaml/controls/selectorsimple.md).

### SortDescription

Meaningful for client processing only.

| Property | Type | Description |
|----------|------|-------------|
| `Property` | String | Name of the property to sort by |
| `Dir` | SortDirection | `Asc` (default) or `Desc` |

### Filter delegate

Called for every item of the collection; returns `true` if the item is shown.

| Argument | Description |
|----------|-------------|
| `this` | The root of the model (`TRoot`) |
| `item` | The collection item |
| `filter` | The filter object — `Parent.Filter` |

### Filter buttons

.NET Core and the Tabbed layout only. `Style="Chip"` on a [ComboBox](https://docs-llm.a2v10.com/xaml/controls/combobox.md), a [Selector](https://docs-llm.a2v10.com/xaml/controls/selector.md) or a [PeriodPicker](https://docs-llm.a2v10.com/xaml/controls/periodpicker.md) shows the filter as a button "*Label*: *value*", with no caret. A click opens the control's usual dropdown panel. The button is highlighted while the value is not empty — `Highlight` turns on by itself. The empty value means "all": an empty filter is no filter, so no default value is set. Several options visible at once are a [RadioGroup](https://docs-llm.a2v10.com/xaml/controls/radiogroup.md).

## Example

### Index page

A document journal: the procedure from [Paging & Filters](https://docs-llm.a2v10.com/sql/paging.md) returns `Documents` with the `Period`, `Fragment` and `Agent` filters; the view gives each of them a control.

```xml
<Page xmlns="clr-namespace:A2v10.Xaml;assembly=A2v10.Xaml" Title="Documents">
  <Page.CollectionView>
    <CollectionView ItemsSource="{Bind Documents}" RunAt="ServerUrl">
      <CollectionView.Filter>
        <FilterDescription>
          <FilterItem Property="Period" DataType="Period" />
          <FilterItem Property="Fragment" />
          <FilterItem Property="Agent" DataType="Object" />
        </FilterDescription>
      </CollectionView.Filter>
    </CollectionView>
  </Page.CollectionView>

  <Page.Toolbar>
    <Toolbar>
      <Button Icon="Plus" Content="Create"
              Command="{BindCmd Create, Url='/document/invoice/edit'}" />
      <Button Icon="Reload" Command="{BindCmd Reload}" />
      <ToolbarAligner />
      <SearchBox Value="{Bind Parent.Filter.Fragment}" />
    </Toolbar>
  </Page.Toolbar>

  <Page.Taskpad>
    <Taskpad>
      <Panel Header="Filters">
        <PeriodPicker Value="{Bind Parent.Filter.Period}" />
        <SelectorSimple Label="Agent" Value="{Bind Parent.Filter.Agent}"
                        Url="/catalog/agent" ShowClear="True" />
      </Panel>
    </Taskpad>
  </Page.Taskpad>

  <Page.Pager>
    <Pager Source="{Bind Parent.Pager}" />
  </Page.Pager>

  <DataGrid ItemsSource="{Bind Parent.ItemsSource}" Sort="True" FixedHeader="True"
            DoubleClick="{BindCmd OpenSelected, Argument={Bind Documents}, Url='/document/invoice/edit'}">
    <DataGridColumn Header="No" Content="{Bind No}" />
    <DataGridColumn Header="Date" Content="{Bind Date, DataType=Date}" />
    <DataGridColumn Header="Sum" Content="{Bind Sum, DataType=Currency}" Align="Right" />
    <DataGridColumn Header="Agent" Content="{Bind Agent.Name}" />
  </DataGrid>
</Page>
```

### Client filtering

A small array loaded whole. The delegate receives the item and the current filter and returns whether the item is shown.

```xml
<CollectionView ItemsSource="{Bind Units}" RunAt="Client" PageSize="20"
                Filter="Fragment" FilterDelegate="FilterUnit">
  <CollectionView.Sort>
    <SortDescription Property="Name" />
  </CollectionView.Sort>
  <TextBox Value="{Bind Parent.Filter.Fragment}" Label="Search" />
  <DataGrid ItemsSource="{Bind Parent.ItemsSource}" Sort="True">
    <DataGridColumn Header="Name" Content="{Bind Name}" />
  </DataGrid>
  <Pager Source="{Bind Parent.Pager}" />
</CollectionView>
```

```js
const template = {
  delegates: {
    FilterUnit(item, filter) {
      if (!filter.Fragment) return true;
      return item.Name.toLowerCase().includes(filter.Fragment.toLowerCase());
    }
  }
};

module.exports = template;
```

### A row of filter buttons

.NET Core and the Tabbed layout. A `RadioGroup` for the scope, three filter buttons, and a card list; the delegate applies all four filters on the client.

```xml
<CollectionView ItemsSource="{Bind Documents}" RunAt="Client" FilterDelegate="FilterDocument">
  <CollectionView.Filter>
    <FilterDescription>
      <FilterItem Property="Scope" DataType="String" />
      <FilterItem Property="Kind" DataType="String" />
      <FilterItem Property="State" DataType="Object" />
      <FilterItem Property="Period" DataType="Period" />
    </FilterDescription>
  </CollectionView.Filter>
  <StackPanel Orientation="Horizontal" Gap=".5rem" AlignItems="Center">
    <RadioGroup Value="{Bind Parent.Filter.Scope}">
      <RadioItem Value="mine">Mine</RadioItem>
      <RadioItem Value="">All</RadioItem>
    </RadioGroup>
    <ComboBox Style="Chip" Label="Kind" Value="{Bind Parent.Filter.Kind}">
      <ComboBoxItem Content="all" Value="" />
      <ComboBoxItem Content="Invoice" Value="1" />
      <ComboBoxItem Content="Waybill" Value="2" />
    </ComboBox>
    <Selector Style="Chip" Label="State" Value="{Bind Parent.Filter.State}"
              ItemsSource="{Bind Root.States}" />
    <PeriodPicker Style="Chip" Label="Period" Value="{Bind Parent.Filter.Period}" Display="Name" />
  </StackPanel>
  <CardList ItemsSource="{Bind Parent.ItemsSource}">
    <CardColumn Width="1*">
      <Span Content="{Bind Name}" Bold="True" />
    </CardColumn>
  </CardList>
</CollectionView>
```

```js
const template = {
  delegates: {
    FilterDocument(item, filter) {
      if (filter.Scope === 'mine' && !item.$Mine) return false;
      if (filter.Kind && item.Kind.$id != filter.Kind) return false;
      if (filter.State && item.State.$id !== filter.State.$id) return false;
      // "all time" is the range from the minimal to the maximal date
      if (item.Date < filter.Period.From || item.Date > filter.Period.To) return false;
      return true;
    }
  }
};

module.exports = template;
```

## Notes

- Bind the grid to `Parent.ItemsSource`, not to the model array: only the former is processed by the `CollectionView`.
- Any change of a filter value returns the collection to the first page.
- In `Server` and `ServerUrl` modes a change of the filter reloads the collection and passes the filter values to the model. The platform knows a filter only from what the procedure returns through `$System` with the `!Filter` modifier — `FilterItem Property="Agent"` ↔ `[!Documents.Agent.TAgent.RefId!Filter]`, see [Paging & Filters](https://docs-llm.a2v10.com/sql/paging.md).
- `Persistent` on a filter item of a nested collection: for `Agents[].Documents` the value applies to the `Documents` collection of every `Agents` item. Those collections return to the first page and are reloaded.
- `RunAt="ServerUrl"` in a dialog — the view fails to build. Use `RunAt="Server"` there.
- `RunAt="Client"` with a `Filter` and no `FilterDelegate` — the view fails to build.
- A filter value cannot be assigned from template code directly — use `$setFilter`, and `$clearFilter` to return to the initial values (`ServerUrl` only), see [Controller](https://docs-llm.a2v10.com/client/controller.md).
