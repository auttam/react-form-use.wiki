## API

### **useForm**(Array) _returns_ Object

#### Arguments

The hook accepts an array of field definitions that can have following properties-

| Property     | Type                                           | Default | Description                                                                 |
| ------------ | ---------------------------------------------- | ------- | --------------------------------------------------------------------------- |
| name         | string                                         |         | name of the field (required)                                                |
| value        | string \| boolean                              | `''`    | initial value                                                               |
| error        | string                                         |         | initial error                                                               |
| valueChanged | callback `(value, setError, getField) => void` |         | called when the value of an input element gets changed, more details below. |

#### Returns Object

The hook returns an object containing the fields to be used with the `<input />` elements along with the handlers for handling their events. The returned object also contains some methods helpful for working with these fields.

```js
const {
  handleChange,
  handleSubmit,
  handleReset,
  setValue,
  setError,
  ...fields
} = useForm([{ name: 'name' }, { name: 'email' }]);
```

Following are the properties of each field object returned -

| Property     | Type                  | Description                                                    |
| ------------ | --------------------- | -------------------------------------------------------------- |
| name         | `string`              | name of the field                                              |
| value        | `string` \| `boolean` | value of the field                                             |
| initialValue | `string` \| `boolean` | initial value of the field                                     |
| dirty        | `boolean`             | flag to indicate that the value has been changed               |
| error        | `string`              | field error set by using `setError` or `setFieldError` methods |
| invalid      | `boolean`             | flag to indicate that field has invalid value                  |

#### Event Handlers

| Name         | Element    | Event  | Description                                                                            |
| ------------ | ---------- | ------ | -------------------------------------------------------------------------------------- |
| handleChange | `<input/>` | change | updates field's value, element must have a name matching the name of the defined field |
| handleReset  | `<form/>`  | reset  | reset values and errors to the initial value                                           |

#### Methods

| Method   | Params                                       | Returns | Description                       |
| -------- | -------------------------------------------- | ------- | --------------------------------- |
| setValue | name: `string`, value: `string` \| `boolean` | `void`  | method to set a value of a field  |
| setError | name: `string`, error: `string`              | `void`  | method to set an error on a field |

#### Callbacks

`valueChanged` (value, setError, getField)=>void

| Param    | Type                         | Description                                |
| -------- | ---------------------------- | ------------------------------------------ | -------------------------- |
| value    | value: `string` \| `boolean` |                                            | current value of the field |
| setError | (error: `string`)=> `void`   | function to set field error                |
| getField | (name: `string`=> `Object`   | function to get another field by its name. |
