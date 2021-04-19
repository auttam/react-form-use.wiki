## react-form-use hook

The `react-form-use` is a react hook that makes it easy to work with the multiple form controls in the react components.

### Basic use - Creating the fields
The hook accepts an array of options and returns an array of field objects. These field objects contains data as well as methods to be used with the input controls.

```jsx
import React from "react";
// 1. import hook
import { useForm } from "react-form-use";

export default function App() {
  // 2. Create fields by passing options for each field
  //    Note: fields are return in the same order the options are passed to the hook
  const {
    fields: [myField1, myField2]
  } = useForm([
    { name: "myField1", value: "v1" },
    { name: "myField2", value: "v2" }
  ]);

  return (
    <div>
      <h1>Basic Use - Creating the fields</h1>
      {/* 3. Use the Fields with the form controls */}
      <input value={myField1.value} onChange={myField1.handleChange} />
      <input value={myField2.value} onChange={myField2.handleChange} />
      <pre>
        <p>{JSON.stringify(myField1, null, 2)}</p>
        <p>{JSON.stringify(myField2, null, 2)}</p>
      </pre>
    </div>
  );
}
```
Run the above example [here](https://stackblitz.com/edit/react-cmpteu?embed=1&file=src/App.js).

### More Examples
1. [Change value to the upper case on change (transform)](https://stackblitz.com/edit/react-egthgp?embed=1&file=src/App.js)
2. [Working with the radio button group](https://stackblitz.com/edit/radio-group-native?embed=1&file=src/App.js)
3. [Validating field](https://stackblitz.com/edit/react-gy4ws9?embed=1&file=src/App.js)
4. [Reset all fields to the initial values](https://stackblitz.com/edit/react-9zcpg5?embed=1&file=src/App.js)
5. [Allow/prevent value change conditionally](https://stackblitz.com/edit/react-srdjzj?embed=1&file=src/App.js)
6. [Submit form data](https://stackblitz.com/edit/react-vdany9?devtoolsheight=33&embed=1&file=src/App.js&hideNavigation=1)
