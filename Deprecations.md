## Data Tables automatic selectors

The Data Tables component currently supports creating checkboxes for rows for developers. This is being deprecated. There are numerous issues with the implementation and adding in support to handle these problems will only add a good portion of complexity to a component that is otherwise very simple. If you are currently using `mdl-data-table--selectable` then this will affect you. The recommended alternative is for developers to create the checkboxes on their own.

| Current | Future |
|---------|```html
&lt;table class="mdl-data-table mdl-js-data-table mdl-data-table--selectable mdl-shadow--2dp">
  &lt;thead>
    &lt;tr>
      &lt;th class="mdl-data-table__cell--non-numeric">Material&lt;/th>
      &lt;th>Quantity&lt;/th>
      &lt;th>Unit price&lt;/th>
    &lt;/tr>
  &lt;/thead>
  &lt;tbody>
    &lt;tr>
      &lt;td class="mdl-data-table__cell--non-numeric">Acrylic (Transparent)&lt;/td>
      &lt;td>25&lt;/td>
      &lt;td>$2.90&lt;/td>
    &lt;/tr>
    &lt;tr>
      &lt;td class="mdl-data-table__cell--non-numeric">Plywood (Birch)&lt;/td>
      &lt;td>50&lt;/td>
      &lt;td>$1.25&lt;/td>
    &lt;/tr>
    &lt;tr>
      &lt;td class="mdl-data-table__cell--non-numeric">Laminate (Gold on Blue)&lt;/td>
      &lt;td>10&lt;/td>
      &lt;td>$2.35&lt;/td>
    &lt;/tr>
  &lt;/tbody>
&lt;/table>
```| Future code |