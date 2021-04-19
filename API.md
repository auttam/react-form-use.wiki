## **useForm**(Array) _returns_ Object

### Arguments

The hook accepts 2 arguments 
- An `Array` of the field specific options (required)
- An `Object` of form options (optional)

#### Field Options
| Property     | Type                                           | Default | Description                                                                 |
| ------------ | ---------------------------------------------- | ------- | --------------------------------------------------------------------------- |
| name         | string                                         |         | name of the field (required)                                                |
| value        | string \| boolean                              | `''`    | initial value, must be a `boolean` if being used with a checkbox or a radio buttons                                                              |
| transform     | callback `(newValue, prev) => string`         |         | callback for transforming value when the value gets changed                               |
| validate| callback `({value, setError, getField}) => boolean\|void` |         | callback to validate value when the value gets changed. Marks field as invalid if returns `false` or when error is set using `setError` |

##### Passing `transform` and `validate` callbacks

```js
const optionsList = [
  {
    name: "enroll",
    value: false
  },
  {
    name: "email",
    value: "",
    // transform value on change
    transform: value => value.toUpperCase(),
    // validate value on change
    validate: ({ value, setError, getField }) => {
      // updated value of the field
      console.log(value);
      // getting data of another field
      const enroll = getField("enroll");
      // setting error on the email field
      if (enroll.value && !value) {
        setError("Email cannot be blank");
      }
    }
  }
];

```
#### Form Options
| Property     | Type                                           | Default | Description                                                                 |
| ------------ | ---------------------------------------------- | ------- | --------------------------------------------------------------------------- |
| submit       | callback `({getValue, getFields, getObject}) => void` |         | called when form is submitted (via form helper `submit()` or when `handleSubmit` is triggered) |

Check [this example](https://stackblitz.com/edit/react-vdany9?devtoolsheight=33&embed=1&file=src/App.js&hideNavigation=1) on how to submit the form using `submit` callback.

### Returned Object

The hook returns an object containing the fields to be used with the `<input />` elements along with the helpful methods to work with the form and its data.
| Property     | Type                  | Description                                                    |
| ------------ | --------------------- | -------------------------------------------------------------- |
| fields | Array<Field> | array of fields in the same order the options are passed to the hook |
| setFieldValue|Function(fieldName:String,value:String\|Boolean)| method to set field value|
| setFieldError|Function(fieldName:String,error:String)|method to set field error |
| reset | Function| method to reset all fields to the initial values |
| submit | Function| method to manually call `submit` callback of the form options argument passed to the hook |
| handleSubmit|Function| event handler for `<form />` on submit event. See [example.](https://stackblitz.com/edit/react-vdany9?devtoolsheight=33&embed=1&file=src/App.js&hideNavigation=1)|

### Returned Object
| isDirty | Function| flag that indicates at least one of the fields is dirty |
| isInvalid| Function| flag that indicates at least one of the fields is invalid |

#### Field Object
##### properties
Following are the properties of each field object returned in the `fields` array -

| Property     | Type                  | Description                                                    |
| ------------ | --------------------- | -------------------------------------------------------------- |
| name         | `string`              | name of the field                                              |
| value        | `string` \| `boolean` | value of the field                                             |
| initialValue | `string` \| `boolean` | initial value of the field                                     |
| dirty        | `boolean`             | flag to indicate that the value has been changed               |
| error        | `string`              | field error set by using `setError` or `setFieldError` methods |
| invalid      | `boolean`             | flag to indicate that field has invalid value                  |

##### Methods

| Method   | Params                                       | Returns | Description                       |
| -------- | -------------------------------------------- | ------- | --------------------------------- |
| setValue | name: `string`, value: `string` \| `boolean` | `void`  | method to set a value of a field  |
| setError | name: `string`, error: `string`              | `void`  | method to set an error on a field |
| validate |                                              | `void`  | method to validate the field by running its `validate` callback |

##### Event Handlers

| Name         | Element    | Event  | Description                                                                            |
| ------------ | ---------- | ------ | -------------------------------------------------------------------------------------- |
| handleChange | `<input/>` | change | updates field's value, element |
