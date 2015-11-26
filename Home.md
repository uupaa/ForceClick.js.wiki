ForceClick.js は、iPhone 6s で `<a href="...">` を強くクリックした時に発生するリンク先のプレビュー機能を無効化します。

## Demo

iPhone 6s で [demo](http://uupaa.github.io/Examples/demo/ForceClick.js/test/index.html) にアクセスし、上段のリンクを軽くタッチ, 長くタッチ, 強くタッチしたあとに、下段のリンクを同じように操作してみてください。下段ではそれらの操作が機能しないようになっています。

![](https://gyazo.com/60b9436fa936220f64b165773159f1eb.png)

## 使い方

HTML/CSS/JS を組み合わせることで、リンク先のプレビュー機能を無効化します。

1. ForceClick.js を適用したい リンクに `class="disable-force-click"` を追加します

    ```html
    <!--
    <a href="http://example.com/">go to example.com</a>
    -->
    <a href="http://example.com/" class="disable-force-click">go to example.com</a>
    ```

2. 次に `.disable-force-click` を CSS に追加します。以下を参考にしてください

    ```css
    a[href] {
      font-size: 20pt; /* ここはお好みで */
    }
    .disable-force-click {
      color: blue;
      cursor: pointer;
      text-decoration: underline;
      -webkit-user-select: none;   /* required */
      -webkit-touch-callout: none; /* required */
    }
    ```

3. 最後に js を追加します

    ```js
    var ua   = new UserAgent();
    var spec = new Spec(ua);

    if (spec.FORCE_CLICK) {
        new ForceClick().disable();
    }
    ```

## デバッグ用

以下はデバッグ用のコードです。force の値が 0.4 以下なら背景色を青に、0.4より大きければ黄色にします。

```js
var ua   = new UserAgent();
var spec = new Spec(ua);
var forceClick = null;

if (spec.FORCE_CLICK) {
    ForceClick.VERBOSE = true;

    forceClick = new ForceClick(function(event,   // @arg Event - Event Object
                                         href,    // @arg URLString - anchor href value. <a href="...">
                                         force) { // @arg Number - force touch value. 0.0 - 1.0
        if (force <= 0.4) { // threshold value
            document.body.style.cssText = "background-color: blue";   // 弱いクリック
        } else {
            document.body.style.cssText = "background-color: yellow"; // 強いクリック
        }
        // reset bg-color
        setTimeout(function() {
            document.body.style.cssText = "background-color: white";
        }, 500);
    });

    forceClick.disable();
}
```

