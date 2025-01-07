使用 `react-native-webview` 库渲染 `webview` 组件

1. 封装 webview 组件 

```tsx
import {useNativeSDK} from '@/utils/sdk';
import {WebView} from 'react-native-webview';
import {useRef} from 'react';

function RenderWebview () {
  const webviewRef = useRef<WebView>(null);

  const {SDKCode, handleMessage} = useNativeSDK({
    runScript(script: string) {
      webviewRef.current!.injectJavaScript(script);
    },
  });

  return (
    <WebView
      ref={webviewRef}
      onMessage={handleMessage}
      injectedJavaScript={SDKCode}
    />
  )
}
```

2. 封装 SDK

```ts
import {getUniqueId} from 'react-native-device-info';
import * as Print from 'expo-print';
import {WebViewMessageEvent} from 'react-native-webview';

type CallInfo = {
  api: string;
  callback: string;
  args?: unknown;
};

export type MayBeInvokeData = {
  __invoke?: CallInfo;
};

const SDKCode = `;(function () {
  function callSdk(apiName, params, option) {
    const {timeout = 5000} = option || {}

    const callbackName = 'sdk_call_' + Math.random().toString().slice(2)
    return new Promise((resolve, reject) => {
      window.ReactNativeWebView.postMessage(JSON.stringify({
        __invoke: { api: apiName, callback: callbackName, args: params },
      }))

      window[callbackName] = function (result) {
        if (result.status === 'success') {
          resolve(result.data)
        } else {
          reject(warn(result.message))
        }
      }

      timeout && setTimeout(() => reject(warn(\`call \${apiName} timeout!\`)), timeout)
    }).finally(() => {
      delete window[callbackName]
    })
  }

  function warn (msg) {
    return new Error(\`[SDK]: \${msg}\`)
  }

  window.NativeSDK = new Proxy({
    device: {

    },
  }, {
    get(target, key, receiver) {
      const origin = Reflect.get(target, key, receiver)
      if (origin != null) {
        return origin
      }
      return function (params, option) { return callSdk(key, params, option) }
    }
  })
}());`;

export function useNativeSDK(option: {runScript: (script: string) => void}) {
  const createSuccess = (callback: string) => (data: unknown) =>
    option.runScript(
      `window.${callback} && ${callback}(${JSON.stringify({
        data,
        status: 'success',
        message: 'ok',
      })});`,
    );
  const createFail = (callback: string) => (err: string | Error) =>
    option.runScript(
      `window.${callback} && ${callback}(${JSON.stringify({
        data: null,
        status: 'fail',
        message: err.toString(),
      })});`,
    );

  const onInvoke = ({callback, args, api}: CallInfo) => {
    const success = createSuccess(callback);
    const fail = createFail(callback);

    switch (api) {
      // 获取设备 UID
      case 'getDeviceId': {
        getUniqueId().then(success).catch(fail);
        break;
      }

      // 打印
      case 'print': {
        if (args && typeof args === 'object' && 'html' in args && typeof args.html === 'string') {
          const {html, ...option} = args;
          Print.printAsync({...option, html})
            .then(success)
            .catch(fail);
        } else {
          fail('The `html` prop is required!');
        }
        break;
      }

      default: {
        fail(`API ${api} not exist!`);
      }
    }
  };

  function handleMessage(event: WebViewMessageEvent) {
    try {
      const data = JSON.parse(event.nativeEvent.data) as MayBeInvokeData;
      if (typeof data.__invoke === 'object') {
        onInvoke(data.__invoke);
      }
    } catch (e) {
      console.error(e);
    }
  }

  return {
    SDKCode,
    handleMessage,
  };
}
```

3. 在 html 页面中调用

```js
window.NativeSDK.print({html: '<p>hello</p>'}).then(() => console.log('success') )
```

