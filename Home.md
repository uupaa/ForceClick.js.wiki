ForceClick.js は、iPhone 6s で `<a href="...">` を強くクリックした時に発生するリンク先のプレビュー機能を無効化します。

## 使い方

HTML/CSS/JS を組み合わせることで、リンク先のプレビュー機能を無効化します。

1. ForceClick.js を適用したい HTML に `class="disable-force-click"` を設定し `<a href="..." class="disable-force-click">` とします

2. `.disable-force-click` を CSS に追加します。以下を参考にしてください

    ```css
    a[href] {
      font-size: 20pt;
    }
    .disable-force-click {
      color: blue;
      cursor: pointer;
      text-decoration: underline;
      -webkit-user-select: none;   /* required */
      -webkit-touch-callout: none; /* required */
    }
    ```

3. js を追加します

    ```js
    var ua   = new UserAgent();
    var spec = new Spec(ua);

    if (spec.FORCE_TOUCH) {
        new ForceClick().disable();
    }
    ```

## デバッグ用

以下はデバッグ用のコードです。force の値が 0.4 以下なら背景色を青に、0.4より大きければ黄色にします。

```js
var ua    = new UserAgent();
var spec  = new Spec(ua);
var forceClick = null;

if (spec.FORCE_TOUCH) {
    ForceClick.VERBOSE = true;

    forceClick = new ForceClick(function(event,   // @arg Event - Event Object
                                         href,    // @arg URLString - href value
                                         force) { // @arg Number - force touch value. 0.0 - 1.0
        if (force <= 0.4) {
            document.body.style.cssText = "background-color: blue";
        } else {
            document.body.style.cssText = "background-color: yellow";
        }
        // reset bg-color
        setTimeout(function() {
            document.body.style.cssText = "background-color: white";
        }, 500);
    });

    forceClick.disable();
}
```

