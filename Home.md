# Vue Datatable UI component (WIP)

This Vue component is wrapper to the [jQuery Datatables](https://datatables.net/) that can be used in any Vue web app or, server rendered web apps that uses Vue as UI / UX enhancer or implementation.

## Usage

For Vue 2.x apps please build the component from [2.x branch](https://github.com/grey-dev-0/vue-datatables/tree/2.x) and, for Vue 3.x apps [3.x branch](https://github.com/grey-dev-0/vue-datatables/tree/3.x) is where to build the component from.

As this project is still work in progress, however its basic functionality is ready-to-use including the `vue-datafilter` feature which adds a filter form to your markup, which is used to search in an initialized `vue-datatable` component's columns i.e. filters for searching in a datatables table's columns with ease.

### The Datatable Component

Provided that the component is loaded in your app's view its usage would be as the following:

```vue
<vue-datatable ref="myTable" datatable-id="my-table">
    <dt-column name="field_one" data="field_one"></dt-column>
    <dt-column name="custom_table.field_two" data="field_two" :render="myRenderMethod"></dt-column>
    <dt-column name="field_three" :data="myRowRenderMethod" class-name="nowrap" last></dt-column>
</vue-datatable>
```
The `vue-datatable` requires the `ref` and,`datatable-id` props to be passed as shown in the example above, but also supports the following optional props:

- `url` The URL of the data source where the component will fetch the data from using `ajax`.`url` [datatable option](https://datatables.net/reference/option/ajax), if not submitted the current page URL will be assumed as default value.<br/>**The component will always try getting the data using ajax as server processing is on by default**
- `sort` that sets which column(s) to sort by and in which direction as defined in the `order` [datatable option](https://datatables.net/reference/option/order)<br/>The table is sorted by the first column ascending by default if this prop is not submitted.
- `dom` The default DOM elements to be used in the datatable as defined in [this datatable option](https://datatables.net/reference/option/dom), the default datatable value is used.
- `ajax-data` To manipulate the ajax request data sent by datatables as defined in [this option](https://datatables.net/reference/option/ajax.data).
- `ajax-complete` You can pass a method of your own to this prop which will be called on every fetch done by datatables, more details of this method is explained [here](https://datatables.net/reference/option/ajax).
