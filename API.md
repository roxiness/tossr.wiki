
## Functions

<dl>
<dt><a href="#beforeEval">beforeEval(dom)</a></dt>
<dd><p>Called before the app script is evaluated</p>
</dd>
<dt><a href="#afterEval">afterEval(dom)</a></dt>
<dd><p>Called after the app script is evaluated</p>
</dd>
<dt><a href="#ssr">ssr(template, script, url, [options])</a> ⇒ <code>string</code></dt>
<dd><p>Renders an HTML page from a HTML template, an app bundle and a path</p>
</dd>
</dl>

<a name="beforeEval"></a>

## beforeEval(dom)
Called before the app script is evaluated

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| dom | <code>object</code> | The DOM object |

<a name="afterEval"></a>

## afterEval(dom)
Called after the app script is evaluated

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| dom | <code>object</code> | The DOM object |

<a name="ssr"></a>

## ssr(template, script, url, [options]) ⇒ <code>string</code>
Renders an HTML page from a HTML template, an app bundle and a path

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| template | <code>string</code> | Html template (or path to a HTML template). |
| script | <code>string</code> | Bundled JS app (or path to bundled bundle JS app). |
| url | <code>string</code> | Path to render. Ie. /blog/breathing-oxygen-linked-to-staying-alive |
| [options] | <code>object</code> | Options |
| [options.host] | <code>string</code> | hostname to use while rendering. Defaults to http://jsdom.ssr |
| [options.eventName] | <code>string</code> | event to wait for before rendering app. Defaults to 'app-loaded' |
| [options.beforeEval] | <code>domFn</code> | Executed before script is evaluated. |
| [options.afterEval] | <code>domFn</code> | Executed after script is evaluated. |
| [options.meta] | <code>object</code> | Metadata to be applied to the HTML element. Defaults to { 'data-render': 'ssr' } |