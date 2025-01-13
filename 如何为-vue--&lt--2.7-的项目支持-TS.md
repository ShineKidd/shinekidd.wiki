公司 vue2.6 的项目 2 年半前实现了 TS，但是随着生态演进 vue-official 插件开始无法识别 vue2 全局组件了。现在从头在梳理一遍：

1. 使用 `@vue/composition-api@1.7.2` 因为修复了类型导出问题

2. tsconfig.json 增加如下代码

```json
{
 "vueCompilerOptions": {
    "target": 2
  }
}
```

3. 注册全局组件类型，这里以 ant-design-vue 1.x 为例

```ts
import Antd from 'ant-design-vue';

declare module '@vue/runtime-core' {
  interface GlobalComponents {
    Affix: typeof Antd.Affix
    AAlert: typeof Antd.Alert
    ...
}
```
这里需要注意的是要改写 'ant-design-vue' 1.x 组件的类型声明，以 Affix 组件为例：

```diff

import { AntdComponent } from './component'

export declare class Affix extends AntdComponent {
+  $props: {
    /**
     * Pixels to offset from top when calculating position of scroll
     * @default 0
     * @type number
     */
    offsetTop?: number;

    /**
     * Pixels to offset from bottom when calculating position of scroll
     * @type number
     */
    offsetBottom?: number;

    /**
     * specifies the scrollable area dom node
     * @default () => window
     * @type Function
     */
    target?: () => HTMLElement;
+  }
}
```




结构参考自 vue2 的构造器声明

```ts
export interface Vue {
  readonly $el: Element;
  readonly $options: ComponentOptions<Vue>;
  readonly $parent: Vue;
  readonly $root: Vue;
  readonly $children: Vue[];
  readonly $refs: { [key: string]: Vue | Element | (Vue | Element)[] | undefined };
  readonly $slots: { [key: string]: VNode[] | undefined };
  readonly $scopedSlots: { [key: string]: NormalizedScopedSlot | undefined };
  readonly $isServer: boolean;
  readonly $data: Record<string, any>;
  readonly $props: Record<string, any>;
  readonly $ssrContext: any;
  readonly $vnode: VNode;
  readonly $attrs: Record<string, string>;
  readonly $listeners: Record<string, Function | Function[]>;

  $mount(elementOrSelector?: Element | string, hydrating?: boolean): this;
  $forceUpdate(): void;
  $destroy(): void;
  $set: typeof Vue.set;
  $delete: typeof Vue.delete;
  $watch(
    expOrFn: string,
    callback: (this: this, n: any, o: any) => void,
    options?: WatchOptions
  ): (() => void);
  $watch<T>(
    expOrFn: (this: this) => T,
    callback: (this: this, n: T, o: T) => void,
    options?: WatchOptions
  ): (() => void);
  $on(event: string | string[], callback: Function): this;
  $once(event: string | string[], callback: Function): this;
  $off(event?: string | string[], callback?: Function): this;
  $emit(event: string, ...args: any[]): this;
  $nextTick(callback: (this: this) => void): void;
  $nextTick(): Promise<void>;
  $createElement: CreateElement;
}
```



