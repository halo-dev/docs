`BatchOperationItem<T>` 与 `BatchOperationContext<T>` 由 `@halo-dev/ui-shared` 提供，请直接使用当前依赖中的类型，不要根据本页重新定义。`priority` 和使用 `markRaw` 包装的 `component` 为必需字段，`props`、`label`、`hidden`、`permissions` 和 `action` 为可选字段。

```ts
export interface BatchOperationContext<T> {
  items: readonly T[];
  refresh: () => void | Promise<unknown>;
  clearSelection: () => void;
}

export interface BatchOperationItem<T> {
  priority: number;
  component: Raw<Component>;
  props?: Record<string, unknown>;
  label?: string;
  hidden?: boolean;
  permissions?: string[];
  action?: (context: BatchOperationContext<T>) => void | Promise<void>;
}
```

`priority` 越小，批量操作的显示位置越靠前。
