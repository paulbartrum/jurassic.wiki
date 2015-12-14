A number of functions are either non-standard or were officially deprecated by the Ecma standardization group.  These functions are supported for compatibility reasons but they should not be used in new code.  Support for these functions may be removed at a future date.

The following functions are deprecated:
* Date.prototype.getYear (use [getFullYear](http://msdn.microsoft.com/en-us/library/29y2w2x3) instead)
* Date.prototype.setYear (use [setFullYear](http://msdn.microsoft.com/en-us/library/y367b7x8) instead)
* Date.prototype.toGMTString (use [toUTCString](http://msdn.microsoft.com/en-us/library/7ew14035) instead)
* Date.prototype.escape (use [encodeURI](http://msdn.microsoft.com/en-us/library/xh9be5xc) or [encodeURIComponent](http://msdn.microsoft.com/en-us/library/aeh9cef7) instead)
* Date.prototype.unescape (use [decodeURI](http://msdn.microsoft.com/en-us/library/ht8a077w) or [decodeURIComponent](http://msdn.microsoft.com/en-us/library/91b80x6x) instead)
* RegExp.prototype.compile (do not use)
* String.prototype.substr (use [slice](http://msdn.microsoft.com/en-us/library/6w1bzf9f) or [substring](http://msdn.microsoft.com/en-us/library/3cz15ahb) instead)

The following functions are non-standard:
* String.prototype.trimLeft
* String.prototype.trimRight
* String.prototype.anchor
* String.prototype.big
* String.prototype.blink
* String.prototype.bold
* String.prototype.fixed
* String.prototype.fontcolor
* String.prototype.fontsize
* String.prototype.italics
* String.prototype.link
* String.prototype.quote (new in v2)
* String.prototype.small
* String.prototype.strike
* String.prototype.sub
* String.prototype.sup

The following properties are non-standard:
* Function.prototype.name
* Function.prototype.displayName
* RegExp.$1 - RegExp.$9 (new in v2.1)
* RegExp.input, RegExp.$_ (new in v2.1)
* RegExp.lastMatch (new in v2.1)
* RegExp.lastParen (new in v2.1)
* RegExp.leftContext (new in v2.1)
* RegExp.rightContext (new in v2.1)