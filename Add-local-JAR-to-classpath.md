> formerly asked in https://github.com/naxmefy/node-jdbc/issues/9

**Example**

```typescript
Import { Java } from '@naxmefy/jdbc';

Java.getInstance().addClasspath([
  'path/to/lib.jar'
]);
```

This only works if the JVM is not created yet, e.g. if you called a JDBC action before