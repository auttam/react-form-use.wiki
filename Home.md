## react-form-use hook
A simple hook for your react forms.

### Basic usage
You can use the hook to simply create the state of your input control or build the whole form using the hook. Following example shows creating a single field for an input control -

```jsx
import React from "react";
import { useForm } from "react-form-use";

const App = () => {
  const {
    fields: [myField],
  } = useForm([{ name: "myField" }]);

  return <input value={myField.value} onChange={myField.handleChange} />;
};

```
Check [API page](https://github.com/auttam/react-form-use/wiki/API) for more details.

### More Examples
- [Hello World Example](https://stackblitz.com/edit/react-form-use-xwp127?embed=1&file=src/App.js&hideExplorer=1) - Basic Usage
- [Simple Form Example](https://stackblitz.com/edit/react-form-use-rv7unm?devtoolsheight=33&embed=1&file=src/App.js&hideExplorer=1&hideNavigation=1) - Field validation, Custom error message, Form reset, Form submit
- [Transform Value Example](https://stackblitz.com/edit/react-form-use-6a6n9q?embed=1&file=src/App.js&hideExplorer=1) - Modify the value onChange using the `transform` callback
- [Select Element Example](https://stackblitz.com/edit/react-form-use-hrrwov?embed=1&file=src/App.js&hideExplorer=1) - Working with single and multiple Select elements