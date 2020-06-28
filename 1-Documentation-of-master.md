## Classes

<dl>
<dt><a href="#HSFS">HSFS</a></dt>
<dd><p>HSFS constructor</p>      
</dd>
</dl>

## Functions

<dl>
<dt><a href="#Sets method for HSFS request">Sets method for HSFS request(method)</a> ⇒ <code><a href="#HSFS">HSFS</a></code></dt>
<dd></dd>
<dt><a href="#Sets adapter for HSFS request">Sets adapter for HSFS request(adapter)</a> ⇒ <code><a href="#HSFS">HSFS</a></code></dt>
<dd></dd>
<dt><a href="#Sets data to send URL with HSFS request">Sets data to send URL with HSFS request(data)</a> ⇒ <code><a href="#HSFS">HSFS</a></code></dt>
<dd></dd>
<dt><a href="#Adds a header">Adds a header(headerName, headerValue)</a> ⇒ <code><a href="#HSFS">HSFS</a></code></dt>
<dd></dd>
<dt><a href="#Adds headers in one function">Adds headers in one function(...args)</a> ⇒ <code><a href="#HSFS">HSFS</a></code></dt>
<dd></dd>
<dt><a href="#Finalizes HSFS request">Finalizes HSFS request()</a> ⇒ <code><a href="#HSFSResponse">HSFSResponse</a></code></dt>
<dd></dd>
<dt><a href="#HSFS function">HSFS function(url)</a> ⇒ <code><a href="#HSFS">HSFS</a></code></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#HSFSMethods">HSFSMethods</a> : <code>&quot;GET&quot;</code> | <code>&quot;POST&quot;</code> | <code>&quot;PUT&quot;</code> | <code>&quot;PATCH&quot;</code></dt>
<dd></dd>
<dt><a href="#HSFSHeaders">HSFSHeaders</a> : <code>&quot;Authorization&quot;</code> | <code>&quot;Content-Type&quot;</code></dt>
<dd></dd>
<dt><a href="#HSFSResponse">HSFSResponse</a> : <code>Object</code></dt>
<dd></dd>
</dl>

<a name="HSFS"></a>

## HSFS
HSFS constructor

**Kind**: global class

* [HSFS](#HSFS)
    * [new HSFS(url)](#new_HSFS_new)
    * [.url](#HSFS+url) : <code>string</code>
    * [.method](#HSFS+method) : [<code>HSFSMethods</code>](#HSFSMethods)
    * [.data](#HSFS+data) : <code>any</code>
    * [.headers](#HSFS+headers) : <code>Object.&lt;HSFSHeaders, any&gt;</code>
    * [.adapter](#HSFS+adapter) : <code>any</code>

<a name="new_HSFS_new"></a>

### new HSFS(url)

| Param | Type |
| --- | --- |
| url | <code>string</code> |

<a name="HSFS+url"></a>

### hsfS.url : <code>string</code>
URL for HSFS request

**Kind**: instance property of [<code>HSFS</code>](#HSFS)
<a name="HSFS+method"></a>

### hsfS.method : [<code>HSFSMethods</code>](#HSFSMethods)
HSFS method for HSFS request

**Kind**: instance property of [<code>HSFS</code>](#HSFS)
<a name="HSFS+data"></a>

### hsfS.data : <code>any</code>
Data to send with HSFS request

**Kind**: instance property of [<code>HSFS</code>](#HSFS)
<a name="HSFS+headers"></a>

### hsfS.headers : <code>Object.&lt;HSFSHeaders, any&gt;</code>
HSFS headers to send with HSFS request

**Kind**: instance property of [<code>HSFS</code>](#HSFS)
<a name="HSFS+adapter"></a>

### hsfS.adapter : <code>any</code>
HSFS adapter

**Kind**: instance property of [<code>HSFS</code>](#HSFS)
<a name="Sets method for HSFS request"></a>

## Sets method for HSFS request(method) ⇒ [<code>HSFS</code>](#HSFS)
**Kind**: global function

| Param | Type |
| --- | --- |
| method | [<code>HSFSMethods</code>](#HSFSMethods) |

<a name="Sets adapter for HSFS request"></a>

## Sets adapter for HSFS request(adapter) ⇒ [<code>HSFS</code>](#HSFS)
**Kind**: global function

| Param | Type |
| --- | --- |
| adapter | <code>any</code> |

<a name="Sets data to send URL with HSFS request"></a>

## Sets data to send URL with HSFS request(data) ⇒ [<code>HSFS</code>](#HSFS)
**Kind**: global function

| Param | Type |
| --- | --- |
| data | <code>any</code> |

<a name="Adds a header"></a>

## Adds a header(headerName, headerValue) ⇒ [<code>HSFS</code>](#HSFS)
**Kind**: global function

| Param | Type |
| --- | --- |
| headerName | [<code>HSFSHeaders</code>](#HSFSHeaders) |
| headerValue | <code>any</code> |

<a name="Adds headers in one function"></a>

## Adds headers in one function(...args) ⇒ [<code>HSFS</code>](#HSFS)
**Kind**: global function

| Param | Type |
| --- | --- |
| ...args | <code>Object.&lt;HSFSHeaders, any&gt;</code> \| <code>string</code> |

<a name="Finalizes HSFS request"></a>

## Finalizes HSFS request() ⇒ [<code>HSFSResponse</code>](#HSFSResponse)
**Kind**: global function
<a name="HSFS function"></a>

## HSFS function(url) ⇒ [<code>HSFS</code>](#HSFS)
**Kind**: global function

| Param | Type |
| --- | --- |
| url | <code>string</code> |

<a name="HSFSMethods"></a>

## HSFSMethods : <code>&quot;GET&quot;</code> \| <code>&quot;POST&quot;</code> \| <code>&quot;PUT&quot;</code> \| <code>&quot;PATCH&quot;</code>
**Kind**: global typedef
<a name="HSFSHeaders"></a>

## HSFSHeaders : <code>&quot;Authorization&quot;</code> \| <code>&quot;Content-Type&quot;</code>
**Kind**: global typedef
<a name="HSFSResponse"></a>

## HSFSResponse : <code>Object</code>
**Kind**: global typedef
**Properties**

| Name | Type |
| --- | --- |
| body | <code>string</code> |