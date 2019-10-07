Providing your own field template to a uiSchema by specifying a ui:ArrayFieldTemplate property.

`const uiSchema = {
  "ui:ArrayFieldTemplate": ArrayFieldTemplate
}

render((
  <Form schema={schema}
        uiSchema={uiSchema} />,
), document.getElementById("app"));`