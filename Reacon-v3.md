```javascript
{
  identifier: 'FooBar',
  displayName: 'FooBar',
  content: {
    elementName: 'div',
    children: [
      {
        elementName: 'p',
        children: 'Foo',
      }
    ],
  },
  defaultProps: {
    static: true,
  },
}
```

```javascript
function FooBar() {
  return <div><p>Foo</p></div>;
}
FooBar.displayName = 'FooBar';
FooBar.defaultProps = ...;
```

```javascript
{
  identifier: 'FooBar',
  displayName: 'FooBar',
  content: {
    elementName: 'div',
    children: [
      {
        elementName: 'p',
        children: '{props.name}',
      }
    ],
  },
  defaultProps: {
    static: true,
  },
}
```

```javascript
function FooBar(props) {
  return <div><p>{props.name}</p></div>;
}
FooBar.displayName = 'FooBar';
FooBar.defaultProps = ...;
```