## Namespace

UserAgent exists into the WebModule namespace.  
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

- [new ForceClick](#new-forceclick) - create a ForceClick instance.
- [ForceClick#disable](#forceclickprototypedisable) - disable force click
- [ForceClick#enable](#forceclickprototypeenable) - enable force click


## new ForceClick

new ForceClick(**callback**:Function = null, **selector**:CSSSelectorString = ".disable-force-click"):this は、ForceClick のインスタンスを生成し返します。

**callback** は省略できます。省略した場合はリンククリックで `location.href = "a要素のhref";` を実行し、`<a href="...">` のデフォルトアクションを模倣します(ページ遷移します)。より細かな制御を行いたい場合に **callback** を指定してください。

**selector** は適用対象を指定する場合に設定してください。

```js
// pretty code
new ForceClick().disable();
```

```js
var forceClick = new ForceClick(function(event, href, force) {
  if (force > 0.4) {
    location.href = href;
  } else {
    location.href = href;
  }
});

forceClick.disable();
```

## ForceClick.prototype.disable

ForceClick#disable():void は、new ForceClick で指定した **selector** に一致する a要素をドキュメントから検索し、force click を無効化します。

**selector** と一致する a要素がクリックされると、**callback** を callback(event:Event, href:URLString, force:Number):void の形で呼び出します。event には touchend イベントの EventObject が, href には `<a href="...">` の値が、force にはリンクを押した強さ(0.0 - 1.0)が渡されます。



## ForceClick.prototype.enable

ForceClick#enable():void は、ForceClick#disable() で無効化した force click を元に戻します。

