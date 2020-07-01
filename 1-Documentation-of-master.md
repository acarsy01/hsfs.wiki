## Classes

<dl>
<dt><a href="#HSFSConstructor">HSFSConstructor</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#hsfs">hsfs(url)</a> ⇒ <code><a href="#HSFSConstructor">HSFSConstructor</a></code></dt>
<dd><p>HSFS function</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#HSFSMethods">HSFSMethods</a> : <code>&quot;GET&quot;</code> | <code>&quot;POST&quot;</code> | <code>&quot;PUT&quot;</code> | <code>&quot;PATCH&quot;</code> | <code>&quot;DELETE&quot;</code> | <code>&quot;HEAD&quot;</code></dt>
<dd></dd>
<dt><a href="#HSFSHeaders">HSFSHeaders</a> : <code>&quot;Authorization&quot;</code> | <code>&quot;Content-Type&quot;</code> | <code>&quot;Content-Length&quot;</code> | <code>&quot;Accept&quot;</code> | <code>&quot;User-Agent&quot;</code></dt>
<dd></dd>
<dt><a href="#HSFSResponse">HSFSResponse</a> : <code>Object</code></dt>
<dd></dd>
</dl>

<a name="HSFSConstructor"></a>

## HSFSConstructor
**Kind**: global class

* [HSFSConstructor](#HSFSConstructor)
    * [new HSFSConstructor(url)](#new_HSFSConstructor_new)
    * [.url](#HSFSConstructor+url) : <code>string</code>
    * [.method](#HSFSConstructor+method) : [<code>HSFSMethods</code>](#HSFSMethods)
    * [.data](#HSFSConstructor+data) : <code>ArrayBuffer</code> \| <code>Buffer</code> \| <code>String</code>
    * [.headers](#HSFSConstructor+headers) : <code>Object.&lt;HSFSHeaders, any&gt;</code>
    * [.adapter](#HSFSConstructor+adapter) : <code>any</code>
    * [.setMethod(method)](#HSFSConstructor+setMethod) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
    * [.setAdapter(adapter)](#HSFSConstructor+setAdapter) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
    * [.setData(data)](#HSFSConstructor+setData) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
    * [.addHeader(headerName, headerValue)](#HSFSConstructor+addHeader) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
    * [.addHeaders(...args)](#HSFSConstructor+addHeaders) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
    * [.finalize()](#HSFSConstructor+finalize) ⇒ [<code>Promise.&lt;HSFSResponse&gt;</code>](#HSFSResponse)

<a name="new_HSFSConstructor_new"></a>

### new HSFSConstructor(url)
HSFS constructor


| Param | Type |
| --- | --- |
| url | <code>string</code> |

<a name="HSFSConstructor+url"></a>

### hsfsConstructor.url : <code>string</code>
URL for HSFS request

**Kind**: instance property of [<code>HSFSConstructor</code>](#HSFSConstructor)
<a name="HSFSConstructor+method"></a>

### hsfsConstructor.method : [<code>HSFSMethods</code>](#HSFSMethods)
HSFS method for HSFS request

**Kind**: instance property of [<code>HSFSConstructor</code>](#HSFSConstructor)
<a name="HSFSConstructor+data"></a>

### hsfsConstructor.data : <code>ArrayBuffer</code> \| <code>Buffer</code> \| <code>String</code>
Data to send with HSFS request

**Kind**: instance property of [<code>HSFSConstructor</code>](#HSFSConstructor)
<a name="HSFSConstructor+headers"></a>

### hsfsConstructor.headers : <code>Object.&lt;HSFSHeaders, any&gt;</code>
HSFS headers to send with HSFS request

**Kind**: instance property of [<code>HSFSConstructor</code>](#HSFSConstructor)
<a name="HSFSConstructor+adapter"></a>

### hsfsConstructor.adapter : <code>any</code>
HSFS adapter

**Kind**: instance property of [<code>HSFSConstructor</code>](#HSFSConstructor)
<a name="HSFSConstructor+setMethod"></a>

### hsfsConstructor.setMethod(method) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
Sets method for HSFS request

**Kind**: instance method of [<code>HSFSConstructor</code>](#HSFSConstructor)

| Param | Type |
| --- | --- |
| method | [<code>HSFSMethods</code>](#HSFSMethods) |

<a name="HSFSConstructor+setAdapter"></a>

### hsfsConstructor.setAdapter(adapter) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
Sets adapter for HSFS request

**Kind**: instance method of [<code>HSFSConstructor</code>](#HSFSConstructor)

| Param | Type |
| --- | --- |
| adapter | <code>any</code> |

<a name="HSFSConstructor+setData"></a>

### hsfsConstructor.setData(data) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
Sets data to send URL with HSFS request

**Kind**: instance method of [<code>HSFSConstructor</code>](#HSFSConstructor)

| Param | Type |
| --- | --- |
| data | <code>any</code> |

<a name="HSFSConstructor+addHeader"></a>

### hsfsConstructor.addHeader(headerName, headerValue) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
Adds a header

**Kind**: instance method of [<code>HSFSConstructor</code>](#HSFSConstructor)

| Param | Type |
| --- | --- |
| headerName | [<code>HSFSHeaders</code>](#HSFSHeaders) |
| headerValue | <code>any</code> |

<a name="HSFSConstructor+addHeaders"></a>

### hsfsConstructor.addHeaders(...args) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
Adds headers in one function

**Kind**: instance method of [<code>HSFSConstructor</code>](#HSFSConstructor)

| Param | Type |
| --- | --- |
| ...args | <code>Object.&lt;HSFSHeaders, any&gt;</code> \| <code>string</code> |

<a name="HSFSConstructor+finalize"></a>

### hsfsConstructor.finalize() ⇒ [<code>Promise.&lt;HSFSResponse&gt;</code>](#HSFSResponse)
Finalizes HSFS request

**Kind**: instance method of [<code>HSFSConstructor</code>](#HSFSConstructor)
<a name="hsfs"></a>

## hsfs(url) ⇒ [<code>HSFSConstructor</code>](#HSFSConstructor)
HSFS function

**Kind**: global function

| Param | Type |
| --- | --- |
| url | <code>string</code> |

<a name="hsfs.version"></a>

### hsfs.version : <code>String</code>
HSFS version

**Kind**: static property of [<code>hsfs</code>](#hsfs)
<a name="HSFSMethods"></a>

## HSFSMethods : <code>&quot;GET&quot;</code> \| <code>&quot;POST&quot;</code> \| <code>&quot;PUT&quot;</code> \| <code>&quot;PATCH&quot;</code> \| <code>&quot;DELETE&quot;</code> \| <code>&quot;HEAD&quot;</code>
**Kind**: global typedef
<a name="HSFSHeaders"></a>

## HSFSHeaders : <code>&quot;Authorization&quot;</code> \| <code>&quot;Content-Type&quot;</code> \| <code>&quot;Content-Length&quot;</code> \| <code>&quot;Accept&quot;</code> \| <code>&quot;User-Agent&quot;</code>
**Kind**: global typedef
<a name="HSFSResponse"></a>

## HSFSResponse : <code>Object</code>
**Kind**: global typedef
**Properties**

| Name | Type |
| --- | --- |
| body | <code>string</code> |