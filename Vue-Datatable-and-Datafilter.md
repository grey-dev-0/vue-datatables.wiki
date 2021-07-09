# Vue Datatable UI component (WIP)

This Vue component is wrapper to the [jQuery Datatables](https://datatables.net/) that can be used in any Vue web app or, server rendered web apps that uses Vue as UI / UX enhancer or implementation.

## Usage

For Vue 2.x apps please build the component from [2.x branch](https://github.com/grey-dev-0/vue-datatables/tree/2.x) and, for Vue 3.x apps [3.x branch](https://github.com/grey-dev-0/vue-datatables/tree/3.x) is where to build the component from.

As this project is still work in progress, however its basic functionality is ready-to-use including the `vue-datafilter` feature which adds a filter form to your markup, which is used to search in an initialized `vue-datatable` component's columns i.e. filters for searching in a datatables table's columns with ease.

**IMPORTANT:** All third-party libraries used in this project - including VueJS - are externalized **i.e. you have to either import them in your build with this project or, include them in your views in normal `script` tags** and, they are:

- Bootstrap 4
- jQuery 3.2.1 or later
- Select2 4.0.3 or later
- MomentJS
- Lodash
- [daterangepicker](https://www.daterangepicker.com)

### The Datatable Component

Provided that the component is loaded in your app's view its usage would be as follows:

```vue
<vue-datatable ref="myTable" datatable-id="my-table">
    <dt-column name="field_one" data="field_one">Field One Title</dt-column>
    <dt-column name="custom_table.field_two" data="field_two" :render="myRenderMethod">Title of Field Two</dt-column>
    <dt-column name="field_three" :data="myRowRenderMethod" class-name="nowrap" last>Third's Title</dt-column>
</vue-datatable>
```
The `vue-datatable` requires the `ref` and,`datatable-id` props to be passed as shown in the example above, but also supports the following optional props:

- `url` The URL of the data source where the component will fetch the data from using `ajax`.`url` [datatable option](https://datatables.net/reference/option/ajax), if not submitted the current page URL will be assumed as default value.<br/>**The component will always try getting the data using ajax as server processing is on by default**
- `sort` that sets which column(s) to sort by and in which direction as defined in the `order` [datatable option](https://datatables.net/reference/option/order)<br/>The table is sorted by the first column ascending by default if this prop is not submitted.
- `dom` The default DOM elements to be used in the datatable as defined in [this datatable option](https://datatables.net/reference/option/dom), the default datatable value is used.
- `ajax-data` To manipulate the ajax request data sent by datatables as defined in [this option](https://datatables.net/reference/option/ajax.data).
- `ajax-complete` You can pass a method of your own to this prop which will be called on every fetch done by datatables, more details of this method is explained [here](https://datatables.net/reference/option/ajax).

### The Column Component

The `dt-column` component is a mandatory sub-component required within the `vue-datatable`, which represents the column definition - including its rendered label -, at least one `dt-column` is required for a `vue-datatable` instance to work, the title of the column must be specified within the `dt-column` tag itself as shown in the previous usage example, and it has the following props:

- `name` of the column as defined in [columns.name datatable option](https://datatables.net/reference/option/columns.name).
- `data` source of the column as defined in [columns.data datatable option](https://datatables.net/reference/option/columns.data).
- `render` function of the columns as defined in [columns.render datatable option](https://datatables.net/reference/option/columns.render).
- `visible` flag to determine if a column should be visible in the table as defined [in this option](https://datatables.net/reference/option/columns.visible).
- `searchable` flag determines if a column can be searched by using datatables search filters as defined [in this option](https://datatables.net/reference/option/columns.searchable).
- `orderable` flag determines if a column can be sorted as explained in [this option](https://datatables.net/reference/option/columns.orderable).
- `class-name` of the column can be set to add extra css classes to the column's `td` tags as explained [here](https://datatables.net/reference/option/columns.className).
- `default-content` of the column sets the default text written in the column if there is no data supplied to it, as explained in [this option](https://datatables.net/reference/option/columns.defaultContent).
- `last` is a **required prop** for the **Vue 3.x version** of this project, which needs to be added to the last `dt-column` element in all `vue-datatable` components.

### The Filter Component

The `vue-datafilter` component is a stand-alone UI component that utilizes bootstrap 4 to create a form of filters, currently it only supports filtering a single `dataTable` instance accessible via a shared `root` Vue app and, it has only one optional prop which is `cols`, that determines how many cells - bootstrap columns - will be used in each row in the rendered filters form element, the default value is set to `5` filters per row.

It **requires** at least one inner `dt-filter` sub-components, which defines a filter to be used for filtering the data of the shared `vue-datatable` instance, each filter can search into one designated column in the datatable, the filter component can be used as follows:

```vue
<vue-datafilter :cols="4">
    <dt-filter name="field_one" type="text" label="Field One Filter"></dt-filter>
    <dt-filter name="custom_table.field_two" type="date" label="Field Two Filter" :options="{opens: 'left'}"></dt-filter>
    <dt-filter name="field_three" type="select" label="Field Three Filter" :values="[
        {value_one: 'Value One Title'},
        {value_two: 'Value Two Title'},
        {value_three: 'Value Three Title'}
    ]"></dt-filter>
</vue-datafilter>
```

There are three **required props** in the `dt-filter` sub-components:

- `name` of the datatable column that the filter will search in, it must match the `name` prop of the `dt-column` that needs searching.
- `label` of the filter which will be used as a label for the filter and, a placeholder within the rendered filter input.
- `type` of the filter which can be either `text`, `date` - for date range filtering -, `select` or, `select2` - for filtering by single selected option.

The `date` type has an optional `options` prop which currently only supports an object including an `opens` parameter, which determines the date range selector dropdown direction to the "right" - default - or to the "left".

The `select` and `select2` types require the `values` prop which specifies the select element options as an object, the object keys are the option values and, the object values are the option titles.