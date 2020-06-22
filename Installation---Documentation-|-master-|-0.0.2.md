# Installation

Firstly, you must install module.
```
npm i hsfs
```

# Example codes

In javascript,
```js
const { hsfs } = require("hsfs");

(async () => {
  console.log(await hsfs("https://yandex.com.tr", {
    "method": "GET"
  })); // HSFS response

  hsfs("https://yandex.com.tr", (error, response) => {
    console.log(response); // HSFS response
  });

  console.log(hsfs.version); // HSFS version
})();
```

In Typescript,
```js
import { hsfs } from "hsfs";

(async () => {
  console.log(await hsfs("https://yandex.com.tr", {
    "method": "GET"
  })); // HSFS response

  hsfs("https://yandex.com.tr", (error, response) => {
    console.log(response); // HSFS response
  });

  console.log(hsfs.version); // HSFS version
})();
```

# Documentation
## Methods
### hsfs(url, arg1, arg2): [Error](https://nodejs.org/api/errors.html#errors_class_error) | [HSFSResponse](#HSFSResponse)

| parameter | type                                                                                              |
|:---------:|:-------------------------------------------------------------------------------------------------:|
| url       | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) |
| arg1      | [Options](#Options) \| [CallbackFunction](#CallbackFunction)                                      |
| arg2      | [CallbackFunction](#CallbackFunction)                                                             |

## Types
### Options implements [RequestOptions](https://nodejs.org/api/http.html#http_http_request_url_options_callback) ([source](https://github.com/acarsy01/hsfs/blob/master/src/interfaces/Options.ts))
| parameter | type | description                |
|:---------:|:----:|:--------------------------:|
| data      | any  | Data to be sent on request |

### HSFSResponse implements [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) ([source](https://github.com/acarsy01/hsfs/blob/master/src/interfaces/HSFSResponse.ts))
| parameter | type                                                                                              | description           |
|:---------:|:-------------------------------------------------------------------------------------------------:|:---------------------:|
| body      | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | HTTP response body    |
| headers   | [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | HTTP response headers |

### CallbackFunction implements [Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)
| parameter | type                                                           |
|:---------:|:--------------------------------------------------------------:|
| error     | [Error](https://nodejs.org/api/errors.html#errors_class_error) |
| response  | [HSFSResponse](#HSFSResponse)                                  |