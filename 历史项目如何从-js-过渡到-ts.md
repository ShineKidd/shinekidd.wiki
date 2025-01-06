## 目标：增加类型注释，逐步过渡到 ts

1. 处理全局变量

假设我们在 `./src/global.js` 给 window 上挂载了全局变量 `my_global_obj`

要给 `my_global_obj` 添加类型，在 src 录新建 `global.d.ts`

```ts
declare var my_global_obj: import('./global.js')
```

2. 对 js 文件实现类型检查

假设我们使用了 jquery 并挂在 window 上

在根目录新建 `jsconfig.json` 文件
```json
{
  "compilerOptions": {
    "types": ["@types/jquery"],
    "allowJs": true,
    "strict": true
  },
  "include": ["src"]
}
```
假设 src 目录下存在一个 utils.js 文件内容如下，增加如下注释即可实现类型检查

```diff
+// @ts-check
+
+/**
+ * 求两数之和
+ * @param {number} num1
+ * @param {number} num2
+ * @returns {number}
+ */
function add (num1, num2) {
  return num1 + num2
}
```

