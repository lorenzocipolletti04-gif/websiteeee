<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="nl" lang="nl" class="  webp webp-alpha webp-animation webp-lossless"><head itemscope="" itemtype="http://schema.org/WebSite">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<link rel="preconnect" href="https://fonts.gstatic.com">
	<link rel="stylesheet" as="style" onload="this.onload=null;this.rel='stylesheet'" href="https://www.lakopmaat.nl/Global/Files/Fonts/Google/Lato/Lato.css">
	<!--
  (c) CCV Shop - www.ccvshop.nl
  Generated: 06-03-2026 @ 13:56:15
  Theme: Oliver
  Node: web26
-->

<meta http-equiv="Content-Type" content="text/html; charset=UTF-8"><meta http-equiv="X-UA-Compatible" content="IE=edge"><meta name="viewport" content="width=device-width, initial-scale=1"><meta name="csrf-token" content="47435f6df08dac9ca6de3014fdce4f3fe2e78dff94fe37092537a003f7a6a126"><link rel="canonical" href="https://www.lakopmaat.nl/nl/"><title itemprop="name">Lakopmaat</title><link rel="shortcut icon" href="https://www.lakopmaat.nl/Files/10/399000/399149/FavIcon/96P91u61n1G688145u5r385t7X2T4uUU.ico" type="image/x-icon"><script type="text/javascript">var Logger=function(){var n=null,o={enable:function(){null!=n&&(window.console.debug=n)},disable:function(){n=console.debug,window.console.debug=function(){}}};return o}();Logger.disable();</script><!-- Framework js and css --><!-- LoadInlineJS: Plugins/Cookie/Cookie.js -->
<script>/** Node: web26 Source file: Plugins/Cookie/Cookie.js */

const Cookiepolice={preferences:[],type:{functional:'functional',statistic:'statistic',marketing:'marketing',},getPreferences:function(){return this.preferences},isAllowed:function(type){return this.getPreferences().includes(type)},init:function(preferences,whitelist){if(typeof document==='undefined'){return}
this.preferences=preferences;console.debug('👮 Cookiepolice init  ');console.debug('Cookie preferences: '+preferences);let cookieDesc=Object.getOwnPropertyDescriptor(Document.prototype,'cookie')||Object.getOwnPropertyDescriptor(HTMLDocument.prototype,'cookie')||Object.getOwnPropertyDescriptor(Document,'cookie');if(cookieDesc&&cookieDesc.configurable){Object.defineProperty(document,'cookie',{configurable:!0,get:function(){return cookieDesc.get.call(document)},set:function(val){try{const arguments=val?val.split(';'):[];let stringifiedAttributes='';let type=Cookiepolice.type.marketing;let expires=today=new Date();let name='';for(let i=0;i<arguments.length;i++){const parts=arguments[i].split('=');if(i==0){name=parts[0].trim()}
if(parts[0].trim()==='expires'){expires=new Date(parts[1])}
if(parts[0].trim()==='type'){type=parts[1]}else if(parts[0].trim()!=''){let value='';if(typeof parts[1]!=='undefined'){value=parts[1]}
stringifiedAttributes+=parts[0].trim()+'='+value+'; '}}
if(whitelist.includes(name)||preferences.includes(type)||expires.setHours(0,0,0,0)<today.setHours(0,0,0,0)){console.debug('Cookie allowed  :'+stringifiedAttributes);cookieDesc.set.call(document,val);return}
console.debug('Cookie blocked : '+type+' : '+stringifiedAttributes)}catch(e){console.debug(e)}}})}}};const Cookie={set:function(name,value,attributes){if(typeof document==='undefined'){return}
try{if(typeof attributes.expires==='number'){attributes.expires=new Date(Date.now()+attributes.expires*864e5)}
if(attributes.expires){attributes.expires=attributes.expires.toUTCString()}
name=encodeURIComponent(name).replace(/%(2[346B]|5E|60|7C)/g,decodeURIComponent).replace(/[()]/g,escape);value=encodeURIComponent(value).replace(/%(2[346BF]|3[AC-F]|40|5[BDE]|60|7[BCD])/g,decodeURIComponent)}catch(e){return''}
let stringifiedAttributes='';for(let attributeName in attributes){if(!attributes[attributeName]){continue}
stringifiedAttributes+='; '+attributeName;if(attributes[attributeName]===!0){continue}
stringifiedAttributes+='='+attributes[attributeName].split(';')[0]}
return(document.cookie=name+'='+value+stringifiedAttributes)},remove:function(name){this.set(name,'',{expires:-1})},get:function(name){if(typeof document==='undefined'||(arguments.length&&!name)){return}
const cookies=document.cookie?document.cookie.split('; '):[];const jar={};for(let i=0;i<cookies.length;i++){const parts=cookies[i].split('=');let value=parts.slice(1).join('=');try{const found=decodeURIComponent(parts[0]);if(value[0]==='"'){value=value.slice(1,-1)}
jar[found]=value.replace(/(%[\dA-F]{2})+/gi,decodeURIComponent);if(name===found){break}}catch(e){}}
return name?jar[name]:jar},}</script><!-- LoadInlineJS: /Plugins/jQuery/js/jquery-3.0.0.min.js -->
<script>/*! jQuery v3.0.0 | (c) jQuery Foundation | jquery.org/license */
!function(a,b){"use strict";"object"==typeof module&&"object"==typeof module.exports?module.exports=a.document?b(a,!0):function(a){if(!a.document)throw new Error("jQuery requires a window with a document");return b(a)}:b(a)}("undefined"!=typeof window?window:this,function(a,b){"use strict";var c=[],d=a.document,e=Object.getPrototypeOf,f=c.slice,g=c.concat,h=c.push,i=c.indexOf,j={},k=j.toString,l=j.hasOwnProperty,m=l.toString,n=m.call(Object),o={};function p(a,b){b=b||d;var c=b.createElement("script");c.text=a,b.head.appendChild(c).parentNode.removeChild(c)}var q="3.0.0",r=function(a,b){return new r.fn.init(a,b)},s=/^[\s\uFEFF\xA0]+|[\s\uFEFF\xA0]+$/g,t=/^-ms-/,u=/-([a-z])/g,v=function(a,b){return b.toUpperCase()};r.fn=r.prototype={jquery:q,constructor:r,length:0,toArray:function(){return f.call(this)},get:function(a){return null!=a?0>a?this[a+this.length]:this[a]:f.call(this)},pushStack:function(a){var b=r.merge(this.constructor(),a);return b.prevObject=this,b},each:function(a){return r.each(this,a)},map:function(a){return this.pushStack(r.map(this,function(b,c){return a.call(b,c,b)}))},slice:function(){return this.pushStack(f.apply(this,arguments))},first:function(){return this.eq(0)},last:function(){return this.eq(-1)},eq:function(a){var b=this.length,c=+a+(0>a?b:0);return this.pushStack(c>=0&&b>c?[this[c]]:[])},end:function(){return this.prevObject||this.constructor()},push:h,sort:c.sort,splice:c.splice},r.extend=r.fn.extend=function(){var a,b,c,d,e,f,g=arguments[0]||{},h=1,i=arguments.length,j=!1;for("boolean"==typeof g&&(j=g,g=arguments[h]||{},h++),"object"==typeof g||r.isFunction(g)||(g={}),h===i&&(g=this,h--);i>h;h++)if(null!=(a=arguments[h]))for(b in a)c=g[b],d=a[b],g!==d&&(j&&d&&(r.isPlainObject(d)||(e=r.isArray(d)))?(e?(e=!1,f=c&&r.isArray(c)?c:[]):f=c&&r.isPlainObject(c)?c:{},g[b]=r.extend(j,f,d)):void 0!==d&&(g[b]=d));return g},r.extend({expando:"jQuery"+(q+Math.random()).replace(/\D/g,""),isReady:!0,error:function(a){throw new Error(a)},noop:function(){},isFunction:function(a){return"function"===r.type(a)},isArray:Array.isArray,isWindow:function(a){return null!=a&&a===a.window},isNumeric:function(a){var b=r.type(a);return("number"===b||"string"===b)&&!isNaN(a-parseFloat(a))},isPlainObject:function(a){var b,c;return a&&"[object Object]"===k.call(a)?(b=e(a))?(c=l.call(b,"constructor")&&b.constructor,"function"==typeof c&&m.call(c)===n):!0:!1},isEmptyObject:function(a){var b;for(b in a)return!1;return!0},type:function(a){return null==a?a+"":"object"==typeof a||"function"==typeof a?j[k.call(a)]||"object":typeof a},globalEval:function(a){p(a)},camelCase:function(a){return a.replace(t,"ms-").replace(u,v)},nodeName:function(a,b){return a.nodeName&&a.nodeName.toLowerCase()===b.toLowerCase()},each:function(a,b){var c,d=0;if(w(a)){for(c=a.length;c>d;d++)if(b.call(a[d],d,a[d])===!1)break}else for(d in a)if(b.call(a[d],d,a[d])===!1)break;return a},trim:function(a){return null==a?"":(a+"").replace(s,"")},makeArray:function(a,b){var c=b||[];return null!=a&&(w(Object(a))?r.merge(c,"string"==typeof a?[a]:a):h.call(c,a)),c},inArray:function(a,b,c){return null==b?-1:i.call(b,a,c)},merge:function(a,b){for(var c=+b.length,d=0,e=a.length;c>d;d++)a[e++]=b[d];return a.length=e,a},grep:function(a,b,c){for(var d,e=[],f=0,g=a.length,h=!c;g>f;f++)d=!b(a[f],f),d!==h&&e.push(a[f]);return e},map:function(a,b,c){var d,e,f=0,h=[];if(w(a))for(d=a.length;d>f;f++)e=b(a[f],f,c),null!=e&&h.push(e);else for(f in a)e=b(a[f],f,c),null!=e&&h.push(e);return g.apply([],h)},guid:1,proxy:function(a,b){var c,d,e;return"string"==typeof b&&(c=a[b],b=a,a=c),r.isFunction(a)?(d=f.call(arguments,2),e=function(){return a.apply(b||this,d.concat(f.call(arguments)))},e.guid=a.guid=a.guid||r.guid++,e):void 0},now:Date.now,support:o}),"function"==typeof Symbol&&(r.fn[Symbol.iterator]=c[Symbol.iterator]),r.each("Boolean Number String Function Array Date RegExp Object Error Symbol".split(" "),function(a,b){j["[object "+b+"]"]=b.toLowerCase()});function w(a){var b=!!a&&"length"in a&&a.length,c=r.type(a);return"function"===c||r.isWindow(a)?!1:"array"===c||0===b||"number"==typeof b&&b>0&&b-1 in a}var x=function(a){var b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u="sizzle"+1*new Date,v=a.document,w=0,x=0,y=ha(),z=ha(),A=ha(),B=function(a,b){return a===b&&(l=!0),0},C={}.hasOwnProperty,D=[],E=D.pop,F=D.push,G=D.push,H=D.slice,I=function(a,b){for(var c=0,d=a.length;d>c;c++)if(a[c]===b)return c;return-1},J="checked|selected|async|autofocus|autoplay|controls|defer|disabled|hidden|ismap|loop|multiple|open|readonly|required|scoped",K="[\\x20\\t\\r\\n\\f]",L="(?:\\\\.|[\\w-]|[^\x00-\\xa0])+",M="\\["+K+"*("+L+")(?:"+K+"*([*^$|!~]?=)"+K+"*(?:'((?:\\\\.|[^\\\\'])*)'|\"((?:\\\\.|[^\\\\\"])*)\"|("+L+"))|)"+K+"*\\]",N=":("+L+")(?:\\((('((?:\\\\.|[^\\\\'])*)'|\"((?:\\\\.|[^\\\\\"])*)\")|((?:\\\\.|[^\\\\()[\\]]|"+M+")*)|.*)\\)|)",O=new RegExp(K+"+","g"),P=new RegExp("^"+K+"+|((?:^|[^\\\\])(?:\\\\.)*)"+K+"+$","g"),Q=new RegExp("^"+K+"*,"+K+"*"),R=new RegExp("^"+K+"*([>+~]|"+K+")"+K+"*"),S=new RegExp("="+K+"*([^\\]'\"]*?)"+K+"*\\]","g"),T=new RegExp(N),U=new RegExp("^"+L+"$"),V={ID:new RegExp("^#("+L+")"),CLASS:new RegExp("^\\.("+L+")"),TAG:new RegExp("^("+L+"|[*])"),ATTR:new RegExp("^"+M),PSEUDO:new RegExp("^"+N),CHILD:new RegExp("^:(only|first|last|nth|nth-last)-(child|of-type)(?:\\("+K+"*(even|odd|(([+-]|)(\\d*)n|)"+K+"*(?:([+-]|)"+K+"*(\\d+)|))"+K+"*\\)|)","i"),bool:new RegExp("^(?:"+J+")$","i"),needsContext:new RegExp("^"+K+"*[>+~]|:(even|odd|eq|gt|lt|nth|first|last)(?:\\("+K+"*((?:-\\d)?\\d*)"+K+"*\\)|)(?=[^-]|$)","i")},W=/^(?:input|select|textarea|button)$/i,X=/^h\d$/i,Y=/^[^{]+\{\s*\[native \w/,Z=/^(?:#([\w-]+)|(\w+)|\.([\w-]+))$/,$=/[+~]/,_=new RegExp("\\\\([\\da-f]{1,6}"+K+"?|("+K+")|.)","ig"),aa=function(a,b,c){var d="0x"+b-65536;return d!==d||c?b:0>d?String.fromCharCode(d+65536):String.fromCharCode(d>>10|55296,1023&d|56320)},ba=/([\0-\x1f\x7f]|^-?\d)|^-$|[^\x80-\uFFFF\w-]/g,ca=function(a,b){return b?"\x00"===a?"\ufffd":a.slice(0,-1)+"\\"+a.charCodeAt(a.length-1).toString(16)+" ":"\\"+a},da=function(){m()},ea=ta(function(a){return a.disabled===!0},{dir:"parentNode",next:"legend"});try{G.apply(D=H.call(v.childNodes),v.childNodes),D[v.childNodes.length].nodeType}catch(fa){G={apply:D.length?function(a,b){F.apply(a,H.call(b))}:function(a,b){var c=a.length,d=0;while(a[c++]=b[d++]);a.length=c-1}}}function ga(a,b,d,e){var f,h,j,k,l,o,r,s=b&&b.ownerDocument,w=b?b.nodeType:9;if(d=d||[],"string"!=typeof a||!a||1!==w&&9!==w&&11!==w)return d;if(!e&&((b?b.ownerDocument||b:v)!==n&&m(b),b=b||n,p)){if(11!==w&&(l=Z.exec(a)))if(f=l[1]){if(9===w){if(!(j=b.getElementById(f)))return d;if(j.id===f)return d.push(j),d}else if(s&&(j=s.getElementById(f))&&t(b,j)&&j.id===f)return d.push(j),d}else{if(l[2])return G.apply(d,b.getElementsByTagName(a)),d;if((f=l[3])&&c.getElementsByClassName&&b.getElementsByClassName)return G.apply(d,b.getElementsByClassName(f)),d}if(c.qsa&&!A[a+" "]&&(!q||!q.test(a))){if(1!==w)s=b,r=a;else if("object"!==b.nodeName.toLowerCase()){(k=b.getAttribute("id"))?k=k.replace(ba,ca):b.setAttribute("id",k=u),o=g(a),h=o.length;while(h--)o[h]="#"+k+" "+sa(o[h]);r=o.join(","),s=$.test(a)&&qa(b.parentNode)||b}if(r)try{return G.apply(d,s.querySelectorAll(r)),d}catch(x){}finally{k===u&&b.removeAttribute("id")}}}return i(a.replace(P,"$1"),b,d,e)}function ha(){var a=[];function b(c,e){return a.push(c+" ")>d.cacheLength&&delete b[a.shift()],b[c+" "]=e}return b}function ia(a){return a[u]=!0,a}function ja(a){var b=n.createElement("fieldset");try{return!!a(b)}catch(c){return!1}finally{b.parentNode&&b.parentNode.removeChild(b),b=null}}function ka(a,b){var c=a.split("|"),e=c.length;while(e--)d.attrHandle[c[e]]=b}function la(a,b){var c=b&&a,d=c&&1===a.nodeType&&1===b.nodeType&&a.sourceIndex-b.sourceIndex;if(d)return d;if(c)while(c=c.nextSibling)if(c===b)return-1;return a?1:-1}function ma(a){return function(b){var c=b.nodeName.toLowerCase();return"input"===c&&b.type===a}}function na(a){return function(b){var c=b.nodeName.toLowerCase();return("input"===c||"button"===c)&&b.type===a}}function oa(a){return function(b){return"label"in b&&b.disabled===a||"form"in b&&b.disabled===a||"form"in b&&b.disabled===!1&&(b.isDisabled===a||b.isDisabled!==!a&&("label"in b||!ea(b))!==a)}}function pa(a){return ia(function(b){return b=+b,ia(function(c,d){var e,f=a([],c.length,b),g=f.length;while(g--)c[e=f[g]]&&(c[e]=!(d[e]=c[e]))})})}function qa(a){return a&&"undefined"!=typeof a.getElementsByTagName&&a}c=ga.support={},f=ga.isXML=function(a){var b=a&&(a.ownerDocument||a).documentElement;return b?"HTML"!==b.nodeName:!1},m=ga.setDocument=function(a){var b,e,g=a?a.ownerDocument||a:v;return g!==n&&9===g.nodeType&&g.documentElement?(n=g,o=n.documentElement,p=!f(n),v!==n&&(e=n.defaultView)&&e.top!==e&&(e.addEventListener?e.addEventListener("unload",da,!1):e.attachEvent&&e.attachEvent("onunload",da)),c.attributes=ja(function(a){return a.className="i",!a.getAttribute("className")}),c.getElementsByTagName=ja(function(a){return a.appendChild(n.createComment("")),!a.getElementsByTagName("*").length}),c.getElementsByClassName=Y.test(n.getElementsByClassName),c.getById=ja(function(a){return o.appendChild(a).id=u,!n.getElementsByName||!n.getElementsByName(u).length}),c.getById?(d.find.ID=function(a,b){if("undefined"!=typeof b.getElementById&&p){var c=b.getElementById(a);return c?[c]:[]}},d.filter.ID=function(a){var b=a.replace(_,aa);return function(a){return a.getAttribute("id")===b}}):(delete d.find.ID,d.filter.ID=function(a){var b=a.replace(_,aa);return function(a){var c="undefined"!=typeof a.getAttributeNode&&a.getAttributeNode("id");return c&&c.value===b}}),d.find.TAG=c.getElementsByTagName?function(a,b){return"undefined"!=typeof b.getElementsByTagName?b.getElementsByTagName(a):c.qsa?b.querySelectorAll(a):void 0}:function(a,b){var c,d=[],e=0,f=b.getElementsByTagName(a);if("*"===a){while(c=f[e++])1===c.nodeType&&d.push(c);return d}return f},d.find.CLASS=c.getElementsByClassName&&function(a,b){return"undefined"!=typeof b.getElementsByClassName&&p?b.getElementsByClassName(a):void 0},r=[],q=[],(c.qsa=Y.test(n.querySelectorAll))&&(ja(function(a){o.appendChild(a).innerHTML="<a id='"+u+"'></a><select id='"+u+"-\r\\' msallowcapture=''><option selected=''></option></select>",a.querySelectorAll("[msallowcapture^='']").length&&q.push("[*^$]="+K+"*(?:''|\"\")"),a.querySelectorAll("[selected]").length||q.push("\\["+K+"*(?:value|"+J+")"),a.querySelectorAll("[id~="+u+"-]").length||q.push("~="),a.querySelectorAll(":checked").length||q.push(":checked"),a.querySelectorAll("a#"+u+"+*").length||q.push(".#.+[+~]")}),ja(function(a){a.innerHTML="<a href='' disabled='disabled'></a><select disabled='disabled'><option/></select>";var b=n.createElement("input");b.setAttribute("type","hidden"),a.appendChild(b).setAttribute("name","D"),a.querySelectorAll("[name=d]").length&&q.push("name"+K+"*[*^$|!~]?="),2!==a.querySelectorAll(":enabled").length&&q.push(":enabled",":disabled"),o.appendChild(a).disabled=!0,2!==a.querySelectorAll(":disabled").length&&q.push(":enabled",":disabled"),a.querySelectorAll("*,:x"),q.push(",.*:")})),(c.matchesSelector=Y.test(s=o.matches||o.webkitMatchesSelector||o.mozMatchesSelector||o.oMatchesSelector||o.msMatchesSelector))&&ja(function(a){c.disconnectedMatch=s.call(a,"*"),s.call(a,"[s!='']:x"),r.push("!=",N)}),q=q.length&&new RegExp(q.join("|")),r=r.length&&new RegExp(r.join("|")),b=Y.test(o.compareDocumentPosition),t=b||Y.test(o.contains)?function(a,b){var c=9===a.nodeType?a.documentElement:a,d=b&&b.parentNode;return a===d||!(!d||1!==d.nodeType||!(c.contains?c.contains(d):a.compareDocumentPosition&&16&a.compareDocumentPosition(d)))}:function(a,b){if(b)while(b=b.parentNode)if(b===a)return!0;return!1},B=b?function(a,b){if(a===b)return l=!0,0;var d=!a.compareDocumentPosition-!b.compareDocumentPosition;return d?d:(d=(a.ownerDocument||a)===(b.ownerDocument||b)?a.compareDocumentPosition(b):1,1&d||!c.sortDetached&&b.compareDocumentPosition(a)===d?a===n||a.ownerDocument===v&&t(v,a)?-1:b===n||b.ownerDocument===v&&t(v,b)?1:k?I(k,a)-I(k,b):0:4&d?-1:1)}:function(a,b){if(a===b)return l=!0,0;var c,d=0,e=a.parentNode,f=b.parentNode,g=[a],h=[b];if(!e||!f)return a===n?-1:b===n?1:e?-1:f?1:k?I(k,a)-I(k,b):0;if(e===f)return la(a,b);c=a;while(c=c.parentNode)g.unshift(c);c=b;while(c=c.parentNode)h.unshift(c);while(g[d]===h[d])d++;return d?la(g[d],h[d]):g[d]===v?-1:h[d]===v?1:0},n):n},ga.matches=function(a,b){return ga(a,null,null,b)},ga.matchesSelector=function(a,b){if((a.ownerDocument||a)!==n&&m(a),b=b.replace(S,"='$1']"),c.matchesSelector&&p&&!A[b+" "]&&(!r||!r.test(b))&&(!q||!q.test(b)))try{var d=s.call(a,b);if(d||c.disconnectedMatch||a.document&&11!==a.document.nodeType)return d}catch(e){}return ga(b,n,null,[a]).length>0},ga.contains=function(a,b){return(a.ownerDocument||a)!==n&&m(a),t(a,b)},ga.attr=function(a,b){(a.ownerDocument||a)!==n&&m(a);var e=d.attrHandle[b.toLowerCase()],f=e&&C.call(d.attrHandle,b.toLowerCase())?e(a,b,!p):void 0;return void 0!==f?f:c.attributes||!p?a.getAttribute(b):(f=a.getAttributeNode(b))&&f.specified?f.value:null},ga.escape=function(a){return(a+"").replace(ba,ca)},ga.error=function(a){throw new Error("Syntax error, unrecognized expression: "+a)},ga.uniqueSort=function(a){var b,d=[],e=0,f=0;if(l=!c.detectDuplicates,k=!c.sortStable&&a.slice(0),a.sort(B),l){while(b=a[f++])b===a[f]&&(e=d.push(f));while(e--)a.splice(d[e],1)}return k=null,a},e=ga.getText=function(a){var b,c="",d=0,f=a.nodeType;if(f){if(1===f||9===f||11===f){if("string"==typeof a.textContent)return a.textContent;for(a=a.firstChild;a;a=a.nextSibling)c+=e(a)}else if(3===f||4===f)return a.nodeValue}else while(b=a[d++])c+=e(b);return c},d=ga.selectors={cacheLength:50,createPseudo:ia,match:V,attrHandle:{},find:{},relative:{">":{dir:"parentNode",first:!0}," ":{dir:"parentNode"},"+":{dir:"previousSibling",first:!0},"~":{dir:"previousSibling"}},preFilter:{ATTR:function(a){return a[1]=a[1].replace(_,aa),a[3]=(a[3]||a[4]||a[5]||"").replace(_,aa),"~="===a[2]&&(a[3]=" "+a[3]+" "),a.slice(0,4)},CHILD:function(a){return a[1]=a[1].toLowerCase(),"nth"===a[1].slice(0,3)?(a[3]||ga.error(a[0]),a[4]=+(a[4]?a[5]+(a[6]||1):2*("even"===a[3]||"odd"===a[3])),a[5]=+(a[7]+a[8]||"odd"===a[3])):a[3]&&ga.error(a[0]),a},PSEUDO:function(a){var b,c=!a[6]&&a[2];return V.CHILD.test(a[0])?null:(a[3]?a[2]=a[4]||a[5]||"":c&&T.test(c)&&(b=g(c,!0))&&(b=c.indexOf(")",c.length-b)-c.length)&&(a[0]=a[0].slice(0,b),a[2]=c.slice(0,b)),a.slice(0,3))}},filter:{TAG:function(a){var b=a.replace(_,aa).toLowerCase();return"*"===a?function(){return!0}:function(a){return a.nodeName&&a.nodeName.toLowerCase()===b}},CLASS:function(a){var b=y[a+" "];return b||(b=new RegExp("(^|"+K+")"+a+"("+K+"|$)"))&&y(a,function(a){return b.test("string"==typeof a.className&&a.className||"undefined"!=typeof a.getAttribute&&a.getAttribute("class")||"")})},ATTR:function(a,b,c){return function(d){var e=ga.attr(d,a);return null==e?"!="===b:b?(e+="","="===b?e===c:"!="===b?e!==c:"^="===b?c&&0===e.indexOf(c):"*="===b?c&&e.indexOf(c)>-1:"$="===b?c&&e.slice(-c.length)===c:"~="===b?(" "+e.replace(O," ")+" ").indexOf(c)>-1:"|="===b?e===c||e.slice(0,c.length+1)===c+"-":!1):!0}},CHILD:function(a,b,c,d,e){var f="nth"!==a.slice(0,3),g="last"!==a.slice(-4),h="of-type"===b;return 1===d&&0===e?function(a){return!!a.parentNode}:function(b,c,i){var j,k,l,m,n,o,p=f!==g?"nextSibling":"previousSibling",q=b.parentNode,r=h&&b.nodeName.toLowerCase(),s=!i&&!h,t=!1;if(q){if(f){while(p){m=b;while(m=m[p])if(h?m.nodeName.toLowerCase()===r:1===m.nodeType)return!1;o=p="only"===a&&!o&&"nextSibling"}return!0}if(o=[g?q.firstChild:q.lastChild],g&&s){m=q,l=m[u]||(m[u]={}),k=l[m.uniqueID]||(l[m.uniqueID]={}),j=k[a]||[],n=j[0]===w&&j[1],t=n&&j[2],m=n&&q.childNodes[n];while(m=++n&&m&&m[p]||(t=n=0)||o.pop())if(1===m.nodeType&&++t&&m===b){k[a]=[w,n,t];break}}else if(s&&(m=b,l=m[u]||(m[u]={}),k=l[m.uniqueID]||(l[m.uniqueID]={}),j=k[a]||[],n=j[0]===w&&j[1],t=n),t===!1)while(m=++n&&m&&m[p]||(t=n=0)||o.pop())if((h?m.nodeName.toLowerCase()===r:1===m.nodeType)&&++t&&(s&&(l=m[u]||(m[u]={}),k=l[m.uniqueID]||(l[m.uniqueID]={}),k[a]=[w,t]),m===b))break;return t-=e,t===d||t%d===0&&t/d>=0}}},PSEUDO:function(a,b){var c,e=d.pseudos[a]||d.setFilters[a.toLowerCase()]||ga.error("unsupported pseudo: "+a);return e[u]?e(b):e.length>1?(c=[a,a,"",b],d.setFilters.hasOwnProperty(a.toLowerCase())?ia(function(a,c){var d,f=e(a,b),g=f.length;while(g--)d=I(a,f[g]),a[d]=!(c[d]=f[g])}):function(a){return e(a,0,c)}):e}},pseudos:{not:ia(function(a){var b=[],c=[],d=h(a.replace(P,"$1"));return d[u]?ia(function(a,b,c,e){var f,g=d(a,null,e,[]),h=a.length;while(h--)(f=g[h])&&(a[h]=!(b[h]=f))}):function(a,e,f){return b[0]=a,d(b,null,f,c),b[0]=null,!c.pop()}}),has:ia(function(a){return function(b){return ga(a,b).length>0}}),contains:ia(function(a){return a=a.replace(_,aa),function(b){return(b.textContent||b.innerText||e(b)).indexOf(a)>-1}}),lang:ia(function(a){return U.test(a||"")||ga.error("unsupported lang: "+a),a=a.replace(_,aa).toLowerCase(),function(b){var c;do if(c=p?b.lang:b.getAttribute("xml:lang")||b.getAttribute("lang"))return c=c.toLowerCase(),c===a||0===c.indexOf(a+"-");while((b=b.parentNode)&&1===b.nodeType);return!1}}),target:function(b){var c=a.location&&a.location.hash;return c&&c.slice(1)===b.id},root:function(a){return a===o},focus:function(a){return a===n.activeElement&&(!n.hasFocus||n.hasFocus())&&!!(a.type||a.href||~a.tabIndex)},enabled:oa(!1),disabled:oa(!0),checked:function(a){var b=a.nodeName.toLowerCase();return"input"===b&&!!a.checked||"option"===b&&!!a.selected},selected:function(a){return a.parentNode&&a.parentNode.selectedIndex,a.selected===!0},empty:function(a){for(a=a.firstChild;a;a=a.nextSibling)if(a.nodeType<6)return!1;return!0},parent:function(a){return!d.pseudos.empty(a)},header:function(a){return X.test(a.nodeName)},input:function(a){return W.test(a.nodeName)},button:function(a){var b=a.nodeName.toLowerCase();return"input"===b&&"button"===a.type||"button"===b},text:function(a){var b;return"input"===a.nodeName.toLowerCase()&&"text"===a.type&&(null==(b=a.getAttribute("type"))||"text"===b.toLowerCase())},first:pa(function(){return[0]}),last:pa(function(a,b){return[b-1]}),eq:pa(function(a,b,c){return[0>c?c+b:c]}),even:pa(function(a,b){for(var c=0;b>c;c+=2)a.push(c);return a}),odd:pa(function(a,b){for(var c=1;b>c;c+=2)a.push(c);return a}),lt:pa(function(a,b,c){for(var d=0>c?c+b:c;--d>=0;)a.push(d);return a}),gt:pa(function(a,b,c){for(var d=0>c?c+b:c;++d<b;)a.push(d);return a})}},d.pseudos.nth=d.pseudos.eq;for(b in{radio:!0,checkbox:!0,file:!0,password:!0,image:!0})d.pseudos[b]=ma(b);for(b in{submit:!0,reset:!0})d.pseudos[b]=na(b);function ra(){}ra.prototype=d.filters=d.pseudos,d.setFilters=new ra,g=ga.tokenize=function(a,b){var c,e,f,g,h,i,j,k=z[a+" "];if(k)return b?0:k.slice(0);h=a,i=[],j=d.preFilter;while(h){c&&!(e=Q.exec(h))||(e&&(h=h.slice(e[0].length)||h),i.push(f=[])),c=!1,(e=R.exec(h))&&(c=e.shift(),f.push({value:c,type:e[0].replace(P," ")}),h=h.slice(c.length));for(g in d.filter)!(e=V[g].exec(h))||j[g]&&!(e=j[g](e))||(c=e.shift(),f.push({value:c,type:g,matches:e}),h=h.slice(c.length));if(!c)break}return b?h.length:h?ga.error(a):z(a,i).slice(0)};function sa(a){for(var b=0,c=a.length,d="";c>b;b++)d+=a[b].value;return d}function ta(a,b,c){var d=b.dir,e=b.next,f=e||d,g=c&&"parentNode"===f,h=x++;return b.first?function(b,c,e){while(b=b[d])if(1===b.nodeType||g)return a(b,c,e)}:function(b,c,i){var j,k,l,m=[w,h];if(i){while(b=b[d])if((1===b.nodeType||g)&&a(b,c,i))return!0}else while(b=b[d])if(1===b.nodeType||g)if(l=b[u]||(b[u]={}),k=l[b.uniqueID]||(l[b.uniqueID]={}),e&&e===b.nodeName.toLowerCase())b=b[d]||b;else{if((j=k[f])&&j[0]===w&&j[1]===h)return m[2]=j[2];if(k[f]=m,m[2]=a(b,c,i))return!0}}}function ua(a){return a.length>1?function(b,c,d){var e=a.length;while(e--)if(!a[e](b,c,d))return!1;return!0}:a[0]}function va(a,b,c){for(var d=0,e=b.length;e>d;d++)ga(a,b[d],c);return c}function wa(a,b,c,d,e){for(var f,g=[],h=0,i=a.length,j=null!=b;i>h;h++)(f=a[h])&&(c&&!c(f,d,e)||(g.push(f),j&&b.push(h)));return g}function xa(a,b,c,d,e,f){return d&&!d[u]&&(d=xa(d)),e&&!e[u]&&(e=xa(e,f)),ia(function(f,g,h,i){var j,k,l,m=[],n=[],o=g.length,p=f||va(b||"*",h.nodeType?[h]:h,[]),q=!a||!f&&b?p:wa(p,m,a,h,i),r=c?e||(f?a:o||d)?[]:g:q;if(c&&c(q,r,h,i),d){j=wa(r,n),d(j,[],h,i),k=j.length;while(k--)(l=j[k])&&(r[n[k]]=!(q[n[k]]=l))}if(f){if(e||a){if(e){j=[],k=r.length;while(k--)(l=r[k])&&j.push(q[k]=l);e(null,r=[],j,i)}k=r.length;while(k--)(l=r[k])&&(j=e?I(f,l):m[k])>-1&&(f[j]=!(g[j]=l))}}else r=wa(r===g?r.splice(o,r.length):r),e?e(null,g,r,i):G.apply(g,r)})}function ya(a){for(var b,c,e,f=a.length,g=d.relative[a[0].type],h=g||d.relative[" "],i=g?1:0,k=ta(function(a){return a===b},h,!0),l=ta(function(a){return I(b,a)>-1},h,!0),m=[function(a,c,d){var e=!g&&(d||c!==j)||((b=c).nodeType?k(a,c,d):l(a,c,d));return b=null,e}];f>i;i++)if(c=d.relative[a[i].type])m=[ta(ua(m),c)];else{if(c=d.filter[a[i].type].apply(null,a[i].matches),c[u]){for(e=++i;f>e;e++)if(d.relative[a[e].type])break;return xa(i>1&&ua(m),i>1&&sa(a.slice(0,i-1).concat({value:" "===a[i-2].type?"*":""})).replace(P,"$1"),c,e>i&&ya(a.slice(i,e)),f>e&&ya(a=a.slice(e)),f>e&&sa(a))}m.push(c)}return ua(m)}function za(a,b){var c=b.length>0,e=a.length>0,f=function(f,g,h,i,k){var l,o,q,r=0,s="0",t=f&&[],u=[],v=j,x=f||e&&d.find.TAG("*",k),y=w+=null==v?1:Math.random()||.1,z=x.length;for(k&&(j=g===n||g||k);s!==z&&null!=(l=x[s]);s++){if(e&&l){o=0,g||l.ownerDocument===n||(m(l),h=!p);while(q=a[o++])if(q(l,g||n,h)){i.push(l);break}k&&(w=y)}c&&((l=!q&&l)&&r--,f&&t.push(l))}if(r+=s,c&&s!==r){o=0;while(q=b[o++])q(t,u,g,h);if(f){if(r>0)while(s--)t[s]||u[s]||(u[s]=E.call(i));u=wa(u)}G.apply(i,u),k&&!f&&u.length>0&&r+b.length>1&&ga.uniqueSort(i)}return k&&(w=y,j=v),t};return c?ia(f):f}return h=ga.compile=function(a,b){var c,d=[],e=[],f=A[a+" "];if(!f){b||(b=g(a)),c=b.length;while(c--)f=ya(b[c]),f[u]?d.push(f):e.push(f);f=A(a,za(e,d)),f.selector=a}return f},i=ga.select=function(a,b,e,f){var i,j,k,l,m,n="function"==typeof a&&a,o=!f&&g(a=n.selector||a);if(e=e||[],1===o.length){if(j=o[0]=o[0].slice(0),j.length>2&&"ID"===(k=j[0]).type&&c.getById&&9===b.nodeType&&p&&d.relative[j[1].type]){if(b=(d.find.ID(k.matches[0].replace(_,aa),b)||[])[0],!b)return e;n&&(b=b.parentNode),a=a.slice(j.shift().value.length)}i=V.needsContext.test(a)?0:j.length;while(i--){if(k=j[i],d.relative[l=k.type])break;if((m=d.find[l])&&(f=m(k.matches[0].replace(_,aa),$.test(j[0].type)&&qa(b.parentNode)||b))){if(j.splice(i,1),a=f.length&&sa(j),!a)return G.apply(e,f),e;break}}}return(n||h(a,o))(f,b,!p,e,!b||$.test(a)&&qa(b.parentNode)||b),e},c.sortStable=u.split("").sort(B).join("")===u,c.detectDuplicates=!!l,m(),c.sortDetached=ja(function(a){return 1&a.compareDocumentPosition(n.createElement("fieldset"))}),ja(function(a){return a.innerHTML="<a href='#'></a>","#"===a.firstChild.getAttribute("href")})||ka("type|href|height|width",function(a,b,c){return c?void 0:a.getAttribute(b,"type"===b.toLowerCase()?1:2)}),c.attributes&&ja(function(a){return a.innerHTML="<input/>",a.firstChild.setAttribute("value",""),""===a.firstChild.getAttribute("value")})||ka("value",function(a,b,c){return c||"input"!==a.nodeName.toLowerCase()?void 0:a.defaultValue}),ja(function(a){return null==a.getAttribute("disabled")})||ka(J,function(a,b,c){var d;return c?void 0:a[b]===!0?b.toLowerCase():(d=a.getAttributeNode(b))&&d.specified?d.value:null}),ga}(a);r.find=x,r.expr=x.selectors,r.expr[":"]=r.expr.pseudos,r.uniqueSort=r.unique=x.uniqueSort,r.text=x.getText,r.isXMLDoc=x.isXML,r.contains=x.contains,r.escapeSelector=x.escape;var y=function(a,b,c){var d=[],e=void 0!==c;while((a=a[b])&&9!==a.nodeType)if(1===a.nodeType){if(e&&r(a).is(c))break;d.push(a)}return d},z=function(a,b){for(var c=[];a;a=a.nextSibling)1===a.nodeType&&a!==b&&c.push(a);return c},A=r.expr.match.needsContext,B=/^<([a-z][^\/\0>:\x20\t\r\n\f]*)[\x20\t\r\n\f]*\/?>(?:<\/\1>|)$/i,C=/^.[^:#\[\.,]*$/;function D(a,b,c){if(r.isFunction(b))return r.grep(a,function(a,d){return!!b.call(a,d,a)!==c});if(b.nodeType)return r.grep(a,function(a){return a===b!==c});if("string"==typeof b){if(C.test(b))return r.filter(b,a,c);b=r.filter(b,a)}return r.grep(a,function(a){return i.call(b,a)>-1!==c&&1===a.nodeType})}r.filter=function(a,b,c){var d=b[0];return c&&(a=":not("+a+")"),1===b.length&&1===d.nodeType?r.find.matchesSelector(d,a)?[d]:[]:r.find.matches(a,r.grep(b,function(a){return 1===a.nodeType}))},r.fn.extend({find:function(a){var b,c,d=this.length,e=this;if("string"!=typeof a)return this.pushStack(r(a).filter(function(){for(b=0;d>b;b++)if(r.contains(e[b],this))return!0}));for(c=this.pushStack([]),b=0;d>b;b++)r.find(a,e[b],c);return d>1?r.uniqueSort(c):c},filter:function(a){return this.pushStack(D(this,a||[],!1))},not:function(a){return this.pushStack(D(this,a||[],!0))},is:function(a){return!!D(this,"string"==typeof a&&A.test(a)?r(a):a||[],!1).length}});var E,F=/^(?:\s*(<[\w\W]+>)[^>]*|#([\w-]+))$/,G=r.fn.init=function(a,b,c){var e,f;if(!a)return this;if(c=c||E,"string"==typeof a){if(e="<"===a[0]&&">"===a[a.length-1]&&a.length>=3?[null,a,null]:F.exec(a),!e||!e[1]&&b)return!b||b.jquery?(b||c).find(a):this.constructor(b).find(a);if(e[1]){if(b=b instanceof r?b[0]:b,r.merge(this,r.parseHTML(e[1],b&&b.nodeType?b.ownerDocument||b:d,!0)),B.test(e[1])&&r.isPlainObject(b))for(e in b)r.isFunction(this[e])?this[e](b[e]):this.attr(e,b[e]);return this}return f=d.getElementById(e[2]),f&&(this[0]=f,this.length=1),this}return a.nodeType?(this[0]=a,this.length=1,this):r.isFunction(a)?void 0!==c.ready?c.ready(a):a(r):r.makeArray(a,this)};G.prototype=r.fn,E=r(d);var H=/^(?:parents|prev(?:Until|All))/,I={children:!0,contents:!0,next:!0,prev:!0};r.fn.extend({has:function(a){var b=r(a,this),c=b.length;return this.filter(function(){for(var a=0;c>a;a++)if(r.contains(this,b[a]))return!0})},closest:function(a,b){var c,d=0,e=this.length,f=[],g="string"!=typeof a&&r(a);if(!A.test(a))for(;e>d;d++)for(c=this[d];c&&c!==b;c=c.parentNode)if(c.nodeType<11&&(g?g.index(c)>-1:1===c.nodeType&&r.find.matchesSelector(c,a))){f.push(c);break}return this.pushStack(f.length>1?r.uniqueSort(f):f)},index:function(a){return a?"string"==typeof a?i.call(r(a),this[0]):i.call(this,a.jquery?a[0]:a):this[0]&&this[0].parentNode?this.first().prevAll().length:-1},add:function(a,b){return this.pushStack(r.uniqueSort(r.merge(this.get(),r(a,b))))},addBack:function(a){return this.add(null==a?this.prevObject:this.prevObject.filter(a))}});function J(a,b){while((a=a[b])&&1!==a.nodeType);return a}r.each({parent:function(a){var b=a.parentNode;return b&&11!==b.nodeType?b:null},parents:function(a){return y(a,"parentNode")},parentsUntil:function(a,b,c){return y(a,"parentNode",c)},next:function(a){return J(a,"nextSibling")},prev:function(a){return J(a,"previousSibling")},nextAll:function(a){return y(a,"nextSibling")},prevAll:function(a){return y(a,"previousSibling")},nextUntil:function(a,b,c){return y(a,"nextSibling",c)},prevUntil:function(a,b,c){return y(a,"previousSibling",c)},siblings:function(a){return z((a.parentNode||{}).firstChild,a)},children:function(a){return z(a.firstChild)},contents:function(a){return a.contentDocument||r.merge([],a.childNodes)}},function(a,b){r.fn[a]=function(c,d){var e=r.map(this,b,c);return"Until"!==a.slice(-5)&&(d=c),d&&"string"==typeof d&&(e=r.filter(d,e)),this.length>1&&(I[a]||r.uniqueSort(e),H.test(a)&&e.reverse()),this.pushStack(e)}});var K=/\S+/g;function L(a){var b={};return r.each(a.match(K)||[],function(a,c){b[c]=!0}),b}r.Callbacks=function(a){a="string"==typeof a?L(a):r.extend({},a);var b,c,d,e,f=[],g=[],h=-1,i=function(){for(e=a.once,d=b=!0;g.length;h=-1){c=g.shift();while(++h<f.length)f[h].apply(c[0],c[1])===!1&&a.stopOnFalse&&(h=f.length,c=!1)}a.memory||(c=!1),b=!1,e&&(f=c?[]:"")},j={add:function(){return f&&(c&&!b&&(h=f.length-1,g.push(c)),function d(b){r.each(b,function(b,c){r.isFunction(c)?a.unique&&j.has(c)||f.push(c):c&&c.length&&"string"!==r.type(c)&&d(c)})}(arguments),c&&!b&&i()),this},remove:function(){return r.each(arguments,function(a,b){var c;while((c=r.inArray(b,f,c))>-1)f.splice(c,1),h>=c&&h--}),this},has:function(a){return a?r.inArray(a,f)>-1:f.length>0},empty:function(){return f&&(f=[]),this},disable:function(){return e=g=[],f=c="",this},disabled:function(){return!f},lock:function(){return e=g=[],c||b||(f=c=""),this},locked:function(){return!!e},fireWith:function(a,c){return e||(c=c||[],c=[a,c.slice?c.slice():c],g.push(c),b||i()),this},fire:function(){return j.fireWith(this,arguments),this},fired:function(){return!!d}};return j};function M(a){return a}function N(a){throw a}function O(a,b,c){var d;try{a&&r.isFunction(d=a.promise)?d.call(a).done(b).fail(c):a&&r.isFunction(d=a.then)?d.call(a,b,c):b.call(void 0,a)}catch(a){c.call(void 0,a)}}r.extend({Deferred:function(b){var c=[["notify","progress",r.Callbacks("memory"),r.Callbacks("memory"),2],["resolve","done",r.Callbacks("once memory"),r.Callbacks("once memory"),0,"resolved"],["reject","fail",r.Callbacks("once memory"),r.Callbacks("once memory"),1,"rejected"]],d="pending",e={state:function(){return d},always:function(){return f.done(arguments).fail(arguments),this},"catch":function(a){return e.then(null,a)},pipe:function(){var a=arguments;return r.Deferred(function(b){r.each(c,function(c,d){var e=r.isFunction(a[d[4]])&&a[d[4]];f[d[1]](function(){var a=e&&e.apply(this,arguments);a&&r.isFunction(a.promise)?a.promise().progress(b.notify).done(b.resolve).fail(b.reject):b[d[0]+"With"](this,e?[a]:arguments)})}),a=null}).promise()},then:function(b,d,e){var f=0;function g(b,c,d,e){return function(){var h=this,i=arguments,j=function(){var a,j;if(!(f>b)){if(a=d.apply(h,i),a===c.promise())throw new TypeError("Thenable self-resolution");j=a&&("object"==typeof a||"function"==typeof a)&&a.then,r.isFunction(j)?e?j.call(a,g(f,c,M,e),g(f,c,N,e)):(f++,j.call(a,g(f,c,M,e),g(f,c,N,e),g(f,c,M,c.notifyWith))):(d!==M&&(h=void 0,i=[a]),(e||c.resolveWith)(h,i))}},k=e?j:function(){try{j()}catch(a){r.Deferred.exceptionHook&&r.Deferred.exceptionHook(a,k.stackTrace),b+1>=f&&(d!==N&&(h=void 0,i=[a]),c.rejectWith(h,i))}};b?k():(r.Deferred.getStackHook&&(k.stackTrace=r.Deferred.getStackHook()),a.setTimeout(k))}}return r.Deferred(function(a){c[0][3].add(g(0,a,r.isFunction(e)?e:M,a.notifyWith)),c[1][3].add(g(0,a,r.isFunction(b)?b:M)),c[2][3].add(g(0,a,r.isFunction(d)?d:N))}).promise()},promise:function(a){return null!=a?r.extend(a,e):e}},f={};return r.each(c,function(a,b){var g=b[2],h=b[5];e[b[1]]=g.add,h&&g.add(function(){d=h},c[3-a][2].disable,c[0][2].lock),g.add(b[3].fire),f[b[0]]=function(){return f[b[0]+"With"](this===f?void 0:this,arguments),this},f[b[0]+"With"]=g.fireWith}),e.promise(f),b&&b.call(f,f),f},when:function(a){var b=arguments.length,c=b,d=Array(c),e=f.call(arguments),g=r.Deferred(),h=function(a){return function(c){d[a]=this,e[a]=arguments.length>1?f.call(arguments):c,--b||g.resolveWith(d,e)}};if(1>=b&&(O(a,g.done(h(c)).resolve,g.reject),"pending"===g.state()||r.isFunction(e[c]&&e[c].then)))return g.then();while(c--)O(e[c],h(c),g.reject);return g.promise()}});var P=/^(Eval|Internal|Range|Reference|Syntax|Type|URI)Error$/;r.Deferred.exceptionHook=function(b,c){a.console&&a.console.warn&&b&&P.test(b.name)&&a.console.warn("jQuery.Deferred exception: "+b.message,b.stack,c)};var Q=r.Deferred();r.fn.ready=function(a){return Q.then(a),this},r.extend({isReady:!1,readyWait:1,holdReady:function(a){a?r.readyWait++:r.ready(!0)},ready:function(a){(a===!0?--r.readyWait:r.isReady)||(r.isReady=!0,a!==!0&&--r.readyWait>0||Q.resolveWith(d,[r]))}}),r.ready.then=Q.then;function R(){d.removeEventListener("DOMContentLoaded",R),a.removeEventListener("load",R),r.ready()}"complete"===d.readyState||"loading"!==d.readyState&&!d.documentElement.doScroll?a.setTimeout(r.ready):(d.addEventListener("DOMContentLoaded",R),a.addEventListener("load",R));var S=function(a,b,c,d,e,f,g){var h=0,i=a.length,j=null==c;if("object"===r.type(c)){e=!0;for(h in c)S(a,b,h,c[h],!0,f,g)}else if(void 0!==d&&(e=!0,r.isFunction(d)||(g=!0),j&&(g?(b.call(a,d),b=null):(j=b,b=function(a,b,c){
return j.call(r(a),c)})),b))for(;i>h;h++)b(a[h],c,g?d:d.call(a[h],h,b(a[h],c)));return e?a:j?b.call(a):i?b(a[0],c):f},T=function(a){return 1===a.nodeType||9===a.nodeType||!+a.nodeType};function U(){this.expando=r.expando+U.uid++}U.uid=1,U.prototype={cache:function(a){var b=a[this.expando];return b||(b={},T(a)&&(a.nodeType?a[this.expando]=b:Object.defineProperty(a,this.expando,{value:b,configurable:!0}))),b},set:function(a,b,c){var d,e=this.cache(a);if("string"==typeof b)e[r.camelCase(b)]=c;else for(d in b)e[r.camelCase(d)]=b[d];return e},get:function(a,b){return void 0===b?this.cache(a):a[this.expando]&&a[this.expando][r.camelCase(b)]},access:function(a,b,c){return void 0===b||b&&"string"==typeof b&&void 0===c?this.get(a,b):(this.set(a,b,c),void 0!==c?c:b)},remove:function(a,b){var c,d=a[this.expando];if(void 0!==d){if(void 0!==b){r.isArray(b)?b=b.map(r.camelCase):(b=r.camelCase(b),b=b in d?[b]:b.match(K)||[]),c=b.length;while(c--)delete d[b[c]]}(void 0===b||r.isEmptyObject(d))&&(a.nodeType?a[this.expando]=void 0:delete a[this.expando])}},hasData:function(a){var b=a[this.expando];return void 0!==b&&!r.isEmptyObject(b)}};var V=new U,W=new U,X=/^(?:\{[\w\W]*\}|\[[\w\W]*\])$/,Y=/[A-Z]/g;function Z(a,b,c){var d;if(void 0===c&&1===a.nodeType)if(d="data-"+b.replace(Y,"-$&").toLowerCase(),c=a.getAttribute(d),"string"==typeof c){try{c="true"===c?!0:"false"===c?!1:"null"===c?null:+c+""===c?+c:X.test(c)?JSON.parse(c):c}catch(e){}W.set(a,b,c)}else c=void 0;return c}r.extend({hasData:function(a){return W.hasData(a)||V.hasData(a)},data:function(a,b,c){return W.access(a,b,c)},removeData:function(a,b){W.remove(a,b)},_data:function(a,b,c){return V.access(a,b,c)},_removeData:function(a,b){V.remove(a,b)}}),r.fn.extend({data:function(a,b){var c,d,e,f=this[0],g=f&&f.attributes;if(void 0===a){if(this.length&&(e=W.get(f),1===f.nodeType&&!V.get(f,"hasDataAttrs"))){c=g.length;while(c--)g[c]&&(d=g[c].name,0===d.indexOf("data-")&&(d=r.camelCase(d.slice(5)),Z(f,d,e[d])));V.set(f,"hasDataAttrs",!0)}return e}return"object"==typeof a?this.each(function(){W.set(this,a)}):S(this,function(b){var c;if(f&&void 0===b){if(c=W.get(f,a),void 0!==c)return c;if(c=Z(f,a),void 0!==c)return c}else this.each(function(){W.set(this,a,b)})},null,b,arguments.length>1,null,!0)},removeData:function(a){return this.each(function(){W.remove(this,a)})}}),r.extend({queue:function(a,b,c){var d;return a?(b=(b||"fx")+"queue",d=V.get(a,b),c&&(!d||r.isArray(c)?d=V.access(a,b,r.makeArray(c)):d.push(c)),d||[]):void 0},dequeue:function(a,b){b=b||"fx";var c=r.queue(a,b),d=c.length,e=c.shift(),f=r._queueHooks(a,b),g=function(){r.dequeue(a,b)};"inprogress"===e&&(e=c.shift(),d--),e&&("fx"===b&&c.unshift("inprogress"),delete f.stop,e.call(a,g,f)),!d&&f&&f.empty.fire()},_queueHooks:function(a,b){var c=b+"queueHooks";return V.get(a,c)||V.access(a,c,{empty:r.Callbacks("once memory").add(function(){V.remove(a,[b+"queue",c])})})}}),r.fn.extend({queue:function(a,b){var c=2;return"string"!=typeof a&&(b=a,a="fx",c--),arguments.length<c?r.queue(this[0],a):void 0===b?this:this.each(function(){var c=r.queue(this,a,b);r._queueHooks(this,a),"fx"===a&&"inprogress"!==c[0]&&r.dequeue(this,a)})},dequeue:function(a){return this.each(function(){r.dequeue(this,a)})},clearQueue:function(a){return this.queue(a||"fx",[])},promise:function(a,b){var c,d=1,e=r.Deferred(),f=this,g=this.length,h=function(){--d||e.resolveWith(f,[f])};"string"!=typeof a&&(b=a,a=void 0),a=a||"fx";while(g--)c=V.get(f[g],a+"queueHooks"),c&&c.empty&&(d++,c.empty.add(h));return h(),e.promise(b)}});var $=/[+-]?(?:\d*\.|)\d+(?:[eE][+-]?\d+|)/.source,_=new RegExp("^(?:([+-])=|)("+$+")([a-z%]*)$","i"),aa=["Top","Right","Bottom","Left"],ba=function(a,b){return a=b||a,"none"===a.style.display||""===a.style.display&&r.contains(a.ownerDocument,a)&&"none"===r.css(a,"display")},ca=function(a,b,c,d){var e,f,g={};for(f in b)g[f]=a.style[f],a.style[f]=b[f];e=c.apply(a,d||[]);for(f in b)a.style[f]=g[f];return e};function da(a,b,c,d){var e,f=1,g=20,h=d?function(){return d.cur()}:function(){return r.css(a,b,"")},i=h(),j=c&&c[3]||(r.cssNumber[b]?"":"px"),k=(r.cssNumber[b]||"px"!==j&&+i)&&_.exec(r.css(a,b));if(k&&k[3]!==j){j=j||k[3],c=c||[],k=+i||1;do f=f||".5",k/=f,r.style(a,b,k+j);while(f!==(f=h()/i)&&1!==f&&--g)}return c&&(k=+k||+i||0,e=c[1]?k+(c[1]+1)*c[2]:+c[2],d&&(d.unit=j,d.start=k,d.end=e)),e}var ea={};function fa(a){var b,c=a.ownerDocument,d=a.nodeName,e=ea[d];return e?e:(b=c.body.appendChild(c.createElement(d)),e=r.css(b,"display"),b.parentNode.removeChild(b),"none"===e&&(e="block"),ea[d]=e,e)}function ga(a,b){for(var c,d,e=[],f=0,g=a.length;g>f;f++)d=a[f],d.style&&(c=d.style.display,b?("none"===c&&(e[f]=V.get(d,"display")||null,e[f]||(d.style.display="")),""===d.style.display&&ba(d)&&(e[f]=fa(d))):"none"!==c&&(e[f]="none",V.set(d,"display",c)));for(f=0;g>f;f++)null!=e[f]&&(a[f].style.display=e[f]);return a}r.fn.extend({show:function(){return ga(this,!0)},hide:function(){return ga(this)},toggle:function(a){return"boolean"==typeof a?a?this.show():this.hide():this.each(function(){ba(this)?r(this).show():r(this).hide()})}});var ha=/^(?:checkbox|radio)$/i,ia=/<([a-z][^\/\0>\x20\t\r\n\f]+)/i,ja=/^$|\/(?:java|ecma)script/i,ka={option:[1,"<select multiple='multiple'>","</select>"],thead:[1,"<table>","</table>"],col:[2,"<table><colgroup>","</colgroup></table>"],tr:[2,"<table><tbody>","</tbody></table>"],td:[3,"<table><tbody><tr>","</tr></tbody></table>"],_default:[0,"",""]};ka.optgroup=ka.option,ka.tbody=ka.tfoot=ka.colgroup=ka.caption=ka.thead,ka.th=ka.td;function la(a,b){var c="undefined"!=typeof a.getElementsByTagName?a.getElementsByTagName(b||"*"):"undefined"!=typeof a.querySelectorAll?a.querySelectorAll(b||"*"):[];return void 0===b||b&&r.nodeName(a,b)?r.merge([a],c):c}function ma(a,b){for(var c=0,d=a.length;d>c;c++)V.set(a[c],"globalEval",!b||V.get(b[c],"globalEval"))}var na=/<|&#?\w+;/;function oa(a,b,c,d,e){for(var f,g,h,i,j,k,l=b.createDocumentFragment(),m=[],n=0,o=a.length;o>n;n++)if(f=a[n],f||0===f)if("object"===r.type(f))r.merge(m,f.nodeType?[f]:f);else if(na.test(f)){g=g||l.appendChild(b.createElement("div")),h=(ia.exec(f)||["",""])[1].toLowerCase(),i=ka[h]||ka._default,g.innerHTML=i[1]+r.htmlPrefilter(f)+i[2],k=i[0];while(k--)g=g.lastChild;r.merge(m,g.childNodes),g=l.firstChild,g.textContent=""}else m.push(b.createTextNode(f));l.textContent="",n=0;while(f=m[n++])if(d&&r.inArray(f,d)>-1)e&&e.push(f);else if(j=r.contains(f.ownerDocument,f),g=la(l.appendChild(f),"script"),j&&ma(g),c){k=0;while(f=g[k++])ja.test(f.type||"")&&c.push(f)}return l}!function(){var a=d.createDocumentFragment(),b=a.appendChild(d.createElement("div")),c=d.createElement("input");c.setAttribute("type","radio"),c.setAttribute("checked","checked"),c.setAttribute("name","t"),b.appendChild(c),o.checkClone=b.cloneNode(!0).cloneNode(!0).lastChild.checked,b.innerHTML="<textarea>x</textarea>",o.noCloneChecked=!!b.cloneNode(!0).lastChild.defaultValue}();var pa=d.documentElement,qa=/^key/,ra=/^(?:mouse|pointer|contextmenu|drag|drop)|click/,sa=/^([^.]*)(?:\.(.+)|)/;function ta(){return!0}function ua(){return!1}function va(){try{return d.activeElement}catch(a){}}function wa(a,b,c,d,e,f){var g,h;if("object"==typeof b){"string"!=typeof c&&(d=d||c,c=void 0);for(h in b)wa(a,h,c,d,b[h],f);return a}if(null==d&&null==e?(e=c,d=c=void 0):null==e&&("string"==typeof c?(e=d,d=void 0):(e=d,d=c,c=void 0)),e===!1)e=ua;else if(!e)return a;return 1===f&&(g=e,e=function(a){return r().off(a),g.apply(this,arguments)},e.guid=g.guid||(g.guid=r.guid++)),a.each(function(){r.event.add(this,b,e,d,c)})}r.event={global:{},add:function(a,b,c,d,e){var f,g,h,i,j,k,l,m,n,o,p,q=V.get(a);if(q){c.handler&&(f=c,c=f.handler,e=f.selector),e&&r.find.matchesSelector(pa,e),c.guid||(c.guid=r.guid++),(i=q.events)||(i=q.events={}),(g=q.handle)||(g=q.handle=function(b){return"undefined"!=typeof r&&r.event.triggered!==b.type?r.event.dispatch.apply(a,arguments):void 0}),b=(b||"").match(K)||[""],j=b.length;while(j--)h=sa.exec(b[j])||[],n=p=h[1],o=(h[2]||"").split(".").sort(),n&&(l=r.event.special[n]||{},n=(e?l.delegateType:l.bindType)||n,l=r.event.special[n]||{},k=r.extend({type:n,origType:p,data:d,handler:c,guid:c.guid,selector:e,needsContext:e&&r.expr.match.needsContext.test(e),namespace:o.join(".")},f),(m=i[n])||(m=i[n]=[],m.delegateCount=0,l.setup&&l.setup.call(a,d,o,g)!==!1||a.addEventListener&&a.addEventListener(n,g)),l.add&&(l.add.call(a,k),k.handler.guid||(k.handler.guid=c.guid)),e?m.splice(m.delegateCount++,0,k):m.push(k),r.event.global[n]=!0)}},remove:function(a,b,c,d,e){var f,g,h,i,j,k,l,m,n,o,p,q=V.hasData(a)&&V.get(a);if(q&&(i=q.events)){b=(b||"").match(K)||[""],j=b.length;while(j--)if(h=sa.exec(b[j])||[],n=p=h[1],o=(h[2]||"").split(".").sort(),n){l=r.event.special[n]||{},n=(d?l.delegateType:l.bindType)||n,m=i[n]||[],h=h[2]&&new RegExp("(^|\\.)"+o.join("\\.(?:.*\\.|)")+"(\\.|$)"),g=f=m.length;while(f--)k=m[f],!e&&p!==k.origType||c&&c.guid!==k.guid||h&&!h.test(k.namespace)||d&&d!==k.selector&&("**"!==d||!k.selector)||(m.splice(f,1),k.selector&&m.delegateCount--,l.remove&&l.remove.call(a,k));g&&!m.length&&(l.teardown&&l.teardown.call(a,o,q.handle)!==!1||r.removeEvent(a,n,q.handle),delete i[n])}else for(n in i)r.event.remove(a,n+b[j],c,d,!0);r.isEmptyObject(i)&&V.remove(a,"handle events")}},dispatch:function(a){var b=r.event.fix(a),c,d,e,f,g,h,i=new Array(arguments.length),j=(V.get(this,"events")||{})[b.type]||[],k=r.event.special[b.type]||{};for(i[0]=b,c=1;c<arguments.length;c++)i[c]=arguments[c];if(b.delegateTarget=this,!k.preDispatch||k.preDispatch.call(this,b)!==!1){h=r.event.handlers.call(this,b,j),c=0;while((f=h[c++])&&!b.isPropagationStopped()){b.currentTarget=f.elem,d=0;while((g=f.handlers[d++])&&!b.isImmediatePropagationStopped())b.rnamespace&&!b.rnamespace.test(g.namespace)||(b.handleObj=g,b.data=g.data,e=((r.event.special[g.origType]||{}).handle||g.handler).apply(f.elem,i),void 0!==e&&(b.result=e)===!1&&(b.preventDefault(),b.stopPropagation()))}return k.postDispatch&&k.postDispatch.call(this,b),b.result}},handlers:function(a,b){var c,d,e,f,g=[],h=b.delegateCount,i=a.target;if(h&&i.nodeType&&("click"!==a.type||isNaN(a.button)||a.button<1))for(;i!==this;i=i.parentNode||this)if(1===i.nodeType&&(i.disabled!==!0||"click"!==a.type)){for(d=[],c=0;h>c;c++)f=b[c],e=f.selector+" ",void 0===d[e]&&(d[e]=f.needsContext?r(e,this).index(i)>-1:r.find(e,this,null,[i]).length),d[e]&&d.push(f);d.length&&g.push({elem:i,handlers:d})}return h<b.length&&g.push({elem:this,handlers:b.slice(h)}),g},addProp:function(a,b){Object.defineProperty(r.Event.prototype,a,{enumerable:!0,configurable:!0,get:r.isFunction(b)?function(){return this.originalEvent?b(this.originalEvent):void 0}:function(){return this.originalEvent?this.originalEvent[a]:void 0},set:function(b){Object.defineProperty(this,a,{enumerable:!0,configurable:!0,writable:!0,value:b})}})},fix:function(a){return a[r.expando]?a:new r.Event(a)},special:{load:{noBubble:!0},focus:{trigger:function(){return this!==va()&&this.focus?(this.focus(),!1):void 0},delegateType:"focusin"},blur:{trigger:function(){return this===va()&&this.blur?(this.blur(),!1):void 0},delegateType:"focusout"},click:{trigger:function(){return"checkbox"===this.type&&this.click&&r.nodeName(this,"input")?(this.click(),!1):void 0},_default:function(a){return r.nodeName(a.target,"a")}},beforeunload:{postDispatch:function(a){void 0!==a.result&&a.originalEvent&&(a.originalEvent.returnValue=a.result)}}}},r.removeEvent=function(a,b,c){a.removeEventListener&&a.removeEventListener(b,c)},r.Event=function(a,b){return this instanceof r.Event?(a&&a.type?(this.originalEvent=a,this.type=a.type,this.isDefaultPrevented=a.defaultPrevented||void 0===a.defaultPrevented&&a.returnValue===!1?ta:ua,this.target=a.target&&3===a.target.nodeType?a.target.parentNode:a.target,this.currentTarget=a.currentTarget,this.relatedTarget=a.relatedTarget):this.type=a,b&&r.extend(this,b),this.timeStamp=a&&a.timeStamp||r.now(),void(this[r.expando]=!0)):new r.Event(a,b)},r.Event.prototype={constructor:r.Event,isDefaultPrevented:ua,isPropagationStopped:ua,isImmediatePropagationStopped:ua,isSimulated:!1,preventDefault:function(){var a=this.originalEvent;this.isDefaultPrevented=ta,a&&!this.isSimulated&&a.preventDefault()},stopPropagation:function(){var a=this.originalEvent;this.isPropagationStopped=ta,a&&!this.isSimulated&&a.stopPropagation()},stopImmediatePropagation:function(){var a=this.originalEvent;this.isImmediatePropagationStopped=ta,a&&!this.isSimulated&&a.stopImmediatePropagation(),this.stopPropagation()}},r.each({altKey:!0,bubbles:!0,cancelable:!0,changedTouches:!0,ctrlKey:!0,detail:!0,eventPhase:!0,metaKey:!0,pageX:!0,pageY:!0,shiftKey:!0,view:!0,"char":!0,charCode:!0,key:!0,keyCode:!0,button:!0,buttons:!0,clientX:!0,clientY:!0,offsetX:!0,offsetY:!0,pointerId:!0,pointerType:!0,screenX:!0,screenY:!0,targetTouches:!0,toElement:!0,touches:!0,which:function(a){var b=a.button;return null==a.which&&qa.test(a.type)?null!=a.charCode?a.charCode:a.keyCode:!a.which&&void 0!==b&&ra.test(a.type)?1&b?1:2&b?3:4&b?2:0:a.which}},r.event.addProp),r.each({mouseenter:"mouseover",mouseleave:"mouseout",pointerenter:"pointerover",pointerleave:"pointerout"},function(a,b){r.event.special[a]={delegateType:b,bindType:b,handle:function(a){var c,d=this,e=a.relatedTarget,f=a.handleObj;return e&&(e===d||r.contains(d,e))||(a.type=f.origType,c=f.handler.apply(this,arguments),a.type=b),c}}}),r.fn.extend({on:function(a,b,c,d){return wa(this,a,b,c,d)},one:function(a,b,c,d){return wa(this,a,b,c,d,1)},off:function(a,b,c){var d,e;if(a&&a.preventDefault&&a.handleObj)return d=a.handleObj,r(a.delegateTarget).off(d.namespace?d.origType+"."+d.namespace:d.origType,d.selector,d.handler),this;if("object"==typeof a){for(e in a)this.off(e,b,a[e]);return this}return b!==!1&&"function"!=typeof b||(c=b,b=void 0),c===!1&&(c=ua),this.each(function(){r.event.remove(this,a,c,b)})}});var xa=/<(?!area|br|col|embed|hr|img|input|link|meta|param)(([a-z][^\/\0>\x20\t\r\n\f]*)[^>]*)\/>/gi,ya=/<script|<style|<link/i,za=/checked\s*(?:[^=]|=\s*.checked.)/i,Aa=/^true\/(.*)/,Ba=/^\s*<!(?:\[CDATA\[|--)|(?:\]\]|--)>\s*$/g;function Ca(a,b){return r.nodeName(a,"table")&&r.nodeName(11!==b.nodeType?b:b.firstChild,"tr")?a.getElementsByTagName("tbody")[0]||a:a}function Da(a){return a.type=(null!==a.getAttribute("type"))+"/"+a.type,a}function Ea(a){var b=Aa.exec(a.type);return b?a.type=b[1]:a.removeAttribute("type"),a}function Fa(a,b){var c,d,e,f,g,h,i,j;if(1===b.nodeType){if(V.hasData(a)&&(f=V.access(a),g=V.set(b,f),j=f.events)){delete g.handle,g.events={};for(e in j)for(c=0,d=j[e].length;d>c;c++)r.event.add(b,e,j[e][c])}W.hasData(a)&&(h=W.access(a),i=r.extend({},h),W.set(b,i))}}function Ga(a,b){var c=b.nodeName.toLowerCase();"input"===c&&ha.test(a.type)?b.checked=a.checked:"input"!==c&&"textarea"!==c||(b.defaultValue=a.defaultValue)}function Ha(a,b,c,d){b=g.apply([],b);var e,f,h,i,j,k,l=0,m=a.length,n=m-1,q=b[0],s=r.isFunction(q);if(s||m>1&&"string"==typeof q&&!o.checkClone&&za.test(q))return a.each(function(e){var f=a.eq(e);s&&(b[0]=q.call(this,e,f.html())),Ha(f,b,c,d)});if(m&&(e=oa(b,a[0].ownerDocument,!1,a,d),f=e.firstChild,1===e.childNodes.length&&(e=f),f||d)){for(h=r.map(la(e,"script"),Da),i=h.length;m>l;l++)j=e,l!==n&&(j=r.clone(j,!0,!0),i&&r.merge(h,la(j,"script"))),c.call(a[l],j,l);if(i)for(k=h[h.length-1].ownerDocument,r.map(h,Ea),l=0;i>l;l++)j=h[l],ja.test(j.type||"")&&!V.access(j,"globalEval")&&r.contains(k,j)&&(j.src?r._evalUrl&&r._evalUrl(j.src):p(j.textContent.replace(Ba,""),k))}return a}function Ia(a,b,c){for(var d,e=b?r.filter(b,a):a,f=0;null!=(d=e[f]);f++)c||1!==d.nodeType||r.cleanData(la(d)),d.parentNode&&(c&&r.contains(d.ownerDocument,d)&&ma(la(d,"script")),d.parentNode.removeChild(d));return a}r.extend({htmlPrefilter:function(a){return a.replace(xa,"<$1></$2>")},clone:function(a,b,c){var d,e,f,g,h=a.cloneNode(!0),i=r.contains(a.ownerDocument,a);if(!(o.noCloneChecked||1!==a.nodeType&&11!==a.nodeType||r.isXMLDoc(a)))for(g=la(h),f=la(a),d=0,e=f.length;e>d;d++)Ga(f[d],g[d]);if(b)if(c)for(f=f||la(a),g=g||la(h),d=0,e=f.length;e>d;d++)Fa(f[d],g[d]);else Fa(a,h);return g=la(h,"script"),g.length>0&&ma(g,!i&&la(a,"script")),h},cleanData:function(a){for(var b,c,d,e=r.event.special,f=0;void 0!==(c=a[f]);f++)if(T(c)){if(b=c[V.expando]){if(b.events)for(d in b.events)e[d]?r.event.remove(c,d):r.removeEvent(c,d,b.handle);c[V.expando]=void 0}c[W.expando]&&(c[W.expando]=void 0)}}}),r.fn.extend({detach:function(a){return Ia(this,a,!0)},remove:function(a){return Ia(this,a)},text:function(a){return S(this,function(a){return void 0===a?r.text(this):this.empty().each(function(){1!==this.nodeType&&11!==this.nodeType&&9!==this.nodeType||(this.textContent=a)})},null,a,arguments.length)},append:function(){return Ha(this,arguments,function(a){if(1===this.nodeType||11===this.nodeType||9===this.nodeType){var b=Ca(this,a);b.appendChild(a)}})},prepend:function(){return Ha(this,arguments,function(a){if(1===this.nodeType||11===this.nodeType||9===this.nodeType){var b=Ca(this,a);b.insertBefore(a,b.firstChild)}})},before:function(){return Ha(this,arguments,function(a){this.parentNode&&this.parentNode.insertBefore(a,this)})},after:function(){return Ha(this,arguments,function(a){this.parentNode&&this.parentNode.insertBefore(a,this.nextSibling)})},empty:function(){for(var a,b=0;null!=(a=this[b]);b++)1===a.nodeType&&(r.cleanData(la(a,!1)),a.textContent="");return this},clone:function(a,b){return a=null==a?!1:a,b=null==b?a:b,this.map(function(){return r.clone(this,a,b)})},html:function(a){return S(this,function(a){var b=this[0]||{},c=0,d=this.length;if(void 0===a&&1===b.nodeType)return b.innerHTML;if("string"==typeof a&&!ya.test(a)&&!ka[(ia.exec(a)||["",""])[1].toLowerCase()]){a=r.htmlPrefilter(a);try{for(;d>c;c++)b=this[c]||{},1===b.nodeType&&(r.cleanData(la(b,!1)),b.innerHTML=a);b=0}catch(e){}}b&&this.empty().append(a)},null,a,arguments.length)},replaceWith:function(){var a=[];return Ha(this,arguments,function(b){var c=this.parentNode;r.inArray(this,a)<0&&(r.cleanData(la(this)),c&&c.replaceChild(b,this))},a)}}),r.each({appendTo:"append",prependTo:"prepend",insertBefore:"before",insertAfter:"after",replaceAll:"replaceWith"},function(a,b){r.fn[a]=function(a){for(var c,d=[],e=r(a),f=e.length-1,g=0;f>=g;g++)c=g===f?this:this.clone(!0),r(e[g])[b](c),h.apply(d,c.get());return this.pushStack(d)}});var Ja=/^margin/,Ka=new RegExp("^("+$+")(?!px)[a-z%]+$","i"),La=function(b){var c=b.ownerDocument.defaultView;return c&&c.opener||(c=a),c.getComputedStyle(b)};!function(){function b(){if(i){i.style.cssText="box-sizing:border-box;position:relative;display:block;margin:auto;border:1px;padding:1px;top:1%;width:50%",i.innerHTML="",pa.appendChild(h);var b=a.getComputedStyle(i);c="1%"!==b.top,g="2px"===b.marginLeft,e="4px"===b.width,i.style.marginRight="50%",f="4px"===b.marginRight,pa.removeChild(h),i=null}}var c,e,f,g,h=d.createElement("div"),i=d.createElement("div");i.style&&(i.style.backgroundClip="content-box",i.cloneNode(!0).style.backgroundClip="",o.clearCloneStyle="content-box"===i.style.backgroundClip,h.style.cssText="border:0;width:8px;height:0;top:0;left:-9999px;padding:0;margin-top:1px;position:absolute",h.appendChild(i),r.extend(o,{pixelPosition:function(){return b(),c},boxSizingReliable:function(){return b(),e},pixelMarginRight:function(){return b(),f},reliableMarginLeft:function(){return b(),g}}))}();function Ma(a,b,c){var d,e,f,g,h=a.style;return c=c||La(a),c&&(g=c.getPropertyValue(b)||c[b],""!==g||r.contains(a.ownerDocument,a)||(g=r.style(a,b)),!o.pixelMarginRight()&&Ka.test(g)&&Ja.test(b)&&(d=h.width,e=h.minWidth,f=h.maxWidth,h.minWidth=h.maxWidth=h.width=g,g=c.width,h.width=d,h.minWidth=e,h.maxWidth=f)),void 0!==g?g+"":g}function Na(a,b){return{get:function(){return a()?void delete this.get:(this.get=b).apply(this,arguments)}}}var Oa=/^(none|table(?!-c[ea]).+)/,Pa={position:"absolute",visibility:"hidden",display:"block"},Qa={letterSpacing:"0",fontWeight:"400"},Ra=["Webkit","Moz","ms"],Sa=d.createElement("div").style;function Ta(a){if(a in Sa)return a;var b=a[0].toUpperCase()+a.slice(1),c=Ra.length;while(c--)if(a=Ra[c]+b,a in Sa)return a}function Ua(a,b,c){var d=_.exec(b);return d?Math.max(0,d[2]-(c||0))+(d[3]||"px"):b}function Va(a,b,c,d,e){for(var f=c===(d?"border":"content")?4:"width"===b?1:0,g=0;4>f;f+=2)"margin"===c&&(g+=r.css(a,c+aa[f],!0,e)),d?("content"===c&&(g-=r.css(a,"padding"+aa[f],!0,e)),"margin"!==c&&(g-=r.css(a,"border"+aa[f]+"Width",!0,e))):(g+=r.css(a,"padding"+aa[f],!0,e),"padding"!==c&&(g+=r.css(a,"border"+aa[f]+"Width",!0,e)));return g}function Wa(a,b,c){var d,e=!0,f=La(a),g="border-box"===r.css(a,"boxSizing",!1,f);if(a.getClientRects().length&&(d=a.getBoundingClientRect()[b]),0>=d||null==d){if(d=Ma(a,b,f),(0>d||null==d)&&(d=a.style[b]),Ka.test(d))return d;e=g&&(o.boxSizingReliable()||d===a.style[b]),d=parseFloat(d)||0}return d+Va(a,b,c||(g?"border":"content"),e,f)+"px"}r.extend({cssHooks:{opacity:{get:function(a,b){if(b){var c=Ma(a,"opacity");return""===c?"1":c}}}},cssNumber:{animationIterationCount:!0,columnCount:!0,fillOpacity:!0,flexGrow:!0,flexShrink:!0,fontWeight:!0,lineHeight:!0,opacity:!0,order:!0,orphans:!0,widows:!0,zIndex:!0,zoom:!0},cssProps:{"float":"cssFloat"},style:function(a,b,c,d){if(a&&3!==a.nodeType&&8!==a.nodeType&&a.style){var e,f,g,h=r.camelCase(b),i=a.style;return b=r.cssProps[h]||(r.cssProps[h]=Ta(h)||h),g=r.cssHooks[b]||r.cssHooks[h],void 0===c?g&&"get"in g&&void 0!==(e=g.get(a,!1,d))?e:i[b]:(f=typeof c,"string"===f&&(e=_.exec(c))&&e[1]&&(c=da(a,b,e),f="number"),null!=c&&c===c&&("number"===f&&(c+=e&&e[3]||(r.cssNumber[h]?"":"px")),o.clearCloneStyle||""!==c||0!==b.indexOf("background")||(i[b]="inherit"),g&&"set"in g&&void 0===(c=g.set(a,c,d))||(i[b]=c)),void 0)}},css:function(a,b,c,d){var e,f,g,h=r.camelCase(b);return b=r.cssProps[h]||(r.cssProps[h]=Ta(h)||h),g=r.cssHooks[b]||r.cssHooks[h],g&&"get"in g&&(e=g.get(a,!0,c)),void 0===e&&(e=Ma(a,b,d)),"normal"===e&&b in Qa&&(e=Qa[b]),""===c||c?(f=parseFloat(e),c===!0||isFinite(f)?f||0:e):e}}),r.each(["height","width"],function(a,b){r.cssHooks[b]={get:function(a,c,d){return c?!Oa.test(r.css(a,"display"))||a.getClientRects().length&&a.getBoundingClientRect().width?Wa(a,b,d):ca(a,Pa,function(){return Wa(a,b,d)}):void 0},set:function(a,c,d){var e,f=d&&La(a),g=d&&Va(a,b,d,"border-box"===r.css(a,"boxSizing",!1,f),f);return g&&(e=_.exec(c))&&"px"!==(e[3]||"px")&&(a.style[b]=c,c=r.css(a,b)),Ua(a,c,g)}}}),r.cssHooks.marginLeft=Na(o.reliableMarginLeft,function(a,b){return b?(parseFloat(Ma(a,"marginLeft"))||a.getBoundingClientRect().left-ca(a,{marginLeft:0},function(){return a.getBoundingClientRect().left}))+"px":void 0}),r.each({margin:"",padding:"",border:"Width"},function(a,b){r.cssHooks[a+b]={expand:function(c){for(var d=0,e={},f="string"==typeof c?c.split(" "):[c];4>d;d++)e[a+aa[d]+b]=f[d]||f[d-2]||f[0];return e}},Ja.test(a)||(r.cssHooks[a+b].set=Ua)}),r.fn.extend({css:function(a,b){return S(this,function(a,b,c){var d,e,f={},g=0;if(r.isArray(b)){for(d=La(a),e=b.length;e>g;g++)f[b[g]]=r.css(a,b[g],!1,d);return f}return void 0!==c?r.style(a,b,c):r.css(a,b)},a,b,arguments.length>1)}});function Xa(a,b,c,d,e){return new Xa.prototype.init(a,b,c,d,e)}r.Tween=Xa,Xa.prototype={constructor:Xa,init:function(a,b,c,d,e,f){this.elem=a,this.prop=c,this.easing=e||r.easing._default,this.options=b,this.start=this.now=this.cur(),this.end=d,this.unit=f||(r.cssNumber[c]?"":"px")},cur:function(){var a=Xa.propHooks[this.prop];return a&&a.get?a.get(this):Xa.propHooks._default.get(this)},run:function(a){var b,c=Xa.propHooks[this.prop];return this.options.duration?this.pos=b=r.easing[this.easing](a,this.options.duration*a,0,1,this.options.duration):this.pos=b=a,this.now=(this.end-this.start)*b+this.start,this.options.step&&this.options.step.call(this.elem,this.now,this),c&&c.set?c.set(this):Xa.propHooks._default.set(this),this}},Xa.prototype.init.prototype=Xa.prototype,Xa.propHooks={_default:{get:function(a){var b;return 1!==a.elem.nodeType||null!=a.elem[a.prop]&&null==a.elem.style[a.prop]?a.elem[a.prop]:(b=r.css(a.elem,a.prop,""),b&&"auto"!==b?b:0)},set:function(a){r.fx.step[a.prop]?r.fx.step[a.prop](a):1!==a.elem.nodeType||null==a.elem.style[r.cssProps[a.prop]]&&!r.cssHooks[a.prop]?a.elem[a.prop]=a.now:r.style(a.elem,a.prop,a.now+a.unit)}}},Xa.propHooks.scrollTop=Xa.propHooks.scrollLeft={set:function(a){a.elem.nodeType&&a.elem.parentNode&&(a.elem[a.prop]=a.now)}},r.easing={linear:function(a){return a},swing:function(a){return.5-Math.cos(a*Math.PI)/2},_default:"swing"},r.fx=Xa.prototype.init,r.fx.step={};var Ya,Za,$a=/^(?:toggle|show|hide)$/,_a=/queueHooks$/;function ab(){Za&&(a.requestAnimationFrame(ab),r.fx.tick())}function bb(){return a.setTimeout(function(){Ya=void 0}),Ya=r.now()}function cb(a,b){var c,d=0,e={height:a};for(b=b?1:0;4>d;d+=2-b)c=aa[d],e["margin"+c]=e["padding"+c]=a;return b&&(e.opacity=e.width=a),e}function db(a,b,c){for(var d,e=(gb.tweeners[b]||[]).concat(gb.tweeners["*"]),f=0,g=e.length;g>f;f++)if(d=e[f].call(c,b,a))return d}function eb(a,b,c){var d,e,f,g,h,i,j,k,l="width"in b||"height"in b,m=this,n={},o=a.style,p=a.nodeType&&ba(a),q=V.get(a,"fxshow");c.queue||(g=r._queueHooks(a,"fx"),null==g.unqueued&&(g.unqueued=0,h=g.empty.fire,g.empty.fire=function(){g.unqueued||h()}),g.unqueued++,m.always(function(){m.always(function(){g.unqueued--,r.queue(a,"fx").length||g.empty.fire()})}));for(d in b)if(e=b[d],$a.test(e)){if(delete b[d],f=f||"toggle"===e,e===(p?"hide":"show")){if("show"!==e||!q||void 0===q[d])continue;p=!0}n[d]=q&&q[d]||r.style(a,d)}if(i=!r.isEmptyObject(b),i||!r.isEmptyObject(n)){l&&1===a.nodeType&&(c.overflow=[o.overflow,o.overflowX,o.overflowY],j=q&&q.display,null==j&&(j=V.get(a,"display")),k=r.css(a,"display"),"none"===k&&(j?k=j:(ga([a],!0),j=a.style.display||j,k=r.css(a,"display"),ga([a]))),("inline"===k||"inline-block"===k&&null!=j)&&"none"===r.css(a,"float")&&(i||(m.done(function(){o.display=j}),null==j&&(k=o.display,j="none"===k?"":k)),o.display="inline-block")),c.overflow&&(o.overflow="hidden",m.always(function(){o.overflow=c.overflow[0],o.overflowX=c.overflow[1],o.overflowY=c.overflow[2]})),i=!1;for(d in n)i||(q?"hidden"in q&&(p=q.hidden):q=V.access(a,"fxshow",{display:j}),f&&(q.hidden=!p),p&&ga([a],!0),m.done(function(){p||ga([a]),V.remove(a,"fxshow");for(d in n)r.style(a,d,n[d])})),i=db(p?q[d]:0,d,m),d in q||(q[d]=i.start,p&&(i.end=i.start,i.start=0))}}function fb(a,b){var c,d,e,f,g;for(c in a)if(d=r.camelCase(c),e=b[d],f=a[c],r.isArray(f)&&(e=f[1],f=a[c]=f[0]),c!==d&&(a[d]=f,delete a[c]),g=r.cssHooks[d],g&&"expand"in g){f=g.expand(f),delete a[d];for(c in f)c in a||(a[c]=f[c],b[c]=e)}else b[d]=e}function gb(a,b,c){var d,e,f=0,g=gb.prefilters.length,h=r.Deferred().always(function(){delete i.elem}),i=function(){if(e)return!1;for(var b=Ya||bb(),c=Math.max(0,j.startTime+j.duration-b),d=c/j.duration||0,f=1-d,g=0,i=j.tweens.length;i>g;g++)j.tweens[g].run(f);return h.notifyWith(a,[j,f,c]),1>f&&i?c:(h.resolveWith(a,[j]),!1)},j=h.promise({elem:a,props:r.extend({},b),opts:r.extend(!0,{specialEasing:{},easing:r.easing._default},c),originalProperties:b,originalOptions:c,startTime:Ya||bb(),duration:c.duration,tweens:[],createTween:function(b,c){var d=r.Tween(a,j.opts,b,c,j.opts.specialEasing[b]||j.opts.easing);return j.tweens.push(d),d},stop:function(b){var c=0,d=b?j.tweens.length:0;if(e)return this;for(e=!0;d>c;c++)j.tweens[c].run(1);return b?(h.notifyWith(a,[j,1,0]),h.resolveWith(a,[j,b])):h.rejectWith(a,[j,b]),this}}),k=j.props;for(fb(k,j.opts.specialEasing);g>f;f++)if(d=gb.prefilters[f].call(j,a,k,j.opts))return r.isFunction(d.stop)&&(r._queueHooks(j.elem,j.opts.queue).stop=r.proxy(d.stop,d)),d;return r.map(k,db,j),r.isFunction(j.opts.start)&&j.opts.start.call(a,j),r.fx.timer(r.extend(i,{elem:a,anim:j,queue:j.opts.queue})),j.progress(j.opts.progress).done(j.opts.done,j.opts.complete).fail(j.opts.fail).always(j.opts.always)}r.Animation=r.extend(gb,{tweeners:{"*":[function(a,b){var c=this.createTween(a,b);return da(c.elem,a,_.exec(b),c),c}]},tweener:function(a,b){r.isFunction(a)?(b=a,a=["*"]):a=a.match(K);for(var c,d=0,e=a.length;e>d;d++)c=a[d],gb.tweeners[c]=gb.tweeners[c]||[],gb.tweeners[c].unshift(b)},prefilters:[eb],prefilter:function(a,b){b?gb.prefilters.unshift(a):gb.prefilters.push(a)}}),r.speed=function(a,b,c){var e=a&&"object"==typeof a?r.extend({},a):{complete:c||!c&&b||r.isFunction(a)&&a,duration:a,easing:c&&b||b&&!r.isFunction(b)&&b};return r.fx.off||d.hidden?e.duration=0:e.duration="number"==typeof e.duration?e.duration:e.duration in r.fx.speeds?r.fx.speeds[e.duration]:r.fx.speeds._default,null!=e.queue&&e.queue!==!0||(e.queue="fx"),e.old=e.complete,e.complete=function(){r.isFunction(e.old)&&e.old.call(this),e.queue&&r.dequeue(this,e.queue)},e},r.fn.extend({fadeTo:function(a,b,c,d){return this.filter(ba).css("opacity",0).show().end().animate({opacity:b},a,c,d)},animate:function(a,b,c,d){var e=r.isEmptyObject(a),f=r.speed(b,c,d),g=function(){var b=gb(this,r.extend({},a),f);(e||V.get(this,"finish"))&&b.stop(!0)};return g.finish=g,e||f.queue===!1?this.each(g):this.queue(f.queue,g)},stop:function(a,b,c){var d=function(a){var b=a.stop;delete a.stop,b(c)};return"string"!=typeof a&&(c=b,b=a,a=void 0),b&&a!==!1&&this.queue(a||"fx",[]),this.each(function(){var b=!0,e=null!=a&&a+"queueHooks",f=r.timers,g=V.get(this);if(e)g[e]&&g[e].stop&&d(g[e]);else for(e in g)g[e]&&g[e].stop&&_a.test(e)&&d(g[e]);for(e=f.length;e--;)f[e].elem!==this||null!=a&&f[e].queue!==a||(f[e].anim.stop(c),b=!1,f.splice(e,1));!b&&c||r.dequeue(this,a)})},finish:function(a){return a!==!1&&(a=a||"fx"),this.each(function(){var b,c=V.get(this),d=c[a+"queue"],e=c[a+"queueHooks"],f=r.timers,g=d?d.length:0;for(c.finish=!0,r.queue(this,a,[]),e&&e.stop&&e.stop.call(this,!0),b=f.length;b--;)f[b].elem===this&&f[b].queue===a&&(f[b].anim.stop(!0),f.splice(b,1));for(b=0;g>b;b++)d[b]&&d[b].finish&&d[b].finish.call(this);delete c.finish})}}),r.each(["toggle","show","hide"],function(a,b){var c=r.fn[b];r.fn[b]=function(a,d,e){return null==a||"boolean"==typeof a?c.apply(this,arguments):this.animate(cb(b,!0),a,d,e)}}),r.each({slideDown:cb("show"),slideUp:cb("hide"),slideToggle:cb("toggle"),fadeIn:{opacity:"show"},fadeOut:{opacity:"hide"},fadeToggle:{opacity:"toggle"}},function(a,b){r.fn[a]=function(a,c,d){return this.animate(b,a,c,d)}}),r.timers=[],r.fx.tick=function(){var a,b=0,c=r.timers;for(Ya=r.now();b<c.length;b++)a=c[b],a()||c[b]!==a||c.splice(b--,1);c.length||r.fx.stop(),Ya=void 0},r.fx.timer=function(a){r.timers.push(a),a()?r.fx.start():r.timers.pop()},r.fx.interval=13,r.fx.start=function(){Za||(Za=a.requestAnimationFrame?a.requestAnimationFrame(ab):a.setInterval(r.fx.tick,r.fx.interval))},r.fx.stop=function(){a.cancelAnimationFrame?a.cancelAnimationFrame(Za):a.clearInterval(Za),Za=null},r.fx.speeds={slow:600,fast:200,_default:400},r.fn.delay=function(b,c){return b=r.fx?r.fx.speeds[b]||b:b,c=c||"fx",this.queue(c,function(c,d){var e=a.setTimeout(c,b);d.stop=function(){a.clearTimeout(e)}})},function(){var a=d.createElement("input"),b=d.createElement("select"),c=b.appendChild(d.createElement("option"));a.type="checkbox",o.checkOn=""!==a.value,o.optSelected=c.selected,a=d.createElement("input"),a.value="t",a.type="radio",o.radioValue="t"===a.value}();var hb,ib=r.expr.attrHandle;r.fn.extend({attr:function(a,b){return S(this,r.attr,a,b,arguments.length>1)},removeAttr:function(a){return this.each(function(){r.removeAttr(this,a)})}}),r.extend({attr:function(a,b,c){var d,e,f=a.nodeType;if(3!==f&&8!==f&&2!==f)return"undefined"==typeof a.getAttribute?r.prop(a,b,c):(1===f&&r.isXMLDoc(a)||(e=r.attrHooks[b.toLowerCase()]||(r.expr.match.bool.test(b)?hb:void 0)),void 0!==c?null===c?void r.removeAttr(a,b):e&&"set"in e&&void 0!==(d=e.set(a,c,b))?d:(a.setAttribute(b,c+""),c):e&&"get"in e&&null!==(d=e.get(a,b))?d:(d=r.find.attr(a,b),null==d?void 0:d))},attrHooks:{type:{set:function(a,b){if(!o.radioValue&&"radio"===b&&r.nodeName(a,"input")){var c=a.value;return a.setAttribute("type",b),c&&(a.value=c),b}}}},removeAttr:function(a,b){var c,d=0,e=b&&b.match(K);if(e&&1===a.nodeType)while(c=e[d++])a.removeAttribute(c);
}}),hb={set:function(a,b,c){return b===!1?r.removeAttr(a,c):a.setAttribute(c,c),c}},r.each(r.expr.match.bool.source.match(/\w+/g),function(a,b){var c=ib[b]||r.find.attr;ib[b]=function(a,b,d){var e,f,g=b.toLowerCase();return d||(f=ib[g],ib[g]=e,e=null!=c(a,b,d)?g:null,ib[g]=f),e}});var jb=/^(?:input|select|textarea|button)$/i,kb=/^(?:a|area)$/i;r.fn.extend({prop:function(a,b){return S(this,r.prop,a,b,arguments.length>1)},removeProp:function(a){return this.each(function(){delete this[r.propFix[a]||a]})}}),r.extend({prop:function(a,b,c){var d,e,f=a.nodeType;if(3!==f&&8!==f&&2!==f)return 1===f&&r.isXMLDoc(a)||(b=r.propFix[b]||b,e=r.propHooks[b]),void 0!==c?e&&"set"in e&&void 0!==(d=e.set(a,c,b))?d:a[b]=c:e&&"get"in e&&null!==(d=e.get(a,b))?d:a[b]},propHooks:{tabIndex:{get:function(a){var b=r.find.attr(a,"tabindex");return b?parseInt(b,10):jb.test(a.nodeName)||kb.test(a.nodeName)&&a.href?0:-1}}},propFix:{"for":"htmlFor","class":"className"}}),o.optSelected||(r.propHooks.selected={get:function(a){var b=a.parentNode;return b&&b.parentNode&&b.parentNode.selectedIndex,null},set:function(a){var b=a.parentNode;b&&(b.selectedIndex,b.parentNode&&b.parentNode.selectedIndex)}}),r.each(["tabIndex","readOnly","maxLength","cellSpacing","cellPadding","rowSpan","colSpan","useMap","frameBorder","contentEditable"],function(){r.propFix[this.toLowerCase()]=this});var lb=/[\t\r\n\f]/g;function mb(a){return a.getAttribute&&a.getAttribute("class")||""}r.fn.extend({addClass:function(a){var b,c,d,e,f,g,h,i=0;if(r.isFunction(a))return this.each(function(b){r(this).addClass(a.call(this,b,mb(this)))});if("string"==typeof a&&a){b=a.match(K)||[];while(c=this[i++])if(e=mb(c),d=1===c.nodeType&&(" "+e+" ").replace(lb," ")){g=0;while(f=b[g++])d.indexOf(" "+f+" ")<0&&(d+=f+" ");h=r.trim(d),e!==h&&c.setAttribute("class",h)}}return this},removeClass:function(a){var b,c,d,e,f,g,h,i=0;if(r.isFunction(a))return this.each(function(b){r(this).removeClass(a.call(this,b,mb(this)))});if(!arguments.length)return this.attr("class","");if("string"==typeof a&&a){b=a.match(K)||[];while(c=this[i++])if(e=mb(c),d=1===c.nodeType&&(" "+e+" ").replace(lb," ")){g=0;while(f=b[g++])while(d.indexOf(" "+f+" ")>-1)d=d.replace(" "+f+" "," ");h=r.trim(d),e!==h&&c.setAttribute("class",h)}}return this},toggleClass:function(a,b){var c=typeof a;return"boolean"==typeof b&&"string"===c?b?this.addClass(a):this.removeClass(a):r.isFunction(a)?this.each(function(c){r(this).toggleClass(a.call(this,c,mb(this),b),b)}):this.each(function(){var b,d,e,f;if("string"===c){d=0,e=r(this),f=a.match(K)||[];while(b=f[d++])e.hasClass(b)?e.removeClass(b):e.addClass(b)}else void 0!==a&&"boolean"!==c||(b=mb(this),b&&V.set(this,"__className__",b),this.setAttribute&&this.setAttribute("class",b||a===!1?"":V.get(this,"__className__")||""))})},hasClass:function(a){var b,c,d=0;b=" "+a+" ";while(c=this[d++])if(1===c.nodeType&&(" "+mb(c)+" ").replace(lb," ").indexOf(b)>-1)return!0;return!1}});var nb=/\r/g,ob=/[\x20\t\r\n\f]+/g;r.fn.extend({val:function(a){var b,c,d,e=this[0];{if(arguments.length)return d=r.isFunction(a),this.each(function(c){var e;1===this.nodeType&&(e=d?a.call(this,c,r(this).val()):a,null==e?e="":"number"==typeof e?e+="":r.isArray(e)&&(e=r.map(e,function(a){return null==a?"":a+""})),b=r.valHooks[this.type]||r.valHooks[this.nodeName.toLowerCase()],b&&"set"in b&&void 0!==b.set(this,e,"value")||(this.value=e))});if(e)return b=r.valHooks[e.type]||r.valHooks[e.nodeName.toLowerCase()],b&&"get"in b&&void 0!==(c=b.get(e,"value"))?c:(c=e.value,"string"==typeof c?c.replace(nb,""):null==c?"":c)}}}),r.extend({valHooks:{option:{get:function(a){var b=r.find.attr(a,"value");return null!=b?b:r.trim(r.text(a)).replace(ob," ")}},select:{get:function(a){for(var b,c,d=a.options,e=a.selectedIndex,f="select-one"===a.type,g=f?null:[],h=f?e+1:d.length,i=0>e?h:f?e:0;h>i;i++)if(c=d[i],(c.selected||i===e)&&!c.disabled&&(!c.parentNode.disabled||!r.nodeName(c.parentNode,"optgroup"))){if(b=r(c).val(),f)return b;g.push(b)}return g},set:function(a,b){var c,d,e=a.options,f=r.makeArray(b),g=e.length;while(g--)d=e[g],(d.selected=r.inArray(r.valHooks.option.get(d),f)>-1)&&(c=!0);return c||(a.selectedIndex=-1),f}}}}),r.each(["radio","checkbox"],function(){r.valHooks[this]={set:function(a,b){return r.isArray(b)?a.checked=r.inArray(r(a).val(),b)>-1:void 0}},o.checkOn||(r.valHooks[this].get=function(a){return null===a.getAttribute("value")?"on":a.value})});var pb=/^(?:focusinfocus|focusoutblur)$/;r.extend(r.event,{trigger:function(b,c,e,f){var g,h,i,j,k,m,n,o=[e||d],p=l.call(b,"type")?b.type:b,q=l.call(b,"namespace")?b.namespace.split("."):[];if(h=i=e=e||d,3!==e.nodeType&&8!==e.nodeType&&!pb.test(p+r.event.triggered)&&(p.indexOf(".")>-1&&(q=p.split("."),p=q.shift(),q.sort()),k=p.indexOf(":")<0&&"on"+p,b=b[r.expando]?b:new r.Event(p,"object"==typeof b&&b),b.isTrigger=f?2:3,b.namespace=q.join("."),b.rnamespace=b.namespace?new RegExp("(^|\\.)"+q.join("\\.(?:.*\\.|)")+"(\\.|$)"):null,b.result=void 0,b.target||(b.target=e),c=null==c?[b]:r.makeArray(c,[b]),n=r.event.special[p]||{},f||!n.trigger||n.trigger.apply(e,c)!==!1)){if(!f&&!n.noBubble&&!r.isWindow(e)){for(j=n.delegateType||p,pb.test(j+p)||(h=h.parentNode);h;h=h.parentNode)o.push(h),i=h;i===(e.ownerDocument||d)&&o.push(i.defaultView||i.parentWindow||a)}g=0;while((h=o[g++])&&!b.isPropagationStopped())b.type=g>1?j:n.bindType||p,m=(V.get(h,"events")||{})[b.type]&&V.get(h,"handle"),m&&m.apply(h,c),m=k&&h[k],m&&m.apply&&T(h)&&(b.result=m.apply(h,c),b.result===!1&&b.preventDefault());return b.type=p,f||b.isDefaultPrevented()||n._default&&n._default.apply(o.pop(),c)!==!1||!T(e)||k&&r.isFunction(e[p])&&!r.isWindow(e)&&(i=e[k],i&&(e[k]=null),r.event.triggered=p,e[p](),r.event.triggered=void 0,i&&(e[k]=i)),b.result}},simulate:function(a,b,c){var d=r.extend(new r.Event,c,{type:a,isSimulated:!0});r.event.trigger(d,null,b)}}),r.fn.extend({trigger:function(a,b){return this.each(function(){r.event.trigger(a,b,this)})},triggerHandler:function(a,b){var c=this[0];return c?r.event.trigger(a,b,c,!0):void 0}}),r.each("blur focus focusin focusout resize scroll click dblclick mousedown mouseup mousemove mouseover mouseout mouseenter mouseleave change select submit keydown keypress keyup contextmenu".split(" "),function(a,b){r.fn[b]=function(a,c){return arguments.length>0?this.on(b,null,a,c):this.trigger(b)}}),r.fn.extend({hover:function(a,b){return this.mouseenter(a).mouseleave(b||a)}}),o.focusin="onfocusin"in a,o.focusin||r.each({focus:"focusin",blur:"focusout"},function(a,b){var c=function(a){r.event.simulate(b,a.target,r.event.fix(a))};r.event.special[b]={setup:function(){var d=this.ownerDocument||this,e=V.access(d,b);e||d.addEventListener(a,c,!0),V.access(d,b,(e||0)+1)},teardown:function(){var d=this.ownerDocument||this,e=V.access(d,b)-1;e?V.access(d,b,e):(d.removeEventListener(a,c,!0),V.remove(d,b))}}});var qb=a.location,rb=r.now(),sb=/\?/;r.parseXML=function(b){var c;if(!b||"string"!=typeof b)return null;try{c=(new a.DOMParser).parseFromString(b,"text/xml")}catch(d){c=void 0}return c&&!c.getElementsByTagName("parsererror").length||r.error("Invalid XML: "+b),c};var tb=/\[\]$/,ub=/\r?\n/g,vb=/^(?:submit|button|image|reset|file)$/i,wb=/^(?:input|select|textarea|keygen)/i;function xb(a,b,c,d){var e;if(r.isArray(b))r.each(b,function(b,e){c||tb.test(a)?d(a,e):xb(a+"["+("object"==typeof e&&null!=e?b:"")+"]",e,c,d)});else if(c||"object"!==r.type(b))d(a,b);else for(e in b)xb(a+"["+e+"]",b[e],c,d)}r.param=function(a,b){var c,d=[],e=function(a,b){var c=r.isFunction(b)?b():b;d[d.length]=encodeURIComponent(a)+"="+encodeURIComponent(null==c?"":c)};if(r.isArray(a)||a.jquery&&!r.isPlainObject(a))r.each(a,function(){e(this.name,this.value)});else for(c in a)xb(c,a[c],b,e);return d.join("&")},r.fn.extend({serialize:function(){return r.param(this.serializeArray())},serializeArray:function(){return this.map(function(){var a=r.prop(this,"elements");return a?r.makeArray(a):this}).filter(function(){var a=this.type;return this.name&&!r(this).is(":disabled")&&wb.test(this.nodeName)&&!vb.test(a)&&(this.checked||!ha.test(a))}).map(function(a,b){var c=r(this).val();return null==c?null:r.isArray(c)?r.map(c,function(a){return{name:b.name,value:a.replace(ub,"\r\n")}}):{name:b.name,value:c.replace(ub,"\r\n")}}).get()}});var yb=/%20/g,zb=/#.*$/,Ab=/([?&])_=[^&]*/,Bb=/^(.*?):[ \t]*([^\r\n]*)$/gm,Cb=/^(?:about|app|app-storage|.+-extension|file|res|widget):$/,Db=/^(?:GET|HEAD)$/,Eb=/^\/\//,Fb={},Gb={},Hb="*/".concat("*"),Ib=d.createElement("a");Ib.href=qb.href;function Jb(a){return function(b,c){"string"!=typeof b&&(c=b,b="*");var d,e=0,f=b.toLowerCase().match(K)||[];if(r.isFunction(c))while(d=f[e++])"+"===d[0]?(d=d.slice(1)||"*",(a[d]=a[d]||[]).unshift(c)):(a[d]=a[d]||[]).push(c)}}function Kb(a,b,c,d){var e={},f=a===Gb;function g(h){var i;return e[h]=!0,r.each(a[h]||[],function(a,h){var j=h(b,c,d);return"string"!=typeof j||f||e[j]?f?!(i=j):void 0:(b.dataTypes.unshift(j),g(j),!1)}),i}return g(b.dataTypes[0])||!e["*"]&&g("*")}function Lb(a,b){var c,d,e=r.ajaxSettings.flatOptions||{};for(c in b)void 0!==b[c]&&((e[c]?a:d||(d={}))[c]=b[c]);return d&&r.extend(!0,a,d),a}function Mb(a,b,c){var d,e,f,g,h=a.contents,i=a.dataTypes;while("*"===i[0])i.shift(),void 0===d&&(d=a.mimeType||b.getResponseHeader("Content-Type"));if(d)for(e in h)if(h[e]&&h[e].test(d)){i.unshift(e);break}if(i[0]in c)f=i[0];else{for(e in c){if(!i[0]||a.converters[e+" "+i[0]]){f=e;break}g||(g=e)}f=f||g}return f?(f!==i[0]&&i.unshift(f),c[f]):void 0}function Nb(a,b,c,d){var e,f,g,h,i,j={},k=a.dataTypes.slice();if(k[1])for(g in a.converters)j[g.toLowerCase()]=a.converters[g];f=k.shift();while(f)if(a.responseFields[f]&&(c[a.responseFields[f]]=b),!i&&d&&a.dataFilter&&(b=a.dataFilter(b,a.dataType)),i=f,f=k.shift())if("*"===f)f=i;else if("*"!==i&&i!==f){if(g=j[i+" "+f]||j["* "+f],!g)for(e in j)if(h=e.split(" "),h[1]===f&&(g=j[i+" "+h[0]]||j["* "+h[0]])){g===!0?g=j[e]:j[e]!==!0&&(f=h[0],k.unshift(h[1]));break}if(g!==!0)if(g&&a["throws"])b=g(b);else try{b=g(b)}catch(l){return{state:"parsererror",error:g?l:"No conversion from "+i+" to "+f}}}return{state:"success",data:b}}r.extend({active:0,lastModified:{},etag:{},ajaxSettings:{url:qb.href,type:"GET",isLocal:Cb.test(qb.protocol),global:!0,processData:!0,async:!0,contentType:"application/x-www-form-urlencoded; charset=UTF-8",accepts:{"*":Hb,text:"text/plain",html:"text/html",xml:"application/xml, text/xml",json:"application/json, text/javascript"},contents:{xml:/\bxml\b/,html:/\bhtml/,json:/\bjson\b/},responseFields:{xml:"responseXML",text:"responseText",json:"responseJSON"},converters:{"* text":String,"text html":!0,"text json":JSON.parse,"text xml":r.parseXML},flatOptions:{url:!0,context:!0}},ajaxSetup:function(a,b){return b?Lb(Lb(a,r.ajaxSettings),b):Lb(r.ajaxSettings,a)},ajaxPrefilter:Jb(Fb),ajaxTransport:Jb(Gb),ajax:function(b,c){"object"==typeof b&&(c=b,b=void 0),c=c||{};var e,f,g,h,i,j,k,l,m,n,o=r.ajaxSetup({},c),p=o.context||o,q=o.context&&(p.nodeType||p.jquery)?r(p):r.event,s=r.Deferred(),t=r.Callbacks("once memory"),u=o.statusCode||{},v={},w={},x="canceled",y={readyState:0,getResponseHeader:function(a){var b;if(k){if(!h){h={};while(b=Bb.exec(g))h[b[1].toLowerCase()]=b[2]}b=h[a.toLowerCase()]}return null==b?null:b},getAllResponseHeaders:function(){return k?g:null},setRequestHeader:function(a,b){return null==k&&(a=w[a.toLowerCase()]=w[a.toLowerCase()]||a,v[a]=b),this},overrideMimeType:function(a){return null==k&&(o.mimeType=a),this},statusCode:function(a){var b;if(a)if(k)y.always(a[y.status]);else for(b in a)u[b]=[u[b],a[b]];return this},abort:function(a){var b=a||x;return e&&e.abort(b),A(0,b),this}};if(s.promise(y),o.url=((b||o.url||qb.href)+"").replace(Eb,qb.protocol+"//"),o.type=c.method||c.type||o.method||o.type,o.dataTypes=(o.dataType||"*").toLowerCase().match(K)||[""],null==o.crossDomain){j=d.createElement("a");try{j.href=o.url,j.href=j.href,o.crossDomain=Ib.protocol+"//"+Ib.host!=j.protocol+"//"+j.host}catch(z){o.crossDomain=!0}}if(o.data&&o.processData&&"string"!=typeof o.data&&(o.data=r.param(o.data,o.traditional)),Kb(Fb,o,c,y),k)return y;l=r.event&&o.global,l&&0===r.active++&&r.event.trigger("ajaxStart"),o.type=o.type.toUpperCase(),o.hasContent=!Db.test(o.type),f=o.url.replace(zb,""),o.hasContent?o.data&&o.processData&&0===(o.contentType||"").indexOf("application/x-www-form-urlencoded")&&(o.data=o.data.replace(yb,"+")):(n=o.url.slice(f.length),o.data&&(f+=(sb.test(f)?"&":"?")+o.data,delete o.data),o.cache===!1&&(f=f.replace(Ab,""),n=(sb.test(f)?"&":"?")+"_="+rb++ +n),o.url=f+n),o.ifModified&&(r.lastModified[f]&&y.setRequestHeader("If-Modified-Since",r.lastModified[f]),r.etag[f]&&y.setRequestHeader("If-None-Match",r.etag[f])),(o.data&&o.hasContent&&o.contentType!==!1||c.contentType)&&y.setRequestHeader("Content-Type",o.contentType),y.setRequestHeader("Accept",o.dataTypes[0]&&o.accepts[o.dataTypes[0]]?o.accepts[o.dataTypes[0]]+("*"!==o.dataTypes[0]?", "+Hb+"; q=0.01":""):o.accepts["*"]);for(m in o.headers)y.setRequestHeader(m,o.headers[m]);if(o.beforeSend&&(o.beforeSend.call(p,y,o)===!1||k))return y.abort();if(x="abort",t.add(o.complete),y.done(o.success),y.fail(o.error),e=Kb(Gb,o,c,y)){if(y.readyState=1,l&&q.trigger("ajaxSend",[y,o]),k)return y;o.async&&o.timeout>0&&(i=a.setTimeout(function(){y.abort("timeout")},o.timeout));try{k=!1,e.send(v,A)}catch(z){if(k)throw z;A(-1,z)}}else A(-1,"No Transport");function A(b,c,d,h){var j,m,n,v,w,x=c;k||(k=!0,i&&a.clearTimeout(i),e=void 0,g=h||"",y.readyState=b>0?4:0,j=b>=200&&300>b||304===b,d&&(v=Mb(o,y,d)),v=Nb(o,v,y,j),j?(o.ifModified&&(w=y.getResponseHeader("Last-Modified"),w&&(r.lastModified[f]=w),w=y.getResponseHeader("etag"),w&&(r.etag[f]=w)),204===b||"HEAD"===o.type?x="nocontent":304===b?x="notmodified":(x=v.state,m=v.data,n=v.error,j=!n)):(n=x,!b&&x||(x="error",0>b&&(b=0))),y.status=b,y.statusText=(c||x)+"",j?s.resolveWith(p,[m,x,y]):s.rejectWith(p,[y,x,n]),y.statusCode(u),u=void 0,l&&q.trigger(j?"ajaxSuccess":"ajaxError",[y,o,j?m:n]),t.fireWith(p,[y,x]),l&&(q.trigger("ajaxComplete",[y,o]),--r.active||r.event.trigger("ajaxStop")))}return y},getJSON:function(a,b,c){return r.get(a,b,c,"json")},getScript:function(a,b){return r.get(a,void 0,b,"script")}}),r.each(["get","post"],function(a,b){r[b]=function(a,c,d,e){return r.isFunction(c)&&(e=e||d,d=c,c=void 0),r.ajax(r.extend({url:a,type:b,dataType:e,data:c,success:d},r.isPlainObject(a)&&a))}}),r._evalUrl=function(a){return r.ajax({url:a,type:"GET",dataType:"script",cache:!0,async:!1,global:!1,"throws":!0})},r.fn.extend({wrapAll:function(a){var b;return this[0]&&(r.isFunction(a)&&(a=a.call(this[0])),b=r(a,this[0].ownerDocument).eq(0).clone(!0),this[0].parentNode&&b.insertBefore(this[0]),b.map(function(){var a=this;while(a.firstElementChild)a=a.firstElementChild;return a}).append(this)),this},wrapInner:function(a){return r.isFunction(a)?this.each(function(b){r(this).wrapInner(a.call(this,b))}):this.each(function(){var b=r(this),c=b.contents();c.length?c.wrapAll(a):b.append(a)})},wrap:function(a){var b=r.isFunction(a);return this.each(function(c){r(this).wrapAll(b?a.call(this,c):a)})},unwrap:function(a){return this.parent(a).not("body").each(function(){r(this).replaceWith(this.childNodes)}),this}}),r.expr.pseudos.hidden=function(a){return!r.expr.pseudos.visible(a)},r.expr.pseudos.visible=function(a){return!!(a.offsetWidth||a.offsetHeight||a.getClientRects().length)},r.ajaxSettings.xhr=function(){try{return new a.XMLHttpRequest}catch(b){}};var Ob={0:200,1223:204},Pb=r.ajaxSettings.xhr();o.cors=!!Pb&&"withCredentials"in Pb,o.ajax=Pb=!!Pb,r.ajaxTransport(function(b){var c,d;return o.cors||Pb&&!b.crossDomain?{send:function(e,f){var g,h=b.xhr();if(h.open(b.type,b.url,b.async,b.username,b.password),b.xhrFields)for(g in b.xhrFields)h[g]=b.xhrFields[g];b.mimeType&&h.overrideMimeType&&h.overrideMimeType(b.mimeType),b.crossDomain||e["X-Requested-With"]||(e["X-Requested-With"]="XMLHttpRequest");for(g in e)h.setRequestHeader(g,e[g]);c=function(a){return function(){c&&(c=d=h.onload=h.onerror=h.onabort=h.onreadystatechange=null,"abort"===a?h.abort():"error"===a?"number"!=typeof h.status?f(0,"error"):f(h.status,h.statusText):f(Ob[h.status]||h.status,h.statusText,"text"!==(h.responseType||"text")||"string"!=typeof h.responseText?{binary:h.response}:{text:h.responseText},h.getAllResponseHeaders()))}},h.onload=c(),d=h.onerror=c("error"),void 0!==h.onabort?h.onabort=d:h.onreadystatechange=function(){4===h.readyState&&a.setTimeout(function(){c&&d()})},c=c("abort");try{h.send(b.hasContent&&b.data||null)}catch(i){if(c)throw i}},abort:function(){c&&c()}}:void 0}),r.ajaxPrefilter(function(a){a.crossDomain&&(a.contents.script=!1)}),r.ajaxSetup({accepts:{script:"text/javascript, application/javascript, application/ecmascript, application/x-ecmascript"},contents:{script:/\b(?:java|ecma)script\b/},converters:{"text script":function(a){return r.globalEval(a),a}}}),r.ajaxPrefilter("script",function(a){void 0===a.cache&&(a.cache=!1),a.crossDomain&&(a.type="GET")}),r.ajaxTransport("script",function(a){if(a.crossDomain){var b,c;return{send:function(e,f){b=r("<script>").prop({charset:a.scriptCharset,src:a.url}).on("load error",c=function(a){b.remove(),c=null,a&&f("error"===a.type?404:200,a.type)}),d.head.appendChild(b[0])},abort:function(){c&&c()}}}});var Qb=[],Rb=/(=)\?(?=&|$)|\?\?/;r.ajaxSetup({jsonp:"callback",jsonpCallback:function(){var a=Qb.pop()||r.expando+"_"+rb++;return this[a]=!0,a}}),r.ajaxPrefilter("json jsonp",function(b,c,d){var e,f,g,h=b.jsonp!==!1&&(Rb.test(b.url)?"url":"string"==typeof b.data&&0===(b.contentType||"").indexOf("application/x-www-form-urlencoded")&&Rb.test(b.data)&&"data");return h||"jsonp"===b.dataTypes[0]?(e=b.jsonpCallback=r.isFunction(b.jsonpCallback)?b.jsonpCallback():b.jsonpCallback,h?b[h]=b[h].replace(Rb,"$1"+e):b.jsonp!==!1&&(b.url+=(sb.test(b.url)?"&":"?")+b.jsonp+"="+e),b.converters["script json"]=function(){return g||r.error(e+" was not called"),g[0]},b.dataTypes[0]="json",f=a[e],a[e]=function(){g=arguments},d.always(function(){void 0===f?r(a).removeProp(e):a[e]=f,b[e]&&(b.jsonpCallback=c.jsonpCallback,Qb.push(e)),g&&r.isFunction(f)&&f(g[0]),g=f=void 0}),"script"):void 0}),o.createHTMLDocument=function(){var a=d.implementation.createHTMLDocument("").body;return a.innerHTML="<form></form><form></form>",2===a.childNodes.length}(),r.parseHTML=function(a,b,c){if("string"!=typeof a)return[];"boolean"==typeof b&&(c=b,b=!1);var e,f,g;return b||(o.createHTMLDocument?(b=d.implementation.createHTMLDocument(""),e=b.createElement("base"),e.href=d.location.href,b.head.appendChild(e)):b=d),f=B.exec(a),g=!c&&[],f?[b.createElement(f[1])]:(f=oa([a],b,g),g&&g.length&&r(g).remove(),r.merge([],f.childNodes))},r.fn.load=function(a,b,c){var d,e,f,g=this,h=a.indexOf(" ");return h>-1&&(d=r.trim(a.slice(h)),a=a.slice(0,h)),r.isFunction(b)?(c=b,b=void 0):b&&"object"==typeof b&&(e="POST"),g.length>0&&r.ajax({url:a,type:e||"GET",dataType:"html",data:b}).done(function(a){f=arguments,g.html(d?r("<div>").append(r.parseHTML(a)).find(d):a)}).always(c&&function(a,b){g.each(function(){c.apply(this,f||[a.responseText,b,a])})}),this},r.each(["ajaxStart","ajaxStop","ajaxComplete","ajaxError","ajaxSuccess","ajaxSend"],function(a,b){r.fn[b]=function(a){return this.on(b,a)}}),r.expr.pseudos.animated=function(a){return r.grep(r.timers,function(b){return a===b.elem}).length};function Sb(a){return r.isWindow(a)?a:9===a.nodeType&&a.defaultView}r.offset={setOffset:function(a,b,c){var d,e,f,g,h,i,j,k=r.css(a,"position"),l=r(a),m={};"static"===k&&(a.style.position="relative"),h=l.offset(),f=r.css(a,"top"),i=r.css(a,"left"),j=("absolute"===k||"fixed"===k)&&(f+i).indexOf("auto")>-1,j?(d=l.position(),g=d.top,e=d.left):(g=parseFloat(f)||0,e=parseFloat(i)||0),r.isFunction(b)&&(b=b.call(a,c,r.extend({},h))),null!=b.top&&(m.top=b.top-h.top+g),null!=b.left&&(m.left=b.left-h.left+e),"using"in b?b.using.call(a,m):l.css(m)}},r.fn.extend({offset:function(a){if(arguments.length)return void 0===a?this:this.each(function(b){r.offset.setOffset(this,a,b)});var b,c,d,e,f=this[0];if(f)return f.getClientRects().length?(d=f.getBoundingClientRect(),d.width||d.height?(e=f.ownerDocument,c=Sb(e),b=e.documentElement,{top:d.top+c.pageYOffset-b.clientTop,left:d.left+c.pageXOffset-b.clientLeft}):d):{top:0,left:0}},position:function(){if(this[0]){var a,b,c=this[0],d={top:0,left:0};return"fixed"===r.css(c,"position")?b=c.getBoundingClientRect():(a=this.offsetParent(),b=this.offset(),r.nodeName(a[0],"html")||(d=a.offset()),d={top:d.top+r.css(a[0],"borderTopWidth",!0),left:d.left+r.css(a[0],"borderLeftWidth",!0)}),{top:b.top-d.top-r.css(c,"marginTop",!0),left:b.left-d.left-r.css(c,"marginLeft",!0)}}},offsetParent:function(){return this.map(function(){var a=this.offsetParent;while(a&&"static"===r.css(a,"position"))a=a.offsetParent;return a||pa})}}),r.each({scrollLeft:"pageXOffset",scrollTop:"pageYOffset"},function(a,b){var c="pageYOffset"===b;r.fn[a]=function(d){return S(this,function(a,d,e){var f=Sb(a);return void 0===e?f?f[b]:a[d]:void(f?f.scrollTo(c?f.pageXOffset:e,c?e:f.pageYOffset):a[d]=e)},a,d,arguments.length)}}),r.each(["top","left"],function(a,b){r.cssHooks[b]=Na(o.pixelPosition,function(a,c){return c?(c=Ma(a,b),Ka.test(c)?r(a).position()[b]+"px":c):void 0})}),r.each({Height:"height",Width:"width"},function(a,b){r.each({padding:"inner"+a,content:b,"":"outer"+a},function(c,d){r.fn[d]=function(e,f){var g=arguments.length&&(c||"boolean"!=typeof e),h=c||(e===!0||f===!0?"margin":"border");return S(this,function(b,c,e){var f;return r.isWindow(b)?0===d.indexOf("outer")?b["inner"+a]:b.document.documentElement["client"+a]:9===b.nodeType?(f=b.documentElement,Math.max(b.body["scroll"+a],f["scroll"+a],b.body["offset"+a],f["offset"+a],f["client"+a])):void 0===e?r.css(b,c,h):r.style(b,c,e,h)},b,g?e:void 0,g)}})}),r.fn.extend({bind:function(a,b,c){return this.on(a,null,b,c)},unbind:function(a,b){return this.off(a,null,b)},delegate:function(a,b,c,d){return this.on(b,a,c,d)},undelegate:function(a,b,c){return 1===arguments.length?this.off(a,"**"):this.off(b,a||"**",c)}}),r.parseJSON=JSON.parse,"function"==typeof define&&define.amd&&define("jquery",[],function(){return r});var Tb=a.jQuery,Ub=a.$;return r.noConflict=function(b){return a.$===r&&(a.$=Ub),b&&a.jQuery===r&&(a.jQuery=Tb),r},b||(a.jQuery=a.$=r),r});
</script><!-- LoadCSS: https://maxcdn.bootstrapcdn.com/font-awesome/4.4.0/css/font-awesome.min.css -->
<link rel="stylesheet" as="style" onload="this.onload=null;this.rel='stylesheet'" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.4.0/css/font-awesome.min.css"><!-- LoadCSS: https://www.lakopmaat.nl/Global/Files/Fonts/Google/Material-Icons/Material-Icons.css -->
<link rel="stylesheet" as="style" onload="this.onload=null;this.rel='stylesheet'" href="https://www.lakopmaat.nl/Global/Files/Fonts/Google/Material-Icons/Material-Icons.css"><!-- LoadCSS: /Plugins/bootstrap/3.3.7/css/bootstrap.min.css -->
<link rel="stylesheet" as="style" onload="this.onload=null;this.rel='stylesheet'" href="https://www.lakopmaat.nl/Plugins/bootstrap/3.3.7/css/bootstrap.min.css"><!-- LoadInlineCSS: website/Templates/Global/CSS/Bootstrap.overrides.css -->
<style>/** Node: web26 Source file: website/Templates/Global/CSS/Bootstrap.overrides.css */

.h1,.h2,.h3,.h4,.h5,.h6,h1,h2,h3,h4,h5,h6{font-weight:700}h1.header-page-title{display:inline}h1,h2{padding-top:0;padding-bottom:7px;font-size:14px}h1#AddressBar a,h1#AddressBar a:hover{font-weight:400}mark{background:none;margin:0;padding:0}@supports (display:contents){mark{display:contents}}img{border:0 none #000;margin:0;padding:0}hr{clear:both;margin-top:20px;margin-bottom:20px;width:98%}legend{font-weight:700;color:#606060;border:1px solid #a0a0a0;padding:0 .5em;font-size:11px;width:unset;margin-bottom:0}fieldset{margin-bottom:10px;min-width:inherit;box-sizing:border-box}.spacer-s{margin:10px 0}.spacer-sm{margin:15px 0}.spacer-m{margin:20px 0}.spacer-ml{margin:30px 0}.spacer-l{margin:40px 0}.spacer-s-top{margin-top:10px}.spacer-sm-top{margin-top:15px}.spacer-m-top{margin-top:20px}.spacer-ml-top{margin-top:30px}.spacer-l-top{margin-top:40px}.spacer-xl-top{margin-top:50px}.spacer-s-bottom{margin-bottom:10px}.spacer-sm-bottom{margin-bottom:15px}.spacer-m-bottom{margin-bottom:20px}.spacer-ml-bottom{margin-bottom:30px}.spacer-l-bottom{margin-bottom:40px}.spacer-xl-bottom{margin-bottom:50px}.spacer-xs-left{margin-left:5px}.spacer-s-left{margin-left:10px}.spacer-m-left{margin-left:15px}.spacer-l-left{margin-left:20px}.spacer-xs-right{margin-right:5px}.spacer-s-right{margin-right:10px}.spacer-m-right{margin-right:15px}.spacer-l-right{margin-right:20px}.btn-basic{padding:0 8px;margin-left:7px;border:1px solid #000;border-radius:2px;background:#fff;color:#000}.btn-basic[disabled]{-ms-filter:"progid:DXImageTransform.Microsoft.Alpha(Opacity=60)";filter:alpha(opacity=60);-moz-opacity:.6;-khtml-opacity:.6;opacity:.6;cursor:not-allowed}.clearfix:before,.clearfix:after,.container:before,.container:after,.container-fluid:before,.container-fluid:after,.row:before,.row:after,.form-horizontal .form-group:before,.form-horizontal .form-group:after,.btn-toolbar:before,.btn-toolbar:after,.btn-group-vertical>.btn-group:before,.btn-group-vertical>.btn-group:after,.nav:before,.nav:after,.navbar:before,.navbar:after,.navbar-header:before,.navbar-header:after,.navbar-collapse:before,.navbar-collapse:after,.pager:before,.pager:after,.panel-body:before,.panel-body:after,.modal-footer:before,.modal-footer:after{content:" ";display:table;height:0;line-height:0}.row:after,.form-group:after{clear:both}.bg-error{border:1px solid #a94442}.bg-danger{padding:10px;border:1px solid #a94442;display:block}.form-horizontal label{padding-top:7px;margin-top:0;margin-bottom:0;font-weight:700}.form-horizontal .form-control-static{padding-top:7px;margin:0 0 10px}.form-inline label{margin-top:0;margin-bottom:0;font-weight:700;display:inline-block}.form-inline .form-control-static{padding-top:7px;margin:0 0 10px;display:inline-block}input[type="text"].form-control,input[type="password"].form-control{width:100%;height:30px;border:1px solid #e8e8e8;padding:0 10px;-webkit-box-sizing:border-box;-moz-box-sizing:border-box;box-sizing:border-box;display:inline-block}textarea.form-control{width:100%;border:1px solid #e8e8e8;padding:10px;margin:0;-webkit-box-sizing:border-box;-moz-box-sizing:border-box;box-sizing:border-box;display:inline-block}select.form-control{padding:5px;border:1px solid #e8e8e8;width:100%;height:30px;line-height:30px}.clearfix{clear:both}.hidden{display:none}.show{display:block}.visible-xs{display:none}.img-responsive{max-width:100%}.text-center{text-align:center}.text-right{text-align:right}.text-left{text-align:left}.text-justify{text-align:justify}.help-text{font-size:11px;font-weight:700;color:maroon}.text-required{font-style:italic}.text-italic{font-style:italic}.text-bold{font-weight:700}.text-small{font-size:85%}.inline{display:inline-block}input[type="text"].form-control.orderfield-error{border:1px solid #c7254e}textarea.form-control.orderfield-error{border:1px solid #c7254e}.alert{font-weight:400;padding:15px;border:1px solid #fff0;border-radius:0;-webkit-box-sizing:border-box;-moz-box-sizing:border-box;box-sizing:border-box}.alert-success{color:#3c763d;background-color:#dff0d8;border-color:#d6e9c6}.alert-success a{color:#3c763d;font-weight:700}.alert-info{background-color:#d9edf7;border-color:#bce8f1;color:#31708f}.alert-info a{color:#31708f;font-weight:700}.alert-danger{color:#a94442;background-color:#f2dede;border-color:#ebccd1}.alert-danger a{color:#a94442;font-weight:700}.alert-warning{color:#8a6d3b;background-color:#fcf8e3;border-color:#faebcc}.alert-warning a{color:#8a6d3b;font-weight:700}input.form-ref{position:absolute;left:-9999px;opacity:0}</style><!-- LoadCSS: /Plugins/jQuery/css/website/jquery-ui-1.12.1.min.css -->
<link rel="stylesheet" as="style" onload="this.onload=null;this.rel='stylesheet'" href="https://www.lakopmaat.nl/Plugins/jQuery/css/website/jquery-ui-1.12.1.min.css"><!-- LoadCSS: /Plugins/slick/slick.css -->
<link rel="stylesheet" as="style" onload="this.onload=null;this.rel='stylesheet'" href="https://www.lakopmaat.nl/Global/Files/Temp/TemplateMinified/f2a4f5a5dfb6dade7b1ff33aa43096d7_slick.css"><!-- LoadCSS: Plugins/slick/slick-theme.css -->
<link rel="stylesheet" as="style" onload="this.onload=null;this.rel='stylesheet'" href="https://www.lakopmaat.nl/Global/Files/Temp/TemplateMinified/ec293e527f4d405daecc8fcd2a517be6_slick-theme.css"><!-- LoadCSS: /Plugins/Lightgallery-v1.7.2/dist/css/lightgallery.min.css -->
<link rel="stylesheet" as="style" onload="this.onload=null;this.rel='stylesheet'" href="https://www.lakopmaat.nl/Plugins/Lightgallery-v1.7.2/dist/css/lightgallery.min.css"><!-- LoadCSS: website/Templates/Global/CSS/Generic.css -->
<link rel="stylesheet" as="style" onload="this.onload=null;this.rel='stylesheet'" href="https://www.lakopmaat.nl/Global/Files/Temp/TemplateMinified/30534231b1f42be235fabfb2275d6a49_Generic.css"><!-- essential non-framework css --><!-- LoadInlineCSS: /Files/10/399000/399149/Oliver/Template.parsed_1.css -->
<style>/** Node: web26 Source file: /Files/10/399000/399149/Oliver/Template.parsed_1.css */

html{background-color:#FCFCFC}body{font-family:'Lato',sans-serif;color:#000;background-color:#FCFCFC;font-display:swap}ul.footer__items li i{width:13px}ul.footer__items li i:before{margin:auto}.HeaderToggle{border-radius:10px;border:2px solid #F6F5F5}.PageElement{margin:80px 0 0 0}@media (min-width:1280px){.container{width:1280px}}@media (max-width:991px){.PageElement{margin:40px 0 0 0}}input.removefromcart{margin:0;padding:0}.CookieBar{z-index:999;height:auto;border-bottom:none;background:#000}.CookieBarPermissionText,.CookieBarDisable{display:flex;align-items:center}.CookieBarPermissionText{font-size:14px;font-weight:400}.CookieBarButtonAccept,.CookieBarButtonReject{font-size:14px;font-weight:700;padding:8px 12px 8px 12px}.CookieBarButtonAccept{background-color:#FFCC01;border-color:#e6b800;color:#000}.CookieBarButtonReject{background-color:#FDF2C5;color:#000}.CookieBarButtonAccept:hover,.CookieBarButtonReject:hover{opacity:1}.CookieBarButtonAccept:hover{background-color:#e6b800;border-color:#FFCC01;color:#000}.CookieBarButtonReject:hover{background-color:#e6b800;border-color:#FDF2C5;color:#000}.CookieBarButtonDecline{margin-right:0}.CookieBarLinkDecline{margin-top:12px;font-size:14px}@media (max-width:991px){.CookieBarPermissionText{float:none}}img{border-radius:10px}.slick-initialized .slick-slide{outline:none}.slick-prev:before,.slick-next:before{opacity:.5}.slick-prev:before{content:url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMzIiIGhlaWdodD0iMzIiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGcgZmlsbD0ibm9uZSIgZmlsbC1ydWxlPSJldmVub2RkIj48Y2lyY2xlIGZpbGw9IiNGRkYiIGN4PSIxNiIgY3k9IjE2IiByPSIxNiIvPjxnIHN0cm9rZT0iIzEzMkEzMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBzdHJva2Utd2lkdGg9IjIiPjxwYXRoIGQ9Ik0xMy42IDExLjJMOC44IDE2bDQuOCA0LjhNMjMuMiAxNkg5LjZNOC44IDE2aC44Ii8+PC9nPjwvZz48L3N2Zz4=)}.slick-next:before{content:url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMzIiIGhlaWdodD0iMzIiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGcgZmlsbD0ibm9uZSIgZmlsbC1ydWxlPSJldmVub2RkIj48Y2lyY2xlIGZpbGw9IiNGRkYiIGN4PSIxNiIgY3k9IjE2IiByPSIxNiIvPjxnIHN0cm9rZT0iIzEzMkEzMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBzdHJva2Utd2lkdGg9IjIiPjxwYXRoIGQ9Ik0xOC40IDIwLjhsNC44LTQuOC00LjgtNC44TTguOCAxNmgxMy42TTIzLjIgMTZoLS44Ii8+PC9nPjwvZz48L3N2Zz4=)}.slick-prev,.slick-next{z-index:1;width:auto;height:80px!important}.slick-prev{left:12px!important}.slick-next{right:12px!important}@media (max-width:480px){.slick-prev{left:8px!important}.slick-next{right:8px!important}}.PageElement .slick-slide{height:auto!important}input{background-color:#F6F5F5;border:2px solid #fff0;border-radius:10px;height:40px;padding:0 8px 0 8px;outline:none;font-size:14px;line-height:20px;font-weight:400}input:hover,textarea:hover{cursor:pointer}input::placeholder,textarea::placeholder{font-size:14px;line-height:20px;font-weight:400;color:#8B8786}input[type="text"].form-control,input[type="password"].form-control{background-color:#F6F5F5;height:40px;outline:none;font-size:14px;line-height:20px;font-weight:400}.basket-product-amount-input{width:100%}input.form-control:hover{cursor:pointer}input.form-control::placeholder{font-size:14px;line-height:20px;font-weight:400;color:#8B8786}select{background-color:#F6F5F5;border:2px solid #fff0;border-radius:10px;height:40px;padding:0 16px 0 16px;outline:none;font-size:14px;line-height:20px;font-weight:400;appearance:none;-webkit-appearance:none;-moz-appearance:none;background-image:url("data:image/svg+xml;utf8,<svg fill='black' height='24' viewBox='0 0 24 24' width='24' xmlns='http://www.w3.org/2000/svg'><path d='M7 10l5 5 5-5z'/><path d='M0 0h24v24H0z' fill='none'/></svg>");background-repeat:no-repeat;background-position-x:98%;background-position-y:7px}select:hover{cursor:pointer}select.form-control{background-color:#F6F5F5;border:2px solid #fff0;border-radius:10px;height:40px;padding:0 16px 0 16px;outline:none;font-size:14px;line-height:20px;font-weight:400;-webkit-appearance:none;-moz-appearance:none;background-image:url("data:image/svg+xml;utf8,<svg fill='black' height='24' viewBox='0 0 24 24' width='24' xmlns='http://www.w3.org/2000/svg'><path d='M7 10l5 5 5-5z'/><path d='M0 0h24v24H0z' fill='none'/></svg>");background-repeat:no-repeat;background-position-x:98%;background-position-y:10px}.icon{padding-top:17px;background-color:#F6F5F5;color:#000;height:40px;border-radius:10px 0 0 10px;min-width:40px;text-align:center}button.primary{background-color:#fc0;outline:0}a,a:hover,a:active,a:focus{color:#000}a.tertiary{color:#fc0;font-size:inherit;text-decoration:none}a.link{text-decoration:underline;color:#000;margin-bottom:0}a:hover.link{color:#000}@media (min-width:0) and (max-width:768px){input{height:40px}}@media (min-width:0) and (max-width:768px){input,input:hover,input::placeholder{font-size:14px;line-height:20px}select,select:hover,select::placeholder{height:40px;font-size:14px;line-height:20px;background-position-y:6px}.icon{height:40px;padding:13px 16px 0 16px}}@media screen and (max-width:768px){h1{font-size:24px;line-height:32px;margin:0}h2{font-size:22px;line-height:30px;font-weight:700;margin:0}h3{font-size:20px;line-height:28px;font-weight:700;margin:0}h4{font-size:18px;line-height:26px;font-weight:700;margin:0}h5{font-size:14px;line-height:18px;font-weight:700;margin:0}h6{font-size:14px;line-height:20px;font-weight:700;margin:0}p{font-size:14px;line-height:20px;font-weight:400}span{font-size:14px;line-height:18px;font-weight:400}.text--big{font-size:18px;line-height:26px;font-weight:400}.text--small{font-size:14px;line-height:20px;font-weight:400}.text--extra-small{font-size:12px;line-height:14px;font-weight:400}}@media screen and (min-width:769px){h1{font-size:32px;line-height:40px;font-weight:700;margin:0}h2{font-size:28px;line-height:36px;font-weight:700;margin:0}h3{font-size:24px;line-height:32px;font-weight:700;margin:0}h4{font-size:20px;line-height:26px;font-weight:700;margin:0}h5{font-size:16px;line-height:20px;font-weight:700;margin:0}h6{font-size:14px;line-height:20px;font-weight:700;margin:0}.upselling__product__title,p{font-size:16px;line-height:24px;font-weight:400}span{font-size:16px;line-height:24px}.text--big{font-size:20px;line-height:26px;font-weight:400}.text--small{font-size:14px;line-height:20px;font-weight:400}.text--extra-small{font-size:12px;line-height:16px;font-weight:400}}.text--strong{font-weight:700!important}.text--strike{text-decoration:line-through!important;color:#595959!important}.text--light{color:#595959!important}.text--white{color:#FFF!important}.text--green{color:#02B902!important}.text--orange{color:#E18E2D!important}.text--red,.text-danger{color:#E12D39!important}.global__breadcrumbs{margin-bottom:16px;padding-bottom:8px;border-radius:10px;border-bottom:2px solid #F6F5F5!important}.global__breadcrumbs ul{margin:24px 0 16px 0;padding:0;list-style:none}.global__breadcrumbs ul li{display:inline-block;margin-right:10px;color:#595959}.global__breadcrumbs ul li .crumb-link{display:inline-block;color:#364a51;text-decoration:none;font-weight:700}.global__breadcrumbs ul li .current{color:#b2aeae;font-weight:400}.global__breadcrumbs ul li .crumb-arrow{display:inline-block;margin-left:10px;height:10px;fill:#364a51}.global__breadcrumbs ul li .crumb-arrow g{fill:#364a51}.container-nav{width:100%;margin-bottom:0}.container-nav .nav-bg__top{background-color:#000;height:24px}.nav__top{display:flex;justify-content:center;align-items:center;height:24px}.nav__top svg{height:16px;padding-right:6px}.nav__top .nav__usp{display:flex;justify-content:center;align-items:center;height:24px;outline:none;fill:#fff;color:#fff}.nav__top.slick{display:none}.nav__notification{letter-spacing:0;padding-top:0}.container-nav .nav-bg__center{background-color:#FCFCFC}.nav__center{display:flex;flex-flow:row wrap;justify-content:space-between;align-items:center;height:72px}.nav__logo img{max-height:64px;max-width:120px;border-radius:0}.nav-field-container--desktop{display:-ms-flexbox;display:flex;width:50%;max-width:600px;border:2px solid #F0F0F0;border-radius:12px;position:relative}.nav-field-container--desktop:hover{border:2px solid #fc0}.nav__search{width:100%;border:2px solid #fff0;border-radius:0 10px 10px 0}input.nav__search{padding:12px 16px 12px 0}.nav-field-container--mobile{display:-ms-flexbox;display:flex;width:100%;border:2px solid #F0F0F0;border-radius:12px;position:relative}.nav-field-container--mobile:hover{border:2px solid #fc0}.nav__search--mobile{width:100%;border:2px solid #fff0;border-radius:0 10px 10px 0}input.nav__search--mobile{padding:12px 0 12px 0}.nav__icons--mobile{display:flex;flex-flow:row wrap;justify-content:space-between;align-items:center;list-style-type:none;padding-top:16px;background-color:#FCFCFC}.nav__icons li{text-decoration:none}.nav__icon{margin-left:12px;cursor:pointer}.nav__icon:hover{text-decoration:none;border:none}.cart__counter{position:absolute;margin-left:-8px;margin-top:0;background-color:#fc0;border-radius:100px;width:16px;height:16px;font-weight:700;text-align:center;color:#000;font-size:10px;line-height:16px}.nav__toggle{width:48px}.nav__toggle-line{width:16px;height:2px;background-color:#000;margin:4px 0;border-radius:10px}@media (min-width:769px){.nav-field-container--mobile{display:none}.nav__icons--mobile{display:none}.icon__cart.mobile{display:none}.nav__toggle{display:none}}.language__wrapper{display:inline}.language__wrapper .language__dropdown{cursor:pointer}.language__wrapper ul{display:none;position:absolute;z-index:998;width:auto;min-width:200px;max-width:240px;text-align:left;margin-top:0;list-style:none;margin-left:-32px}.language__wrapper ul li{height:auto;background:#FFF;line-height:24px;text-align:left;width:100%;margin-left:-40%;box-shadow:0 8px 10px 0 rgb(0 0 0 / .04)}.language__wrapper ul li:first-of-type{border-radius:10px 10px 0 0}.language__wrapper ul li:last-of-type{border-radius:0 0 10px 10px}.language__wrapper ul li a{padding:10px 20px;display:block;color:#000}.language__wrapper ul img{margin-right:8px;width:20px;height:12px;margin-top:0;border-radius:1px}.profile__wrapper{display:inline}.profile__wrapper .profile__dropdown{cursor:pointer}.profile__wrapper ul{display:none;position:absolute;z-index:15;width:200px;text-align:left;margin-top:0;list-style:none;margin-left:-56px}.profile__wrapper ul li{height:auto;background:#FFF;line-height:24px;text-align:center;border-radius:10px;width:100%;box-shadow:0 8px 10px 0 rgb(0 0 0 / .04)}.profile__wrapper ul li a{padding:10px 20px;display:block;color:#000}.nav-bg__bottom{margin-bottom:20px;border-bottom:2px solid #F6F5F5}.nav__bottom ul{list-style:none;margin-bottom:0;padding:0;overflow-x:hidden;-webkit-transition:transform .5s;-moz-transition:transform .5s;-ms-transition:transform .5s;-o-transition:transform .5s;transition:transform .5s}.nav__bottom li ul{position:fixed;z-index:1;top:0;right:0;bottom:0;left:0;display:none;padding:20px;background:#FCFCFC;-webkit-transform:translateX(100%);-moz-transform:translateX(100%);-ms-transform:translateX(100%);-o-transform:translateX(100%);transform:translateX(100%)}.nav__bottom h5{margin:5px 0 10px;font-size:1rem}.nav__bottom a{position:relative;display:block;color:#000}.nav__bottom a .sub__arrow{position:absolute;top:10px;right:0;bottom:10px;display:block;width:30px;text-align:right}.nav__bottom a .sub__arrow svg{width:16px;height:16px}.nav__bottom a .sub__arrow svg g{fill:#000}.nav__bottom a.toggle-sub+ul{overflow-y:auto;-webkit-transform:translateX(0);-moz-transform:translateX(0);-ms-transform:translateX(0);-o-transform:translateX(0);transform:translateX(0)}.nav__bottom .container{padding-right:0;padding-left:0}.nav__back{display:inline-block;margin-bottom:20px;font-size:14px;cursor:pointer}.nav__back::before{content:'< ';display:inline-block;margin-right:5px}.mega__toggle{display:none;padding:16px;color:#000;background:#fcfcfc;border-radius:10px 10px 0 0;cursor:pointer}.mega__toggle span,.mega__toggle svg{display:inline-block;vertical-align:middle}.mega__toggle svg{width:12px;height:12px;margin-left:8px;fill:#000}.nav__bottom .mega__overlay{position:absolute;z-index:0}.nav__categories{padding:20px}.nav__bottom ul.nav-level__1{top:60px}.mega__overlay{position:fixed;z-index:10;top:0;right:0;bottom:0;left:0;display:none;background:rgb(19 42 50 / .5)}.nav__mobile__slide{overflow-y:scroll;position:absolute;z-index:999;top:0;right:0;bottom:0;left:0;background:#fff;-webkit-transition:transform .5s;-moz-transition:transform .5s;-ms-transition:transform .5s;-o-transition:transform .5s;transition:transform .5s;-webkit-transform:translateX(-100%);-moz-transform:translateX(-100%);-ms-transform:translateX(-100%);-o-transform:translateX(-100%);transform:translateX(-100%)}.nav__mobile__slide__header{position:relative;padding:16px;border-bottom:2px solid #F6F5F5}.nav__mobile__slide__header h4{margin:0;color:#000}.nav__mobile__slide__close{position:absolute;top:50%;right:15px;display:inline-block;width:24px;cursor:pointer;-webkit-transform:translateY(-50%);-moz-transform:translateY(-50%);-ms-transform:translateY(-50%);-o-transform:translateY(-50%);transform:translateY(-50%)}.nav__mobile__slide__content{padding:16px;margin-bottom:80px}.nav__mobile__slide__content ul.nav__mobile{padding:0;list-style:none;width:100%}ul.nav__mobile>li{padding:8px;margin:8px}ul.nav__mobile .sub__arrow{display:inline;font-size:24px;position:absolute;right:22px}ul.nav__mobile>li span{display:inline-block}.nav__mobile ul.nav-level__1 li{display:none}.nav__mobile ul.nav-level__2 li{display:none}.nav__mobile__slide__footer{z-index:2;position:fixed;left:0;bottom:0;right:0;padding:16px;background:#fff;box-shadow:0 -8px 10px 0 rgb(0 0 0 / .04);text-align:center}.nav__mobile__slide__content a{color:#000}.nav__mobile__slide__content a.expanded span:first-child{font-weight:700!important}.nav__mobile__slide__content a img{border-radius:2px}.nav__mobile__slide__content h4.nav__title{font-size:16px}@media (min-width:1200px){.categories__wrapper{width:1140px}.pages__wrapper{width:380px}}@media (min-width:769px){.nav__bottom{transform:translateX(0);overflow-y:unset;position:relative;z-index:11;background:#fff0;-webkit-transform:translateX(0);-moz-transform:translateX(0);-ms-transform:translateX(0);-o-transform:translateX(0);transform:translateX(0)}.nav__bottom ul{overflow-x:visible}.nav__bottom li ul{position:absolute;top:0;right:auto;bottom:auto;padding:10px 0;-webkit-transform:translateX(0);-moz-transform:translateX(0);-ms-transform:translateX(0);-o-transform:translateX(0);transform:translateX(0)}.nav__bottom h5{display:none}.nav__bottom a{padding:8px}.nav__bottom a .sub__arrow{right:20px}.nav__bottom a .sub__arrow svg{width:12px;height:12px}.nav__bottom .container{position:relative;padding-right:0;padding-left:0;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center;flex-flow:row wrap;justify-content:flex-start;list-style:none}.mega__toggle{display:block}.nav__categories{position:relative;z-index:1;padding:0;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}.categories__wrapper{position:absolute;z-index:999;left:0;display:none;width:940px;padding:0}.categories__wrapper a{padding:10px 20px}.categories__wrapper ul{padding:10px 0;background:#FCFCFC;border-radius:0 0 10px 10px}.categories__wrapper ul li.category_item a{max-width:315px;overflow:hidden;white-space:nowrap;text-overflow:ellipsis;padding-right:30px}.categories__wrapper ul li:hover{background:#F6F5F5;border-right:1px solid #e3e3e3}.nav__pages{position:relative;z-index:1;padding:0;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}.pages__wrapper{position:absolute;z-index:999;left:0;display:none;width:940px;padding:0;background:#FCFCFC}.pages__wrapper a{padding:10px 20px}.pages__wrapper ul{padding:10px 0;background:#FCFCFC;border-radius:0 0 10px 10px}.pages__wrapper ul li:hover{background:#F6F5F5;border-right:1px solid #e3e3e3}.nav-level__main{width:33.3333%;box-shadow:inset -1px 0 0 #e3e3e3}.nav__sub{z-index:1}.nav__sub li:first-child,.nav__sub li:nth-child(2){display:none}.nav__sub.mega-toggled{display:block}.nav__bottom ul.nav-level__1{top:0;left:33.3333%;width:33.3333%;box-shadow:inset -1px 0 0 #e3e3e3}.nav__bottom ul.nav-level__2{left:100%;width:100%}}@media screen and (min-width:769px){span{font-size:14px;line-height:18px}.mega__toggle span{font-weight:700}}.nav__pages{position:relative;z-index:1;padding:0;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}.pages__wrapper{position:absolute;z-index:999;left:0;display:none;width:313px;padding:0;border-radius:0 0 10px 10px}.pages__wrapper a{padding:10px 20px}.pages__wrapper ul{padding:10px 0;background:#FCFCFC;border-radius:0 0 10px 10px}.pages__wrapper ul li:hover{background:#F6F5F5;border-right:1px solid #e3e3e3}.pages__wrapper .nav-level__main{width:100%}.pages__inline,.categories__inline{padding:8px}.pages__inline a{font-weight:700;display:inline}.categories__inline a{font-weight:700;display:inline}.nav__icon--mobile{vertical-align:middle;display:inline-block;position:relative}.lang--mobile{left:16px;cursor:pointer;padding:8px;margin:8px}.lang--mobile:hover ul{-webkit-transform:translateY(0);-ms-transform:translateY(0);transform:translateY(0);visibility:visible;opacity:1;-webkit-transition:transform 0.3s 0.1s,opacity 0.3s 0.1s;-moz-transition:transform 0.3s 0.1s,opacity 0.3s 0.1s;-ms-transition:transform 0.3s 0.1s,opacity 0.3s 0.1s;-o-transition:transform 0.3s 0.1s,opacity 0.3s 0.1s;transition:transform 0.3s 0.1s,opacity 0.3s 0.1s}.lang--mobile i{margin-left:8px}.lang--mobile ul{z-index:30;top:34px;left:0;padding:10px 0;visibility:hidden;opacity:0;background:#fff;border-radius:10px;box-shadow:0 8px 10px 0 rgb(0 0 0 / .04);-webkit-box-shadow:0 8px 10px 0 rgb(0 0 0 / .04);-moz-box-shadow:0 8px 10px 0 rgb(0 0 0 / .04);box-shadow:0 8px 10px 0 rgb(0 0 0 / .04);-webkit-transition:transform 0.3s,visibility 0s 0.3s,opacity 0.3s;-moz-transition:transform 0.3s,visibility 0s 0.3s,opacity 0.3s;-ms-transition:transform 0.3s,visibility 0s 0.3s,opacity 0.3s;-o-transition:transform 0.3s,visibility 0s 0.3s,opacity 0.3s;transition:transform 0.3s,visibility 0s 0.3s,opacity 0.3s}.lang--mobile ul a{display:-webkit-flex;display:-ms-flexbox;display:flex;width:100%;padding:8px 16px;color:#000}.lang--mobile ul a:hover{background:#F6F5F5;text-decoration:none}.lang--mobile li{list-style-type:none}.lang--mobile ul img{margin-right:8px;width:20px;height:12px;margin-top:4px}.account--mobile{left:16px;cursor:pointer;padding:8px;margin:8px}.account--mobile:hover ul{-webkit-transform:translateY(0);-ms-transform:translateY(0);transform:translateY(0);display:block;opacity:1;-webkit-transition:transform 0.3s 0.1s,opacity 0.3s 0.1s;-moz-transition:transform 0.3s 0.1s,opacity 0.3s 0.1s;-ms-transition:transform 0.3s 0.1s,opacity 0.3s 0.1s;-o-transition:transform 0.3s 0.1s,opacity 0.3s 0.1s;transition:transform 0.3s 0.1s,opacity 0.3s 0.1s}.account--mobile i{margin-left:8px}.account--mobile ul{z-index:30;top:34px;left:0;padding:10px 0;display:none;opacity:0;background:#fff;border-radius:10px;box-shadow:0 8px 10px 0 rgb(0 0 0 / .04);-webkit-box-shadow:0 8px 10px 0 rgb(0 0 0 / .04);-moz-box-shadow:0 8px 10px 0 rgb(0 0 0 / .04);box-shadow:0 8px 10px 0 rgb(0 0 0 / .04);-webkit-transition:transform 0.3s,visibility 0s 0.3s,opacity 0.3s;-moz-transition:transform 0.3s,visibility 0s 0.3s,opacity 0.3s;-ms-transition:transform 0.3s,visibility 0s 0.3s,opacity 0.3s;-o-transition:transform 0.3s,visibility 0s 0.3s,opacity 0.3s;transition:transform 0.3s,visibility 0s 0.3s,opacity 0.3s}.account--mobile ul a{display:-webkit-flex;display:-ms-flexbox;display:flex;font-size:14px;width:100%;padding:8px 16px;color:#000}.account--mobile ul a:hover{background:#F6F5F5;text-decoration:none}.account--mobile li{list-style-type:none}.account--mobile ul img{margin-right:8px;width:20px;height:12px;margin-top:4px}header{margin-top:20px}.header__blocks{display:flex;flex-flow:row wrap;justify-content:space-between;padding:0;list-style:none;height:auto}.header__block-static.header__block-full,.header__block-left.header__block-full{width:100%}.header__block-static.header__block-full .header__img1,.header__block-left.header__block-full .header__img1{height:480px}.header__block-left.header__block-full .header__img-title1{max-width:60%}.header__block-left.header__block-full .header__img-body1{max-width:60%}p.header__img-body1.text--white{word-break:break-all;display:-webkit-box;-webkit-line-clamp:10;-webkit-box-orient:vertical;overflow:hidden;text-overflow:ellipsis}@media (min-width:991px){.header__block-right1,.header__block-right2,.header__block-left{transition:0.3s linear all}.header__block-left.header__block-full{transition:none}}@media (max-width:991px){.header__block-left.header__block-full .header__block-static,.header__block-left.header__block-full .header__block-left{width:100%;margin-bottom:20px}.header__block-left.header__block-full .header__block-right1,.header__block-right2{width:100%;min-height:232px}.header__block-left.header__block-full .header__order-choice label{width:48.5%}}@media (min-width:481px) and (max-width:991px){.header__block-left.header__block-full .header-field-container{width:48.5%}}@media (max-width:480px){.header__block-left.header__block-full .header__img1{max-height:280px}.header__block-left.header__block-full .header__img1 img{min-height:280px;max-height:280px}.header__block-left.header__block-full .header__img-title1{max-width:100%}.header__block-left.header__block-full .header__img-body1{max-width:100%}}.header__block-left,.header__block-static{position:relative;width:66%}.header__block-left{display:none}.header__block-left.slick-initialized{display:block}.header__img1{width:100%;max-height:400px}.header__img1::before{content:'';position:absolute;top:0;left:0;right:0;bottom:0;mix-blend-mode:normal;border-radius:10px;background:linear-gradient(180deg,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-moz-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-webkit-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-o-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-ms-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:linear-gradient(to bottom,#fff0 20%,rgb(19 42 50 / .9) 100%);filter:progid:DXImageTransform.Microsoft.gradient(startColorstr='#002f4b',endColorstr='#00000000',GradientType=0)}.header__img1 img{width:100%;height:auto;min-height:400px;max-height:400px;object-fit:cover;border-radius:10px}.header__img-text1{position:absolute;bottom:24px;left:32px;right:32px;max-width:100%;overflow:hidden;text-overflow:ellipsis}.header__img-title1{max-width:100%}h1.header__img-title1,h2.header__img-title1{font-size:28px;line-height:36px;margin-bottom:8px}.header__img-body1{max-width:100%}.header__img-button1{height:auto;min-height:40px;max-width:100%;border:2px solid #fff0;border-radius:10px;padding:0 16px 0 16px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.header__img-button2{height:40px;border:2px solid #fff0;border-radius:10px;padding:0 16px 0 16px}.header__block-right1{display:flex;flex-flow:column wrap;width:31%;height:auto}.header__block-right2{position:relative;width:31%}.takeout-checker .header__order-title{margin-bottom:16px}.takeout-checker .header__order-choice{display:flex;flex-flow:row wrap;justify-content:space-between;width:100%;margin-bottom:16px}.takeout-checker .header__order-choice input[type="radio"]{opacity:0;position:fixed;width:0}.takeout-checker .header__order-choice label{text-align:center;outline:0;display:block;padding:12px 0 12px 0;width:48%;border-radius:10px;margin-bottom:0}.takeout-checker .header__order-choice label:hover{cursor:pointer}.takeout-checker .header__order-choice input[type="radio"]:checked+label{opacity:.5;cursor:default;text-decoration:underline}.takeout-checker .header__order-data{display:flex;flex-flow:row wrap;justify-content:space-between;width:100%}.takeout-checker .header-field-container{display:-ms-flexbox;display:flex;width:100%;margin-bottom:16px;border:2px solid #F0F0F0;border-radius:12px}.takeout-checker .header-field-container:hover{border:2px solid #fc0}.takeout-checker #header__order-address{width:100%}.takeout-checker input#header__order-address{border-radius:0 10px 10px 0;padding:12px 16px 12px 0}.takeout-checker #header__order-moment{width:100%}.takeout-checker select#header__order-moment{border-radius:0 10px 10px 0;padding:0 16px 0 0}.takeout-checker .header-order-message{margin-top:16px;border-radius:10px;background-color:#FFF;box-shadow:0 8px 10px 0 rgb(0 0 0 / .04)}.takeout-checker .header-order-message-text{padding:16px 24px 16px 24px;text-align:center}.takeout-checker button{height:40px;width:100%;border:#fff0;border-radius:10px;outline:0}.takeout-checker button span.button__takeout-checker{font-weight:700}.header__img2{width:100%;height:auto;max-height:400px}.header__img2::before{content:'';position:absolute;top:0;left:0;right:0;bottom:0;mix-blend-mode:normal;border-radius:10px;background:linear-gradient(180deg,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-moz-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-webkit-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-o-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-ms-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:linear-gradient(to bottom,#fff0 20%,rgb(19 42 50 / .9) 100%);filter:progid:DXImageTransform.Microsoft.gradient(startColorstr='#002f4b',endColorstr='#00000000',GradientType=0)}.header__img2 img{width:100%;height:auto;min-height:400px;max-height:400px;object-fit:cover}.header__img-text2{position:absolute;bottom:24px;left:32px;right:32px;overflow:hidden;text-overflow:ellipsis}.header__img-title2{max-width:40ch}h2.header__img-title2{margin-bottom:0}@media (max-width:991px){.header__block-static,.header__block-left{width:100%;margin-bottom:20px}.header__block-right1,.header__block-right2{width:100%;min-height:232px}.header__order-choice label{width:48.5%}}@media (min-width:481px) and (max-width:991px){.header-field-container{width:48.5%}}@media (max-width:480px){.header__img1{max-height:320px}.header__img1 img{min-height:320px;max-height:320px}.header__img-text1{bottom:16px;left:24px;right:24px}.header__img-text2{bottom:16px;left:24px;right:24px;max-width:40ch}h1.header__img-title1,h2.header__img-title1{font-size:18px;line-height:26px}.header__img-title2{font-size:18px;line-height:26px}.header__img-body1{display:none}.header__img-button1{min-height:40px}}.c-certificates{display:-webkit-inline-flex;display:inline-flex;-webkit-flex-direction:row;flex-direction:row;-webkit-flex-wrap:wrap;flex-wrap:wrap;-webkit-justify-content:space-around;justify-content:space-around;width:80%;margin:24px 10% 0 10%}.c-certificates img{max-height:80px;max-width:140px;margin:auto;display:block}ul.c-certificates li{list-style:none}.container-footer{border-top:2px solid #F6F5F5;border-bottom:2px solid #F6F5F5;width:100%;margin-top:80px}.container-footer.footer-bg{background-color:#FCFCFC}.container-footer h6{margin-bottom:8px}@media (max-width:991px){.container-footer{margin-top:20px}}.container-footer .footer-bg__top{background-color:#000;height:24px}.container-footer .footer__notification{letter-spacing:0;padding-top:10px}.footer__top{display:flex;flex-flow:row wrap;justify-content:space-between;padding:0;margin-bottom:0;margin-top:40px;list-style:none}.footer__top .footer__logo{width:auto}.footer__top .footer__logo img{width:auto;max-width:160px;max-height:120px;border-radius:0}.footer__top .footer__newsletter{width:30%}.footer__top .footer__newsletter-full{width:70%}.newsletter__header h3{margin:0 0 5px}.newsletter__header p{margin:0}.newsletter__input{margin-top:20px;width:auto;display:flex;flex-flow:row wrap}.newsletter__input input{background-color:#F6F5F5;border:2px solid #fff0;border-radius:10px;height:40px;width:100%;flex-grow:1;padding:12px 16px 12px 16px;outline:none;font-size:14px;line-height:20px;font-weight:400;margin-bottom:8px}.footer__newsletter-full .newsletter__input input{width:auto;margin-right:8px}.newsletter__input input:focus{outline:none}.newsletter__input input.NewsMailInputFieldError{border-color:#E74C3C}.newsletter__input .newsletter__button{height:40px;width:100%;margin-left:0;border:2px solid #fff0;border-radius:10px;padding:0 16px 0 16px;background-color:#fc0}.footer__newsletter-full .newsletter__button{width:auto}.NewsMailInputField{width:auto}#NewsLetterEmailError,#NewsMailRegistration{display:block;margin-top:8px}#NewsLetterEmailError .message,#NewsMailRegistration .message{display:block;padding:16px;font-size:14px;text-align:center;border-radius:10px}#NewsLetterEmailError .message{color:#E74C3C;background:rgb(231 76 60 / .1)}#NewsMailRegistration .message{color:#2ECC71;background:rgb(46 204 113 / .1)}.footer__top .footer__block{background-color:#fc0;width:auto;height:100%;border-radius:10px;padding:24px}.footer__top .footer__data{display:flex;flex-flow:row wrap;justify-content:space-between;margin-bottom:0;padding-bottom:0;width:100%}.footer__top .footer__contact{display:flex}.footer__top .footer__contact-details{margin-right:40px}.footer__top .footer__address{width:auto;margin-right:40px}.footer__top .footer__block .footer__data .footer__address h6,.footer__top .footer__block .footer__data .footer__address .footer__street,.footer__top .footer__block .footer__data .footer__address .footer__postal{word-break:break-word;display:inline-flex;width:176px}.footer__top .footer__contact{display:flex}.footer__top .footer__contact__text{margin-top:-2px;margin-left:8px}.footer__top .footer__social{width:auto}.footer__top .footer__social-icons{display:flex;flex-flow:row wrap}.footer__top .footer__social-icon{display:flex;align-items:center;justify-content:center;margin-right:16px;color:#000;font-size:20px}.footer__top .footer__social-icon i{display:flex}.footer__items--companyname,.footer__items--streetname,.footer__items--phonenumber,.footer__items--city,.footer__items--postalcode,.footer__items--postalcode-and-city{word-break:break-word;display:inline-flex;width:312px}@media (max-width:1199px){.footer__top .footer__newsletter{width:70%}.newsletter__input input{width:auto;margin-right:8px}.newsletter__input .newsletter__button{width:auto}.footer__top .footer__block{width:100%;margin-top:20px}}@media (max-width:991px){.footer__top{flex-flow:column wrap}.footer__top .footer__newsletter,.footer__top .footer__block{width:100%;min-width:0;margin-top:20px}}@media (max-width:520px){.newsletter__input input{width:100%;margin-right:0;margin-bottom:8px;height:40px}.newsletter__input .newsletter__button{width:100%;height:40px}}@media (max-width:500px){#SmallBasket .SmallBasketWrapper,#SmallMobileBasket .SmallBasketWrapper{min-width:200px}#SmallBasket .cart__footer,#SmallMobileBasket .cart__footer{position:relative;width:100%}#SmallBasket .SmallBasketWrapper .cart-empty .cart__footer,#SmallMobileBasket .SmallBasketWrapper .cart-empty .cart__footer{position:absolute;width:100%}#SmallBasket .SmallBasketWrapper .cart,#SmallMobileBasket .SmallBasketWrapper .cart{margin-bottom:0!important}}@media (max-width:480px){.footer__top .footer__data{flex-flow:column wrap;width:100%}.footer__top .footer__address{width:100%}.footer__top .footer__contact-details{width:100%;margin-top:8px}.footer__top .footer__contact__text{margin-top:0}}.footer__bottom .footer__columns{display:flex;flex-flow:row wrap;justify-content:space-between;margin-top:16px;margin-bottom:40px}.footer__bottom .footer__column{margin-top:20px;width:25%}.footer__bottom .footer__item{margin-bottom:8px}.footer__bottom ul{list-style-type:none;padding-left:0;padding-top:10px;display:flex;flex-direction:column}.footer__bottom li{display:flex}.footer__bottom .footer__column ul li{display:inline-flex;margin-bottom:4px;align-items:end}.footer__bottom ul>li>a{color:#000;display:flex;justify-content:end;gap:4px}.footer__bottom .footer__column ul li a i{display:inline-flex;justify-content:end;align-items:center}.footer__bottom .footer__column ul.footer__items a.link{display:flex;margin-bottom:0}.footer__bottom .footer__column ul.footer__items .link svg{margin-right:8px;margin-top:4px}.footer__bottom .footer__column ul.footer__items .link p{margin:0}@media (max-width:991px){.footer__bottom .footer__column{width:50%}}.container-footer .footer__legal{display:flex;justify-content:center;align-items:center;margin-bottom:16px}.container-footer .footer__astrix-text,.container-footer .footer__shipping-text,.container-footer .footer__powered-text{letter-spacing:0;font-weight:400;color:#8B8786;font-size:14px}.container-footer .footer__astrix-text a,.container-footer .footer__shipping-text a,.container-footer .footer__powered-text a{color:#8B8786;text-decoration:underline}.c-payment{display:-webkit-inline-flex;display:inline-flex;-webkit-flex-direction:row;flex-direction:row;-webkit-flex-wrap:wrap;flex-wrap:wrap;-webkit-justify-content:space-around;justify-content:space-around;width:50%;margin:24px 25% 24px 25%}.c-payment img{max-height:40px;max-width:70px;margin:auto;display:block}ul.c-payment li{list-style:none}#SmallBasket,#SmallMobileBasket{cursor:default;position:fixed;z-index:1000;top:0;right:0;bottom:0;left:0;-webkit-transform:translateX(100%);-moz-transform:translateX(100%);-ms-transform:translateX(100%);-o-transform:translateX(100%);transform:translateX(100%);-webkit-transition:transform .5s ease-out;-moz-transition:transform .5s ease-out;-ms-transition:transform .5s ease-out;-o-transition:transform .5s ease-out;transition:transform .5s ease-out}#SmallBasket.toggled,#SmallMobileBasket.toggled{-webkit-transform:translateX(0);-moz-transform:translateX(0);-ms-transform:translateX(0);-o-transform:translateX(0);transform:translateX(0)}#SmallBasket::after,#SmallMobileBasket::after{content:'';position:absolute;top:0;right:0;bottom:0;left:0;opacity:0;background:rgb(19 42 50 / .5);-webkit-transition:opacity .2s;-moz-transition:opacity .2s;-ms-transition:opacity .2s;-o-transition:opacity .2s;transition:opacity .2s}#SmallBasket.toggled::after,#SmallMobileBasket.toggled::after{opacity:1;-webkit-transition:opacity .3s .4s ease-in-out;-moz-transition:opacity .3s .4s ease-in-out;-ms-transition:opacity .3s .4s ease-in-out;-o-transition:opacity .3s .4s ease-in-out;transition:opacity .3s .4s ease-in-out}#SmallBasket .SmallBasketWrapper,#SmallMobileBasket .SmallBasketWrapper{position:absolute;z-index:1;top:0;right:0;bottom:0;background:#fff;height:100%;border-radius:10px 0 0 10px}#SmallBasket .SmallBasketWrapper .cart,#SmallMobileBasket .SmallBasketWrapper .cart{height:100%;display:flex}#SmallBasket .SmallBasketWrapper .cart .cart__container,#SmallMobileBasket .SmallBasketWrapper .cart .cart__container{display:flex;flex-direction:column;width:100%}#SmallBasket .cart__header,#SmallMobileBasket .cart__header{position:relative;padding:8px 16px 8px 16px;border-bottom:2px solid #F6F5F5}#SmallBasket .cart__header h4,#SmallMobileBasket .cart__header h4{margin:0;color:#000}#SmallBasket .cart__close,#SmallMobileBasket .cart__close{position:absolute;top:50%;right:15px;display:inline-block;width:16px;cursor:pointer;-webkit-transform:translateY(-50%);-moz-transform:translateY(-50%);-ms-transform:translateY(-50%);-o-transform:translateY(-50%);transform:translateY(-50%)}#SmallBasket .cart__content,#SmallMobileBasket .cart__content{padding:15px 15px 0 15px;height:100%;overflow-y:auto}#SmallBasket .cart__footer,#SmallMobileBasket .cart__footer{display:flex;flex-grow:1;z-index:999;right:0;bottom:0;padding:16px;background:#fff;box-shadow:0 -8px 10px 0 rgb(0 0 0 / .04);border-radius:0 0 0 10px}#SmallBasket .cart__footer .button,#SmallMobileBasket .cart__footer .button{display:block;text-align:center}#SmallBasket .cart__footer button,#SmallMobileBasket .cart__footer button{height:40px;width:100%;border:#fff0;border-radius:10px;background-color:#fc0;outline:0;align-self:end}#SmallBasket .cart__footer button span,#SmallMobileBasket .cart__footer button span{font-size:14px;line-height:20px;font-weight:700}#SmallBasket .cart__none,#SmallMobileBasket .cart__none{position:absolute;top:50%;right:16px;left:16px;text-align:center;-webkit-transform:translateY(-50%);-moz-transform:translateY(-50%);-ms-transform:translateY(-50%);-webkit-transform:translateY(-50%);transform:translateY(-50%)}#SmallBasket .cart__none svg,#SmallMobileBasket .cart__none svg{width:60px;height:60px;fill:#fc0}#SmallBasket .cart__none p,#SmallMobileBasket .cart__none p{font-size:14px;color:#000;line-height:20px;font-weight:400}#SmallBasket .cart__row1,#SmallBasket .cart__row2,#SmallMobileBasket .cart__row1,#SmallMobileBasket .cart__row2{padding:10px 0;border-bottom:2px solid #F6F5F5;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center}#SmallBasket .cart__row1,#SmallMobileBasket .cart__row1{border:0}#SmallBasket div.cart__row:first-child,#SmallMobileBasket div.cart__row:first-child{padding:0 0 10px}#SmallBasket .row__image,#SmallMobileBasket .row__image{width:70px;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}#SmallBasket .row__image img,#SmallMobileBasket .row__image img{max-width:100%}#SmallBasket .row__product,#SmallMobileBasket .row__product{padding:0 16px}#SmallBasket .product__name,#SmallMobileBasket .product__name{width:140px;font-size:14px;color:#000;line-height:20px;font-weight:400;border-radius:10px;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}#SmallBasket .product__price,#SmallMobileBasket .product__price{display:inline-block;vertical-align:bottom;margin-top:4px}#SmallBasket .product__price span,#SmallMobileBasket .product__price span{font-size:14px;color:#000;line-height:20px;font-weight:700;border-radius:10px}#SmallBasket span.price__from,#SmallMobileBasket span.price__from{position:relative;margin-bottom:4px;font-size:14px;color:#595959!important;line-height:20px;font-weight:400;border-radius:10px;margin-top:4px;margin-right:4px}#SmallBasket .price__from::before,#SmallMobileBasket .price__from::before{content:'';position:absolute;top:50%;right:0;left:0;height:1px;background:#8B8786;-webkit-transform:translateY(-50%);-moz-transform:translateY(-50%);-ms-transform:translateY(-50%);-o-transform:translateY(-50%);transform:translateY(-50%)}#SmallBasket .product__discount span,#SmallMobileBasket .product__discount span{display:inline-block;vertical-align:middle;padding:4px 8px;font-size:14px;color:#000;line-height:20px;font-weight:700;border-radius:10px;margin-right:1px;margin-bottom:4px}#SmallBasket .discount__text,#SmallMobileBasket .discount__text{background:#f3f3f3;background-color:#fc0;margin-right:10px}#SmallBasket .discount__perc,#SmallMobileBasket .discount__perc{color:#000;background-color:#FDF2C5}#SmallBasket .row__action,#SmallMobileBasket .row__action{margin-left:auto;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}#SmallBasket .row__action input,#SmallMobileBasket .row__action input{width:40px;padding:8px;font-size:14px;color:#000;line-height:20px;font-weight:700;border-radius:10px;text-align:center;background:#F6F5F5;box-shadow:none;border:0;border-radius:0;outline:none}#SmallBasket .row__action select,#SmallMobileBasket .row__action select{width:88px;background-color:#F6F5F5;border:none;border-radius:10px;height:40px;padding:0 24px 0 16px;outline:none;font-size:14px;line-height:20px;font-weight:400;appearance:none;-webkit-appearance:none;-moz-appearance:none;background-image:url("data:image/svg+xml;utf8,<svg fill='black' height='24' viewBox='0 0 24 24' width='24' xmlns='http://www.w3.org/2000/svg'><path d='M7 10l5 5 5-5z'/><path d='M0 0h24v24H0z' fill='none'/></svg>");background-repeat:no-repeat;background-position-x:98%;background-position-y:7px}#SmallBasket .row__action .stepper,#SmallMobileBasket .row__action .stepper{position:relative;width:24px;color:#fff;background:#EFEFEF;cursor:pointer}#SmallBasket .row__action .stepper:hover,#SmallMobileBasket .row__action .stepper:hover{background-color:#EFEFEF}#SmallBasket .row__action .stepper i,#SmallMobileBasket .row__action .stepper i{position:absolute;top:50%;left:50%;font-size:.6rem;color:#000;-webkit-transform:translate(-50%,-50%);-moz-transform:translate(-50%,-50%);-ms-transform:translate(-50%,-50%);-o-transform:translate(-50%,-50%);transform:translate(-50%,-50%)}#SmallBasket .stepper--minus,#SmallMobileBasket .stepper--minus{border-radius:10px 0 0 10px}#SmallBasket .stepper--plus,#SmallMobileBasket .stepper--plus{border-radius:0 10px 10px 0}#SmallBasket .row__delete,#SmallMobileBasket .row__delete{position:relative;width:30px;margin-left:8px;background-color:#E12D39;border-radius:10px;cursor:pointer;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}#SmallBasket .row__delete:hover,#SmallMobileBasket .row__delete:hover{background-color:#CC2934}#SmallBasket .row__delete svg,#SmallMobileBasket .row__delete svg{position:absolute;top:50%;left:50%;width:15px;height:15px;fill:#fff;-webkit-transform:translate(-50%,-50%);-moz-transform:translate(-50%,-50%);-ms-transform:translate(-50%,-50%);-o-transform:translate(-50%,-50%);transform:translate(-50%,-50%)}#SmallBasket .product-attributes-wrapper,#SmallMobileBasket .product-attributes-wrapper{padding:8px 12px 12px 12px}#SmallBasket .container-basket-image img,#SmallMobileBasket .container-basket-image img{margin:0 0 8px 0}#SmallBasket span.product-attributes-wrapper h2,#SmallMobileBasket span.product-attributes-wrapper h2{font-size:14px;line-height:18px;color:#595959;font-weight:400;margin-bottom:0;padding-bottom:0}#SmallBasket span.product-attributes-wrapper h2 strong,#SmallMobileBasket span.product-attributes-wrapper h2 strong{font-weight:400}#SmallBasket .bundel-container-winkelwagen,#SmallBasket .basket-product-amount,#SmallBasket .basket-price,#SmallMobileBasket .bundel-container-winkelwagen,#SmallMobileBasket .basket-product-amount,#SmallMobileBasket .basket-price{width:100%}#SmallBasket .basket-product-title a,#SmallMobileBasket .basket-product-title a{color:#000}#SmallBasket .bundel-container p,.bundel-container-winkelwagen p,#SmallMobileBasket .bundel-container p,.bundel-container-winkelwagen p{color:#000}#SmallBasket .bundel-container-winkelwagen,#SmallMobileBasket .bundel-container-winkelwagen{display:inline-block;margin-top:0}#SmallBasket .basket-product-options a i.fa-trash-o,#SmallMobileBasket .basket-product-amount .fa.fa-trash-o.bm-icons{color:#E12D39}#SmallBasket .SmallBasketWrapper .cart-empty,#SmallMobileBasket .SmallBasketWrapper .cart-empty{flex-flow:column}#SmallBasket .SmallBasketWrapper .cart-empty .cart__footer,#SmallMobileBasket .SmallBasketWrapper .cart-empty .cart__footer{position:absolute;width:100%}#SmallBasket .SmallBasketWrapper .cart-empty,#SmallMobileBasket .SmallBasketWrapper .cart-empty{margin-bottom:0}@media (min-width:769px){#SmallBasket .SmallBasketWrapper{width:400px}}#BasketContents .container-basket-image{margin-right:16px}#BasketContents .container-basket-image .basket-discount-product{background-color:#fc0;color:#000}#BasketContents .container-basket-discount-product{margin:4px 4px 0 0}#BasketContents td{font-size:14px}#BasketContents .basket-product-amount .row{margin-right:0;margin-left:0}.basket-product-amount select{background-position-y:6px}.basket-deliverycountry select{background-position-y:7px}#BasketContents .basket-product-amount a i.fa-trash-o,#BasketContents .basket-product-options a i.fa-trash-o,.page__basket .basket-row__product-options a i.fa-trash-o,.page__basket .basket-row__product-options--sm a i.fa-trash-o{color:#E12D39}.basket-table td.basket-price,.verification-table td.basket-price{padding-right:0}.bundel-container-winkelwagen,.basket-product-amount,.basket-price{width:auto}.basket-product-amount .fa.fa-trash-o.bm-icons,.basket-row__product-amount .fa.fa-trash-o.bm-icons{margin-left:0!important}.basket-product-options .bm-icons,.basket-product-options-sm .bm-icons,.basket-row__product-options--sm .bm-icons{border-radius:10px}#BasketContents .wishlist-button,.page__basket .wishlist-button{margin-right:0}#BasketContents .wishlist-button .material-icons.heart,.page__basket .wishlist-button .material-icons.heart{font-size:14px}#BasketContents .basket-product-amount .wishlist-dropdown-new,.wishlist-dropdown-new{padding:24px}#BasketContents .basket-product-amount .wishlist-dropdown-items,.wishlist-dropdown-items{padding-left:12px}#CustomerOrderDetails .container-header{margin-bottom:16px}.form-group.order-group{margin-top:16px}#CustomerOrderDetails input[type='checkbox']{height:auto!important}input[type="text"].checkout-input,input[type="password"].checkout-input,select.checkout-input{background-color:#FFF!important}input[type="text"].checkout-input.Locked{background-color:#EEE!important}.GenericDialogStyling{border-radius:10px!important}.GenericDialogStyling select.form-control{height:40px;padding:8px 16px 8px 16px;font-size:14px;border-radius:10px;outline:none}.GenericDialogStyling select.form-control:hover{border:2px solid #fc0}.GenericDialogStyling label.control-label{width:100%;margin-bottom:4px;text-align:left;font-size:14px;line-height:14px;font-weight:400;text-decoration:none}.GenericDialogStyling{padding:0}.GenericDialogStyling .ui-dialog-titlebar{padding:0;background:#fff;border:0}.GenericDialogStyling .ui-dialog-titlebar .ui-dialog-title{padding:24px 0 24px 24px;font-size:20px;line-height:26px;font-weight:700;white-space:normal}.GenericDialogStyling h2,h3,h4,h5,h6{font-size:14px}.remove_wishlist_dialog .ui-dialog-titlebar{padding:0;background:#fff;border:0}.remove_wishlist_dialog .ui-dialog-titlebar .ui-dialog-title{padding:0 0 0 16px;font-size:20px;line-height:26px;font-weight:700}.GenericDialogStyling>.ui-dialog-content{padding:0;margin:0}.ui-dialog-content.ui-widget-content{margin:0}.GenericDialogStyling .form-group{margin-bottom:20px}.GenericDialogStyling .ui-dialog-buttonpane{border:0}#BuyWishlistDialog .buy-all-buttons{bottom:-40px}.GenericDialogStyling .btn-default,.GenericDialogStyling .btn-primary{position:relative;display:inline-block;padding:10px 15px;border:0;border-radius:3px!important;cursor:pointer;-webkit-transition:opacity .3s;-moz-transition:opacity .3s;-ms-transition:opacity .3s;-o-transition:opacity .3s;transition:opacity .3s}.GenericDialogStyling .btn-default:hover,.GenericDialogStyling .btn-default:focus,.GenericDialogStyling .btn-default:active,.GenericDialogStyling .btn-primary:hover,.GenericDialogStyling .btn-primary:focus,.GenericDialogStyling .btn-primary:active,{text-decoration:none!important;color:#000000!important}.btn-default:hover,.btn-default:focus,.btn-default:active,.btn-primary:hover,.btn-primary:focus,.btn-primary:active,{text-decoration:none!important;color:#000000!important}.ui-widget-header{border:none;background:none}.ui-dialog-title{color:#000;font-weight:700;font-size:16px}.form-horizontal label,.form-group label{font-size:12px!important;line-height:24px}.ui-state-default,.ui-widget-content .ui-state-default,.ui-widget-header .ui-state-default{font-weight:700!important;color:#000000!important;border-radius:10px!important}.ui-state-default:hover,.ui-state-default:focus,.ui-state-default:active,.ui-widget-content .ui-state-default:hover,.ui-widget-content .ui-state-default:focus,.ui-widget-content .ui-state-default:active,.ui-widget-header .ui-state-default:hover,.ui-widget-header .ui-state-default:focus,.ui-widget-header .ui-state-default:active{outline:none}.GenericDialogStyling .btn-primary{padding:0 24px!important;background:#ffcc00!important;line-height:40px;height:40px}.GenericDialogStyling .btn-primary:active,.GenericDialogStyling .btn-primary:focus,.GenericDialogStyling .btn-primary:hover,.GenericDialogStyling .btn-primary:hover:active{outline:none}.GenericDialogStyling .btn-default{padding:0 24px!important;background-color:#FDF2C5!important;outline:none;height:40px;line-height:40px}.ui-button .ui-button-text{font-family:'Lato',sans-serif;font-size:14px;line-height:20px;font-weight:700;text-decoration:none;cursor:pointer;padding:12px;border-radius:10px}.ui-dialog .ui-dialog-buttonpane button{background-color:#fc0}.ui-dialog .ui-dialog-buttonpane button:nth-child(1){background-color:#FDF2C5}.ui-button .ui-button-text:hover,.ui-button .ui-button-text:active,.ui-button .ui-button-text:focus{border-radius:10px;outline:none!important}.ui-dialog-buttonset button:nth-child(1),.clean-popup-button.close_button{background-color:#FDF2C5}.ui-dialog-buttonset button:nth-child(2),.clean-popup-button.ok_button{background-color:#fc0}.GenericDialogStyling .btn-default:hover a{color:#fff}.GenericDialogStyling .btn-default span,.GenericDialogStyling .btn-primary span,.GenericDialogStyling .btn-secondary span{padding:0}.GenericDialogStyling .ui-dialog-titlebar-close{background-color:#fff0;border:none}.ui-dialog input[type="checkbox"],.ui-dialog input[type="radio"]{height:auto}.ui-dialog-buttonset button,.ui-dialog-buttonset button:hover,.ui-dialog-buttonset button:active,.ui-dialog-buttonset button:focus{outline:none}.ui-dialog-buttonset button:nth-child(1){background:#FDF2C5}.ui-dialog-buttonset button:nth-child(2){background:#fc0}.GenericDialogStyling .ui-dialog-titlebar-close,.GenericDialogStyling .ui-dialog-titlebar-close:hover{top:20px!important;right:15px!important;margin:0!important;padding:0!important;height:40px!important}.GenericDialogStyling .ui-dialog-titlebar-close::before{display:inline-block;font-style:normal;font-variant:normal;text-rendering:auto;-webkit-font-smoothing:antialiased;font-family:'FontAwesome';font-size:1.3rem;content:'\f00d';color:#000}.GenericDialogStyling .ui-state-hover,.GenericDialogStyling .ui-dialog-titlebar-close.ui-state-hover{background:none;border:0}.GenericDialogStyling .ui-dialog-titlebar-close.ui-state-hover{top:20px!important;right:15px!important}.GenericDialogStyling .ui-state-hover{background:none;border:0;top:0!important;right:0!important}.products{display:flex;flex-wrap:wrap;padding:0;margin:-24px -12px 0 -12px;list-style:none}.product-img{border-radius:10px;background-repeat:no-repeat}.product-img background{object-fit:cover}.product-title a{color:#000;text-decoration:none}.product-title a:hover{text-decoration:underline}.products .product-labels{display:flex;flex-flow:row wrap}.products .product-labels__label{border-radius:10px;padding:4px 8px 4px 8px;margin:0 8px 8px 0}.products .product-labels__label--prio{background-color:#fc0}.products .product-labels__label--regular{background-color:#FDF2C5}.products .product-prices{display:flex;flex-flow:row wrap}.products .data-below{margin-top:auto}.products .product-prices__price,.products .incl-tax,.products .excl-tax,.products .product__unit{margin-right:8px}.products .product-prices__price:last-of-type{margin-right:2px}.products .asterix{margin-right:8px;margin-left:0}.products .product-stock{display:block;margin:0 0 12px 0}.product-favourite,.wishlist-button{width:40px;border:2px solid #fff0;border-radius:10px;display:table-cell;background-color:#F6F5F5;margin:0 0 0 8px}.wishlist-dropdown{min-width:auto!important}.product-favourite:hover,.wishlist-button:hover,.product-favourite:active,.wishlist-button:active,.product-favourite:focus,.wishlist-button:focus{background-color:#F0F0F0;outline:none}.product-favourite__svg{vertical-align:middle;display:inline-block;position:relative}.products .product-order__button{display:flex;flex-grow:1;border:#fff0;border-radius:10px;display:table-cell;height:40px}.products a.primary{text-align:center;background-color:#fc0;outline:0;color:#000;text-decoration:none}.products .product__button{width:100%;height:40px;border:#fff0;border-radius:10px;display:table-cell}.products a.product__button{display:block;max-width:100%;text-align:center}.products .product__button__text{vertical-align:middle;display:inline-block;position:relative;line-height:40px}.products input,.cs-products .product__quantity input{width:64px;border-radius:0;text-align:center;float:left}.cs-products .product__col-one .product__quantity input.product__quantity-input{width:100%}.products select,.cs-products .product__quantity select{padding:0 24px 0 8px}.products .quantity,.cs-products .product__quantity{margin-right:8px}.products .product__quantity-buttons,.cs-products .product__quantity{user-select:none}.products .product__quantity-buttons .minus.disabled,.products .product__quantity-buttons .minus.disabled:hover,.products .product__quantity-buttons .plus.disabled,.products .product__quantity-buttons .plus.disabled:hover,.cs-products .product__quantity .minus.disabled,.cs-products .product__quantity .minus.disabled:hover,.cs-products .product__quantity .plus.disabled,.cs-products .product__quantity .plus.disabled:hover{background-color:#f6f5f5;color:#efefef;cursor:not-allowed}.products .product__quantity-buttons .minus,.products .product__quantity-buttons .plus,.cs-products .product__quantity .minus,.cs-products .product__quantity .plus{height:40px;line-height:40px;text-align:center;color:#000;background-color:#EFEFEF;border:none}.products .product__quantity-buttons .minus:hover,.products .product__quantity-buttons .plus:hover,.cs-products .product__quantity .minus:hover,.cs-products .product__quantity .plus:hover{background-color:#E6E6E6}.products .product__quantity-buttons .minus i,.products .product__quantity-buttons .plus i,.cs-products .product__quantity .minus i,.cs-products .product__quantity .plus i{line-height:inherit}.products .product__quantity-buttons .minus,.cs-products .product__quantity .minus{border-radius:10px 0 0 10px}.products .product__quantity-buttons .plus,.cs-products .product__quantity .plus{border-radius:0 10px 10px 0}.products .product-order{height:40px;display:flex}@media (min-width:0) and (max-width:768px){.products .product-order{height:40px}.products .product-order__button{height:40px}.products .product__quantity-buttons .minus,.products .product__quantity-buttons .plus{width:20px;height:40px;line-height:40px}}.products__block .product{display:flex;flex-flow:column wrap;margin-top:20px;padding-left:12px;padding-right:12px}.products__block .product-title{padding-top:8px}.products__block .product-img{position:relative;margin-bottom:8px;background-position:center;background-repeat:no-repeat;padding-bottom:75%}.products__block .product-img picture,.products__block .product-img img{position:absolute;top:0;right:0;bottom:0;left:0;width:auto;max-width:100%;height:100%;object-fit:cover;margin:auto}.products__block .wishlist__popup{top:56px;right:40px;position:relative}.products__block .wishlist__popup__content{position:absolute;z-index:999;background-color:#fff;border-radius:10px;box-shadow:0 8px 10px 0 rgb(0 0 0 / .04)}.product-template--contemporary .product-favourite-compare{position:relative}.product-template--contemporary .product-favourite-compare .wishlist__popup.wishlist-dropdown{position:absolute;top:56px;left:8px}.products__block a.product-order__button,.products__block a.product__button{height:40px;line-height:40px;vertical-align:middle;margin-right:0;text-align:center}.block__one .product{width:33.3%}@media (max-width:1199px){.block__one .product-order__button__text{display:none}}@media (max-width:991px){.block__one .product{width:50%}}@media (max-width:480px){.block__one .product{width:100%}}.block__two .product{width:25%}.block__two .product-order__button__text{display:none}@media (max-width:1280px){.block__two .product{width:33.3%}}@media (max-width:991px){.block__two .product{width:50%}}@media (max-width:480px){.block__two .product{width:100%}}.block__one span.product-order__button__svg,.block__two span.product-order__button__svg{vertical-align:middle}.products__list .product{display:flex;flex-flow:row wrap;margin-top:40px;padding-left:12px;padding-right:12px}.products__list a.product__button{margin-right:8px;text-align:center}.list__one .product{width:100%}.list__one .product-img-container{width:15%;display:flex;flex-flow:column wrap;justify-content:space-between;vertical-align:top;margin-bottom:auto}.list__one .product-img{position:relative;background-position:center;background-repeat:no-repeat;padding-bottom:75%}.list__one .product-img picture,.list__one .product-img img{position:absolute;top:0;left:0;bottom:0;right:0;display:block;margin-left:auto;margin-right:auto;width:auto;max-width:100%;height:auto;max-height:116px}.list__one .product-text{width:55%;padding-left:16px;padding-right:16px}.list__one .product-order{display:flex}.list__one .product-order__button{margin:0 8px 0 0}.list__one .cta__button.product-order__button{text-align:center;line-height:40px}.list__one .cta__button.product-order__button span.product-order__button__svg{display:inline-block;vertical-align:middle}.list__one .product-favourite{margin-right:0}.list__one .product-info--desktop{width:25%}.list__one .product-info--mobile{display:none}.list__one .wishlist__popup{top:56px;right:196px;position:relative}.list__one .wishlist__popup__content{position:absolute;z-index:999;background-color:#fff;border-radius:10px;box-shadow:0 8px 10px 0 rgb(0 0 0 / .04)}@media (max-width:1199px){.list__one .product-order__button__text{display:none}}@media (max-width:991px){.list__one input{width:36px}.product__quantity-buttons .minus,.product__quantity-buttons .plus{width:20px}}@media (min-width:0) and (max-width:768px){.list__one .product-info--mobile{width:90%;display:flex;flex-flow:column wrap}}@media (max-width:480px){.list__one input{width:calc(100% - 40px)}.list__one select{width:100%}.list__one .product__quantity-buttons .minus,.list__one .product__quantity-buttons .plus{width:20px}.list__one .product-view{flex-flow:row wrap}.list__one a.product__button{margin-right:0;margin-bottom:8px}.list__one .product-favourite,.list__one .product-order__button{height:40px;width:100%;margin:0 0 8px 0}.list__one .product-order__button__text{display:none}}.list__two .product{width:50%}.list__two .product-img-order{width:25%;display:flex;flex-flow:column wrap;justify-content:space-between;vertical-align:top;margin-bottom:auto}.list__two .product-img{position:relative;margin-bottom:8px;background-position:center;background-repeat:no-repeat;padding-bottom:75%}.list__two .product-img picture,.list__two .product-img img{position:absolute;top:0;right:0;bottom:0;left:0;max-width:100%;max-height:100%;margin:0 auto}.list__two .product-info{width:70%;padding-left:16px;padding-right:16px}.list__two .product-order{width:100%;display:flex;flex-flow:row wrap;height:auto}.list__two .product-view{flex-wrap:nowrap}.list__two .quantity{width:100%;margin-right:0;margin-bottom:8px}.list__two input{width:calc(100% - 60px)}.list__two select{width:100%}.list__two .product__quantity-buttons .minus,.list__two .product__quantity-buttons .plus{width:30px}.list__two .product-order__button{margin:0 8px 0 0}.list__two .product-favourite{margin-right:0}.list__two .wishlist__popup{top:56px;right:40px;position:relative}.list__two .wishlist__popup__content{position:absolute;z-index:999;background-color:#fff;border-radius:10px;box-shadow:0 8px 10px 0 rgb(0 0 0 / .04)}@media (max-width:991px){.list__two .product{width:100%}}@media (max-width:991px){.list__two .wishlist__popup__content{top:-8px}}@media (max-width:480px){.list__two input{width:calc(100% - 40px)}.list__two .product__quantity-buttons .minus,.list__two .product__quantity-buttons .plus{width:20px}.list__two a.product__button{margin-right:0;margin-bottom:8px}.list__two .product-view{flex-flow:row wrap}.list__two .product-favourite,.list__two .product-order__button{height:40px;width:100%;margin:0 0 8px 0}.list__two .product-order__button__text{display:none}.list__two .wishlist__popup{bottom:0;right:100%}}.compare-button input:checked+label:before,.comparison__togglediff input:checked+label:before{content:"\f00c";font-family:Fontawesome;display:inline-block;width:16px;height:16px;border-radius:2px;border:1px solid #132A32;color:#000;text-align:center;line-height:17px}.compare-button label{font-size:14px;line-height:20px;font-weight:400;text-decoration:none;cursor:pointer}.compare-button label:before{width:16px;height:16px;margin:0 8px 0 0}.compare-button input{width:16px;height:16px}.compare-button--hover{margin:0 0 0 -16px;padding:0 0 0 16px}.compare-button--hover label{margin-bottom:12px}.compare-button--hover label:hover{text-decoration:underline}.compare-button--link{padding:0 0 0 8px;margin:0;display:none}.compare-button--link a{font-size:14px;line-height:20px;font-weight:400;color:#fc0;text-decoration:none}#comparison-shortlist{box-shadow:0 8px 10px 0 rgb(0 0 0 / .04);border-radius:10px}.comparison-shortlist__products a{color:#000}.comparison-row__property-header h3{font-size:14px}.orderbutton-amount,.orderbutton-amount-text{line-height:40px}.container-order-button{line-height:inherit;height:40px}.StandardButton,.standard__button,.cs-button{width:auto;height:40px;border:#fff0;border-radius:10px;outline:0;font-size:14px;line-height:20px;font-weight:700;padding:10px 24px 10px 24px}.comparison__togglediff{margin-top:20px}.comparison__togglediff label{font-size:14px;font-weight:400;text-decoration:none}.comparison__togglediff label:hover{text-decoration:underline}.comparison--label{border-top:1px solid #F0F0F0;border-bottom:1px solid #F0F0F0}.comparison-row__item{border-top:1px solid #F0F0F0;border-bottom:1px solid #F0F0F0}.comparison--label>div{border:1px solid #F0F0F0;border-left:2px solid #F0F0F0;background-color:#F6F5F5}.comparison-row--grouped{background:#F6F5F5}.comparison-row__item>div{border:1px solid #F0F0F0;outline:none}.comparison-row--mobile-label{font-size:14px}.subcats .subcat a{display:block;position:relative;text-decoration:none;height:100%}.subcats.subcats__block{display:flex;flex-flow:row wrap;margin:8px -12px 0 -12px;list-style:none}.subcats.subcats__block .subcat{width:20%;overflow:hidden;margin-bottom:48px;padding-left:12px;height:25vh;padding-right:12px}.subcat.subcat__one{position:relative}.subcat__one .subcat__image{position:relative;height:100%}.subcat__one .subcat__image::before{content:'';position:absolute;top:0;left:0;right:0;bottom:0;mix-blend-mode:normal;border-radius:10px;background:linear-gradient(180deg,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-moz-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-webkit-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-o-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:-ms-linear-gradient(top,#fff0 20%,rgb(19 42 50 / .9) 100%);background:linear-gradient(to bottom,#fff0 20%,rgb(19 42 50 / .9) 100%);filter:progid:DXImageTransform.Microsoft.gradient(startColorstr='#002f4b',endColorstr='#00000000',GradientType=0)}.subcat__one .subcat__image img{width:100%;display:block;height:100%;object-fit:cover}.subcat__one h6.subcat__title{position:absolute;bottom:4px;left:16px;color:#fff;max-width:calc(100% - 32px);word-wrap:break-word}@media (max-width:991px){.subcats.subcats__block .subcat{width:25%}}@media (max-width:480px){.subcats.subcats__block .subcat{width:50%;margin-bottom:36px!important}}.subcats.subcats__list{display:flex;flex-flow:row wrap;margin-top:8px;list-style:none}.subcat__two{margin-bottom:8px;margin-right:8px}.subcat__two .subcat__button{display:flex;height:40px;border:2px solid #e6b800;border-radius:10px;padding:12px 16px 0 16px;background-color:#FFF}.subcats .subcat.subcat__two p.subcat__title{color:#000}.PageElement-downloads{background-color:#F6F5F5;border-radius:10px;padding:24px 0 24px 0}.PageElement-downloads .content-page-text{line-height:28px;font-weight:700;color:#000}.PageElement-downloads .container-download.spacer-s{margin:24px 0 24px 0}.PageElement-downloads .download-link{padding-left:0;font-size:14px;font-weight:700;text-decoration:none}.PageElement-downloads .download-link a{line-height:20px;color:#000;background-color:#fc0;border:2px solid #fff0;border-radius:10px;padding:4px 4px 4px 6px;margin-right:4px;margin-bottom:8px}.PageElement-downloads .download-link i{line-height:20px;font-weight:400;font-style:normal;color:#595959!important}@media (max-width:772px){.PageElement-downloads{padding:8px 0 8px 0}.PageElement-downloads .download-link{font-size:14px}.PageElement-downloads .download-link a{line-height:20px}.PageElement-downloads .download-link i{line-height:20px}}@media (min-width:391px) and (max-width:680px){.PageElement-downloads .download-link{padding-left:24px}}@media (max-width:390px){.PageElement-downloads .download-link{padding-left:16px;padding-top:8px}}.filter__buttons{margin:8px 0 8px 0;display:inline-block}.open-filter{cursor:pointer}.filter__btn{padding:12px;margin-right:8px;margin-top:8px;display:inline-block;background-color:#fff;border:2px solid #FDF2C5;border-radius:10px;color:#000;text-decoration:none;font-weight:700}.filter_btn svg{display:block}.filter__btn:first-of-type{margin-left:0;display:inline;border:3px solid #fff0}.filter__btn:first-of-type:hover{background-color:#fc0}.filter__btn:hover{background-color:#FDF2C5;text-decoration:none;color:#000}.open-filter__svg{vertical-align:middle;display:inline-block;position:relative}span.open-filter__text{font-weight:700}.filter_bar--inactive{margin-top:40px}.filter_bar{.page__sortby,.page__itemsperpage{.filter{margin-bottom:8px;&.dropdown_small,&.dropdown_large{display:flex;.filter_span{display:flex;flex-wrap:wrap;align-content:center;margin-right:10px}.filter-button{padding:8px 24px 8px 8px}}&.dropdown_small{margin-top:4px;margin-left:24px}&.dropdown_large{margin-top:4px}}}.page__displaytypes{.filter_layout{padding-top:0;margin-top:0;display:flex;justify-content:flex-end;.layout__label{display:flex;flex-wrap:wrap;align-content:center;margin-right:10px}.layout_link{background-color:#FFF;color:#000;border:2px solid #FDF2C5;padding:8px 10px 8px 10px;border-radius:10px;cursor:pointer;.layout__icon{margin-right:0}&.active,&:hover,&:active,&:focus{background-color:#fc0;color:#000;border:2px solid #fc0}&:last-child{margin-right:0}}}}}.ShowProductCategoryPaginator{margin-top:40px}.ShowProductCategoryPaginator strong{color:#132A32;background-color:#FDF2C5;border-radius:10px;padding:2px 4px 2px 4px}.ShowProductCategoryPaginator a{color:#132A32;font-weight:400}.filter-button{border:2px solid #fff0;border-radius:10px!important;background-color:#F6F5F5}.filter-button:hover{border:2px solid #fff0;border-radius:10px!important;background-color:#F0F0F0}.filter-button.disabled{opacity:.5}.filter-button.disabled:hover{background-color:#F6F5F5;cursor:default}.filter-button button{font-size:30px}.GenericDialogStyling .btn-default.ui-corner-all,.GenericDialogStyling .btn-primary.ui-corner-all,.ui-widget.ui-corner-all{border-radius:10px!important}.QuickOrderTitle{font-size:1.5rem;border-bottom:1px solid #e3e3e3;padding-bottom:10px;margin-bottom:20px}.upselling__product,.owl-item{border-radius:10px}.upselling__product__prices .order__button,.owl-item .text-center .StandardButton,.owl-item .text-center .standard__button{margin-top:16px}.owl-item #relevant-products p.relevant-product-title,.owl-item #recently-viewed-products p.relevant-product-title,.owl-item #most-viewed-products p.relevant-product-title,.owl-item #products-viewed-by-others p.relevant-product-title,.owl-item #upselling-products p.upselling-product-title{overflow:visible!important;text-overflow:clip!important}.credit-points__current,.credit-points__to-receive,.credit-points__after{display:flex}.page__basket .basket-row__summary-header .basket-row__summary-actions{border-bottom:none}.basket-row__summary-header--product,.basket-row__product-container{width:55%}.basket-row__summary-actions,.basket-row__product-actions-container{display:flex;width:45%}.basket-row__product-container-content{width:100%;display:flex}.basket-row__summary-header--amount,.basket-row__product-amount--container{width:60%}.basket-row__summary-header--total,.basket-row__product-price__content,.basket-row-content-price{width:40%}.basket-row__product-amount{display:flex;align-items:center;justify-content:flex-end;height:100%;width:100%}.basket-row__product-image-container,.basket-row-content-image{width:20%}.basket-row__summary{border-top:none}@media screen and (max-width:769px){.basket-row__product-actions-container{width:100%}.basket-row__product-container{width:100%}.basket-row__product .basket-row__product-amount--container{.CustomerWishlist,.basket-row__product-amount{justify-content:flex-start}}}.upselling__products .slick-track{--numCols:10;display:grid;grid-template-columns:repeat(var(--numCols),1fr)}.upselling__products.upselling__products--one .slick-track{--numCols:1}.upselling__products.upselling__products--two .slick-track{--numCols:2}.upselling__products.upselling__products--three .slick-track{--numCols:3}.upselling__products.upselling__products--four .slick-track{--numCols:4}.upselling__products.upselling__products--five .slick-track{--numCols:5}.upselling__products.upselling__products--six .slick-track{--numCols:6}.upselling__products.upselling__products--seven .slick-track{--numCols:7}.upselling__products.upselling__products--eight .slick-track{--numCols:8}.upselling__products.upselling__products--nine .slick-track{--numCols:9}.upselling__products.upselling__products--ten .slick-track{--numCols:10}.upselling__products .slick-track::before{display:none}.upselling__products .upselling__product{display:grid!important;grid-template-rows:subgrid;grid-row:span 5;padding:10px 15px;gap:12px}.upselling__products .upselling__product .upselling__product__image{grid-row:1 / span 1;width:100%;height:100%}.upselling__products .upselling__product .upselling__product__title{grid-row:2 / span 1;overflow:visible}.upselling__products .upselling__product .upselling__product__price{grid-row:3 / span 1;display:flex;justify-content:center}.upselling__products .upselling__product .upselling__product__price .product__price{display:flex;flex-direction:column}.upselling__products .upselling__product .upselling__product__price .product__price.product__price--old{text-decoration:line-through}.upselling__products .upselling__product .upselling__product__price .product__price.product__price--old span{display:inline}.upselling__products .upselling__product .upselling__product__button{display:flex;align-items:center;justify-content:center}.upselling__products .upselling__product .upselling__product__button .order__button{grid-row:4 / span 1;display:flex;align-items:center;justify-content:center}@media (max-width:991px){.filter__btn{padding:8px}}.PageElement-faq{width:50%;margin-left:25%;font-size:16px;line-height:24px;font-weight:400;text-decoration:none}.PageElement-faq .help-text{background-color:#F6F5F5;padding:16px;color:#000;border-radius:10px;font-size:14px;line-height:20px;font-weight:400}.PageElement-faq .faqs .spacer-l-top{margin-top:0;border:0}.PageElement-faq .hr{background-color:#F6F5F5;height:2px;border-radius:10px}@media (max-width:991px){.PageElement-faq{width:100%;margin-left:0}}@media (max-width:772px){.PageElement-faq{font-size:14px;line-height:20px}}.PageElement-text{width:50%;margin-left:25%}h2,h3,h4,h5,h6 .PageElement-text,h2,h3,h4,h5,h6 .Modulair{margin-bottom:16px}.PageElement-text p{margin-bottom:20px}@media (max-width:991px){.PageElement-text{width:100%;margin-left:0}h2,h3,h4,h5,h6 .PageElement-text,h2,h3,h4,h5,h6 .Modulair{margin-bottom:8px}}.PageElement-conditions{width:50%;margin-left:25%}.terms-link span{text-decoration:underline;color:#000;margin-bottom:0;cursor:pointer}@media (max-width:991px){.PageElement-conditions{width:100%;margin-left:0}}.filter__sidebar{position:fixed;z-index:1000;top:0;right:0;bottom:0;left:0;height:100%;-webkit-transform:translateX(-100%);-moz-transform:translateX(-100%);-ms-transform:translateX(-100%);-o-transform:translateX(-100%);transform:translateX(-100%);-webkit-transition:transform .5s ease-out;-moz-transition:transform .5s ease-out;-ms-transition:transform .5s ease-out;-o-transition:transform .5s ease-out;transition:transform .5s ease-out}.filter__sidebar.toggled{-webkit-transform:translateX(0);-moz-transform:translateX(0);-ms-transform:translateX(0);-o-transform:translateX(0);transform:translateX(0)}.filter__sidebar::after{content:'';position:absolute;top:0;right:0;bottom:0;left:0;opacity:0;background:rgb(19 42 50 / .5);-webkit-transition:opacity .2s;-moz-transition:opacity .2s;-ms-transition:opacity .2s;-o-transition:opacity .2s;transition:opacity .2s}.filter__sidebar.toggled::after{opacity:1;-webkit-transition:opacity .3s .4s ease-in-out;-moz-transition:opacity .3s .4s ease-in-out;-ms-transition:opacity .3s .4s ease-in-out;-o-transition:opacity .3s .4s ease-in-out;transition:opacity .3s .4s ease-in-out}.filter__sidebar__wrapper{position:absolute;z-index:1;top:0;left:0;bottom:0;width:300px;background:#fff;overflow-y:auto;border-radius:0 10px 10px 0}.filter__sidebar__header{position:relative;padding:8px 16px;border-bottom:2px solid #F6F5F5}.filter__sidebar__header h4{margin:0;color:#000}.filter__sidebar__close{position:absolute;top:50%;right:15px;display:inline-block;width:16px;cursor:pointer;-webkit-transform:translateY(-50%);-moz-transform:translateY(-50%);-ms-transform:translateY(-50%);-o-transform:translateY(-50%);transform:translateY(-50%)}.filter__sidebar__content{padding:16px;margin-bottom:80px}.filter__sidebar__footer{z-index:2;position:fixed;width:400px;left:0;bottom:0;padding:16px;background:#fff;box-shadow:0 -8px 10px 0 rgb(0 0 0 / .04);border-radius:0 0 10px 0}.filter__sidebar__footer button{height:40px;width:100%;border:#fff0;border-radius:10px;background-color:#fc0;outline:0;font-size:14px;color:#000;line-height:20px;font-weight:700}.Filter-Window{font-size:14px;color:#000;line-height:20px;font-weight:700;margin-bottom:8px;padding:0}.Filter-Window #SearchFilter{border:2px solid #fff0;border-radius:10px}.Filter-Window #SearchFilter input{width:100%;height:40px;padding:12px 16px 12px 16px;font-size:14px;line-height:20px;border:2px solid #fff0;border-radius:10px;outline:none;background-color:#F6F5F5}.Filter-Window #SearchFilter input:focus{background-color:#F6F5F5}.Filter-Window #SearchFilter .Button-Search,.Filter-Window #SearchFilter .Clear-Search{top:10px;right:16px;bottom:10px;width:16px;height:auto;text-align:center}.Filter-Window .Title{padding:8px 0 8px 0}.Filter-Window .Title a{font-size:14px;color:#000;line-height:20px;font-weight:700}.Window-Line{margin:8px 0;padding:0;border-top:2px solid #F0F0F0;border-radius:10px}.RangeSlider-Container{width:96%;margin:8px 16px 0 8px}.RangeSlider-Container .ui-widget-header{background:#fc0}.RangeSlider-Container .ui-slider{border:none!important;border-radius:10px!important}.RangeSlider-Container .ui-slider-horizontal .ui-slider-handle{border-radius:50%!important;width:16px;height:16px;background:#ffcc00!important;top:-5px;margin-left:-8px}.RangeSlider-Container .ui-widget-content{background:#FDF2C5}.Filter-Window li a{font-size:14px;color:#000;line-height:20px;font-weight:400}.Filter-Window li input[type="checkbox"]{display:none!important}.Filter-Window li input:checked+a:before{content:"\f00c";font-family:Fontawesome;display:inline-block;width:18px;height:18px;border-radius:2px;border:1px solid #fc0;color:#fc0;text-align:center;line-height:17px}.Filter-Window li a:before{content:"";display:inline-block;width:18px;height:18px;border-radius:2px;border:1px solid #A7A7A7;-webkit-transition:all 0.3s ease;-moz-transition:all 0.3s ease;-ms-transition:all 0.3s ease;-o-transition:all 0.3s ease;transition:all 0.3s ease;float:left;margin:0 10px 0 0}.Filter-Window .filter-shortlist{padding:0;.More-Items{padding:8px 0;color:#000;line-height:20px;font-weight:700;cursor:pointer;border:none;background:#fff0;&:hover{text-decoration:underline}&:before{display:none}}}.checked-filters-item span,span.val{font-size:14px;color:#000;line-height:20px;font-weight:400}.checked-filters-reset button{font-size:14px;color:#000;line-height:20px;font-weight:400;text-decoration:underline;background:#fff0;border:none}@media (min-width:769px){.filter__sidebar__wrapper{width:400px}}.product-template--contemporary .dialog{position:fixed;z-index:10000;top:0;left:0;visibility:hidden;width:100%;height:100%}.product-template--contemporary .dialog.dialog--visible{visibility:visible}.product-template--contemporary .dialog__overlay{position:fixed;z-index:10;top:0;left:0;width:100%;height:100%;background:hsl(0 0% 0% / .5);visibility:hidden;opacity:0;transition:visibility 0s linear 0.3s,opacity 0.3s}.product-template--contemporary .dialog.dialog--visible .dialog__overlay{opacity:1;visibility:visible;transition-delay:0s}.product-template--contemporary .dialog__wrapper{position:absolute;z-index:9999;top:1em;right:24px;left:24px;margin:0 auto;max-width:500px;max-height:100%;overflow-y:auto;background-color:#fff}.product-template--contemporary .dialog--transition{transition:all 0.3s 0.12s;transform:translateY(-10%);opacity:0}.product-template--contemporary .dialog.dialog--visible .dialog--transition{transform:translateY(0);opacity:1;border-radius:10px}.product-template--contemporary .dialog__header{display:flex;align-items:center;justify-content:center;position:relative;background-color:#F5F5F5;height:60px;border-radius:10px 10px 0 0}.product-template--contemporary .dialog__heading{font-size:14px;color:#000;text-transform:uppercase;margin:0;padding:0;-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.product-template--contemporary .dialog__header .dialog__close{position:absolute;right:10px;top:10px;width:40px;height:40px;padding:5px;transition:.4s;cursor:pointer;border-radius:10px}.product-template--contemporary .dialog__header .dialog__close svg{width:30px}.product-template--contemporary .dialog__body{padding:40px;color:#000;border-radius:10px}.product-template--contemporary .dialog__content .content__title{display:block;text-align:center;font-weight:600;font-size:14px;color:#000;text-transform:uppercase}.product-template--contemporary .dialog__content .content__subtitle{display:block;font-size:14px;color:#999;text-align:center}.product-template--contemporary .product-header__blocks{margin-bottom:40px;display:flex;flex-flow:row wrap;justify-content:space-between;padding:0;list-style:none;height:auto}@media (max-width:991px){.product-template--contemporary .product-header__blocks{margin-bottom:20px}}.product-template--contemporary .slick-slide{height:auto!important}.product-template--contemporary .product-header__above{display:flex;flex-flow:column wrap;width:100%;height:auto}.product-template--contemporary .product-header__above__under-title{display:flex;flex-wrap:nowrap;align-items:center}.product-template--contemporary .product-header__above .product-header__order-title{margin-bottom:0}.product-template--contemporary .product-header__above .product-review-summary{margin-bottom:16px;display:flex;flex-wrap:nowrap;margin-right:24px}.product-template--contemporary .product-header__above .product-review-summary .reviews__count{margin-top:-1px}.product-template--contemporary .product-header__above .product-review-summary .reviews__count:hover,.product-template--contemporary .product-header__above .product-review-summary .reviews__count:active,.product-template--contemporary .product-header__above .product-review-summary .reviews__count:focus{cursor:pointer;text-decoration:underline}.product-template--contemporary .product-header__above .product-review-summary .reviews__stars{margin-bottom:0;margin-right:8px}.product-template--contemporary .product-header__above .product-review-summary .reviews__stars svg{width:16px;height:16px;fill:#ffcd00}.product-template--contemporary .product-header__block-left{width:50%}.product-template--contemporary .product-header__block-left .product-header__slider{position:static;position:-webkit-sticky;position:sticky;top:24px}.product-template--contemporary .product-header__slider__thumb .product-header__thumb::before{position:absolute;top:0;left:0;right:0;bottom:0;mix-blend-mode:normal}.product-template--contemporary .product-header__slider__img .product-header__img,.product-template--contemporary .product-header__slider__img .product-header__video{background-color:#F6F5F5;border-radius:10px;position:relative;background-position:center;background-repeat:no-repeat;min-height:400px}.product-template--contemporary .product-header__slider__img .product-header__img img{position:absolute;top:0;left:0;bottom:0;right:0;display:block;margin-left:auto;margin-right:auto;margin-top:auto;margin-bottom:auto;width:auto;max-width:100%;height:auto;max-height:100%}.product-template--contemporary .product-header__slider__img .product-header__video iframe{position:absolute;top:0;left:0;bottom:0;right:0;display:block;margin-left:auto;margin-right:auto;margin-top:auto;margin-bottom:auto;max-width:100%;max-height:100%;;border-radius:10px}.product-template--contemporary .product-header__slider__thumb .product-header__thumb{padding:8px 8px 0 0;cursor:pointer}.product-template--contemporary .product-header__slider__thumb .product-header__thumb img{width:auto;max-width:100%;height:48px;object-fit:cover}.product-template--contemporary .product-header__slider__thumb .slick-current img{border:2px solid #ffcc00!important}.product-template--contemporary .product-header__block-left .slick-track{display:flex!important}.product-template--contemporary .product-header__block-left .slick-slide{height:inherit!important;outline:none}.product-template--contemporary .product-header__slider__thumb::after{position:absolute;top:0;left:0;right:0;bottom:0;mix-blend-mode:normal;background:linear-gradient(90deg,#fff0 0%,rgb(252 252 252 / .4) 95%,#fcfcfc 100%);background:-moz-linear-gradient(left,#fff0 0%,rgb(252 252 252 / .4) 95%,#fcfcfc 100%);background:-webkit-linear-gradient(left,#fff0 0%,rgb(252 252 252 / .4) 95%,#fcfcfc 100%);background:-o-linear-gradient(left,#fff0 0%,rgb(252 252 252 / .4) 95%,#fcfcfc 100%);background:-ms-linear-gradient(left,#fff0 0%,rgb(252 252 252 / .4) 95%,#fcfcfc 100%);background:linear-gradient(to right,#fff0 0%,rgb(252 252 252 / .4) 95%,#fcfcfc 100%);filter:progid:DXImageTransform.Microsoft.gradient(startColorstr='#002f4b',endColorstr='#00000000',GradientType=0)}.product-template--contemporary .product-header__slider__static,.product-template--contemporary .product-header__slider__static img{max-width:100%}.product-template--contemporary .product-header__slider__thumb,.product-template--contemporary .product-header__slider__img{display:none}.product-template--contemporary .product-header__slider__thumb.slick-initialized,.product-template--contemporary .product-header__slider__img.slick-initialized{display:block}@media (max-width:1199px){.product-template--contemporary .product-header__slider__img .product-header__img,.product-template--contemporary .product-header__slider__img .product-header__video{min-height:320px}}@media (max-width:991px){.product-template--contemporary .product-header__block-left{width:100%;margin-bottom:20px}.product-template--contemporary .product-header__slider__img .product-header__img,.product-template--contemporary .product-header__slider__img .product-header__video{min-height:400px}}.product-template--contemporary .product-header__block-right{display:flex;flex-flow:column wrap;width:41%;height:auto}.product-template--contemporary .product-header__block-right .product-labels{margin-bottom:16px}.product-template--contemporary .product-header__block-right .product-labels__label{border-radius:10px;padding:4px 8px 4px 8px;margin:0 8px 16px 0}.product-template--contemporary .product-header__block-right .product-labels__label--prio{background-color:#fc0}.product-template--contemporary .product-header__block-right .product-labels__label--regular{background-color:#FDF2C5}.product-template--contemporary .product-header__block-right .product-prices__container{margin-bottom:0}.product-template--contemporary .product-header__block-right .product-prices{display:flex;flex-flow:row wrap;margin-bottom:8px;display:inline-block}.product-template--contemporary .product-header__block-right .product-prices p{margin-bottom:0}.product-template--contemporary .product-header__block-right .product-prices__price,.product-template--contemporary .product-header__block-right .incl-tax,.product-template--contemporary .product-header__block-right .excl-tax,.product-template--contemporary .product-header__block-right .product__unit{margin-right:8px}.product-template--contemporary .product-staggered-prices,.product-template--contemporary .product-staggered-prices{width:100%;margin-bottom:8px}.product-template--contemporary .product-staggered-prices .staffel__list .staffel__headers,.product-template--contemporary .product-staggered-prices .staffel__list .staffel__item{display:flex;width:100%}.product-template--contemporary .product-staggered-prices .staffel__list .staffel__item_selected{font-weight:700}.product-template--contemporary .product-staggered-prices .staffel__list .staffel__headers{font-weight:600;font-size:14px;padding:10px 0}.product-template--contemporary .product-staggered-prices .staffel__list .staffel__item{padding:6px 0;font-size:14px}.product-template--contemporary .product-staggered-prices .staffel__list .staffel__amount{flex-basis:20%}.product-template--contemporary .product-staggered-prices .staffel__list .staffel__price{flex-basis:40%}.product-template--contemporary .product-shipping{margin-bottom:8px;padding:4px 8px 4px 8px;border:2px solid #F6F5F5;border-radius:10px;text-align:left}.product-template--contemporary .product__shipping-costs{font-weight:400;font-style:normal}.product-template--contemporary .product-deposit-prices{display:flex;flex-flow:row wrap}.product-template--contemporary .product-deposit-prices .product__deposit-price{margin:0 8px 8px 0;padding:4px 8px 4px 8px;border:2px solid #F6F5F5;border-radius:10px}.product-template--contemporary .product-short-description{margin-bottom:8px}.product-template--contemporary .product-short-description p{margin-bottom:0}.product-template--contemporary .variation__container{display:flex}.product-template--contemporary .product-header__block-right .product__variation .content__title--variation{font-weight:700}.product-template--contemporary .product-header__block-right .product__variation .image--current-product{opacity:.5}.product-template--contemporary .product-header__block-right .product__variation .images--variation{width:100%;display:flex;flex-flow:row wrap}.product-template--contemporary .product-header__block-right .product__variation .product-variations__picture{margin:0 8px 8px 0}.product-template--contemporary .product-header__block-right .product__variation .product-variations__picture img{width:auto;height:40px;object-fit:cover;margin:auto 0}.product-template--contemporary .product-header__block-right .product__attributes{display:flex;flex-wrap:wrap}.product-template--contemporary .product-header__block-right .product__attributes .product__attribute{width:100%;display:inline;margin:0 0 8px 0}.product-template--contemporary .product-header__block-right .product__attributes .product__attribute--select select{width:100%;padding:0 24px 0 16px}.product-template--contemporary .product-header__block-right .product__order-choice{width:100%;display:flex;flex-flow:row wrap}.product-template--contemporary .product-header__block-right .product__order-choice input[type="radio"]{opacity:0;position:fixed;width:0}.product-template--contemporary .product-header__block-right .product__order-choice label{text-align:center;outline:0;background-color:#FDF2C5;padding:8px 16px 8px 16px;border-radius:10px;margin:0 8px 8px 0}.product-template--contemporary .product-header__block-right .product__order-choice label:hover{cursor:pointer;background-color:#fc0}.product-template--contemporary .product-header__block-right .product__order-choice input[type="radio"]:checked+label{background-color:#ffcc00!important}.product-template--contemporary .product-header__block-right .upload-file{margin-bottom:8px}.product-template--contemporary .product-header__block-right .upload-file .uploads__title{font-weight:700}.product-template--contemporary .product-header__block-right .upload-file .upload-button{display:block}.product-template--contemporary .product-header__block-right .upload-file .button-label{display:block;font-weight:400}.product-template--contemporary .product-header__block-right .upload-file input[type="file"]{display:none}.product-template--contemporary .product-header__block-right .upload-file .custom-file-upload{border:2px solid #F6F5F5;border-radius:10px;padding:6px 12px;cursor:pointer;margin-right:8px}.product-template--contemporary .product-header__block-right .upload-file .custom-file-upload:hover{background-color:#F6F5F5}.product-template--contemporary .product-credit-points{margin-bottom:8px;padding:4px 8px 4px 8px;border:2px solid #F6F5F5;border-radius:10px;text-align:left}.product-template--contemporary .product-credit-points em{font-weight:400;font-style:normal}.product-template--contemporary .product-header__block-right .product-order input{width:auto;max-width:120px;border-radius:0;text-align:center;float:left}.product-template--contemporary .product-header__block-right .product__quantity{margin-right:8px}.product-template--contemporary .product-header__block-right .product__quantity--select select{padding:0 24px 0 8px}.product-template--contemporary .product-header__block-right .product__quantity{user-select:none}.product-template--contemporary .product-header__block-right .product__quantity .minus__amount.disabled,.product-template--contemporary .product-header__block-right .product__quantity .minus__amount.disabled:hover,.product-template--contemporary .product-header__block-right .product__quantity .plus__amount.disabled,.product-template--contemporary .product-header__block-right .product__quantity .plus__amount.disabled:hover{background-color:#f6f5f5;color:#efefef;cursor:not-allowed}.product-template--contemporary .product-header__block-right .product__quantity .minus__amount,.product-template--contemporary .product-header__block-right .product__quantity .plus__amount{display:block;float:left;cursor:pointer;font-size:18px;height:40px;width:30px;line-height:40px;text-align:center;color:#000;background-color:#EFEFEF;border:none}.product-template--contemporary .product-header__block-right .product__quantity .minus__amount i,.product-template--contemporary .product-header__block-right .product__quantity .plus__amount i{font-size:18px;line-height:40px}.product-template--contemporary .product-header__block-right .product__quantity .minus__amount:hover,.product-template--contemporary .product-header__block-right .product__quantity .plus__amount:hover{background-color:#E6E6E6}.product-template--contemporary .product-header__block-right .product__quantity .minus__amount{border-radius:10px 0 0 10px}.product-template--contemporary .product-header__block-right .product__quantity .plus__amount{border-radius:0 10px 10px 0}.product-template--contemporary .product-header__block-right .product-stock{display:flex;flex-wrap:wrap;margin:0 0 8px 0}.product-template--contemporary .product-header__block-right .product-stock__value{font-weight:700;border:1px solid #02B902;border-radius:10px;padding:4px 8px 4px 8px;margin:4px 8px 4px 0;display:inline-flex;align-self:center}.product-template--contemporary .product-header__block-right .product-stock__value.stock__low{border:1px solid #E12D39}.product-template--contemporary .product-header__block-right .product-stock__value.stock__low svg{fill:#E12D39}.product-template--contemporary .product-header__block-right .product-stock__value.stock__medium{border:1px solid #E18E2D}.product-template--contemporary .product-header__block-right .product-stock__value.stock__medium svg{fill:#E18E2D}.product-template--contemporary .product-header__block-right .product-stock__value.stock__high{border:1px solid #02B902}.product-template--contemporary .product-header__block-right .product-stock__value.stock__high svg{fill:#02B902}.product-template--contemporary .product-header__block-right .product-stock__value svg{height:16px;width:16px;top:.2em;margin-right:4px}.product-template--contemporary .product-header__block-right .product-stock__text{margin:auto 8px auto 0}.cta__button.hook__product-quotation{height:40px}.product-template--contemporary .product-delivery{margin-bottom:8px;padding:4px 8px 4px 8px;border:2px solid #F6F5F5;border-radius:10px;text-align:left}.product-template--contemporary .product__delivery-message{font-weight:400;font-style:normal}.product-template--contemporary .product-favourite-compare{display:flex;flex-wrap:nowrap;width:100%;margin-bottom:8px;min-height:40px}.product-template--contemporary .product-favourite{width:50%;height:40px;border:#fff0;border-radius:10px;display:table-cell;background-color:#F6F5F5;margin-right:8px}.product-template--contemporary .product-favourite:hover,.product-template--contemporary .product-favourite:active,.product-template--contemporary .product-favourite:focus{background-color:#F0F0F0;outline:none}.product-template--contemporary .product-favourite__container{margin-top:4px}.product-template--contemporary .product-favourite__svg{vertical-align:middle;display:inline-block;top:0;position:relative}.product-template--contemporary .wishlist__popup{top:56px;left:calc(-50% - 8px);position:relative}.product-template--contemporary .wishlist__popup__content{width:280px;position:absolute;z-index:999;background-color:#fff;border-radius:10px;box-shadow:0 8px 10px 0 rgb(0 0 0 / .04)}.wishlist-button{font-family:inherit!important;font-size:inherit!important;line-height:inherit!important}.product-template--contemporary .compare-button-container{width:48%;height:auto;max-height:40px;border:#fff0;border-radius:10px;display:table-cell;border:2px solid #F6F5F5}.product-template--contemporary .compare-button{margin-top:6px;text-align:center}.product-template--contemporary .compare-button input:checked+label:before,.comparison__togglediff input:checked+label:before{content:"\f00c";font-family:Fontawesome;display:inline-block;width:16px;height:16px;border-radius:2px;border:1px solid #132A32;color:#000;text-align:center;line-height:17px}.product-template--contemporary .compare-button label{font-size:14px;line-height:20px;font-weight:400;text-decoration:none;cursor:pointer}.product-template--contemporary .compare-button label:before{width:16px;height:16px;margin:2px 8px 0 0}.product-template--contemporary .compare-button--hover{margin:0;padding:0}.product-template--contemporary .compare-button--hover label{margin-bottom:0}.product-template--contemporary .compare-button--hover label:hover{text-decoration:underline}.product-template--contemporary .compare-button--link{padding:0 0 0 8px;margin:0}.product-template--contemporary .compare-button--link a{font-size:14px;line-height:20px;font-weight:400;color:#fc0;text-decoration:none}.product-template--contemporary .product-order__stock-notification,.product-template--contemporary .product-order__minimum-notification,.product-template--contemporary .error__amount,.product-template--contemporary .error__stock,.product-template--contemporary .error__upload,.product-template--contemporary .error__attributecombinations{display:flex;flex-wrap:wrap;background-color:#FDF2C5;border-radius:10px;width:100%;padding:8px 12px 8px 12px;text-align:center}.product-template--contemporary .error__amount,.product-template--contemporary .error__stock,.product-template--contemporary .error__upload,.product-template--contemporary .error__attributecombinations{background-color:#E12D39!important;color:#fff}.product-template--contemporary .product__attributes .error-messages{margin-top:0;margin-bottom:8px}.error-messages.error__upload{margin-top:8px;margin-bottom:0}.product-template--contemporary .product-order .error-messages{margin-top:8px;margin-bottom:0}.product-template--contemporary .product-order .product-order__minimum-notification{margin-top:0;margin-bottom:8px}.product-template--contemporary .product-header__block-right .page__product__calculator,.product-template--contemporary .product-header__block-right .product-order{display:flex;flex-wrap:wrap;margin-bottom:8px;width:auto}.product-template--contemporary .product-header__block-right .product-order .product-order__button button{height:40px;border:2px solid #fff0;border-radius:10px;padding:12px 16px 0 16px;background-color:#fc0}.product-template--contemporary .product-main__container{margin-bottom:40px;display:flex;flex-flow:row wrap;justify-content:space-between;padding:0;list-style:none;height:auto}.product-template--contemporary .product-main__content{width:100%}.product-template--contemporary .nav-tabs{border-bottom:2px solid #F6F5F5}.product-template--contemporary .nav-tabs>li{outline:none}.product-template--contemporary .product-main__content a.nav-link{display:inline-block;padding:10px 12px;text-decoration:none;font-size:14px;font-weight:700;color:#000}.product-template--contemporary .product-main__content a.nav-link.active{border:none!important;border-bottom:2px solid #ffcc00!important;background-color:transparent!important}.product-template--contemporary .product-main__content .tab-content{margin-top:20px}.product-template--contemporary .product-main__content span{font-size:16px;line-height:24px}.product-template--contemporary .product-main__content h2,h3,h4,h5,h6{margin-bottom:8px}.product-template--contemporary .product-main__content .block__wrapper{margin-bottom:8px}.product-template--contemporary .product-question .question__button{display:flex;flex-grow:1;border:#fff0;border-radius:10px;display:table-cell;height:40px;width:auto;padding:0 24px 0 24px;margin-bottom:20px}.product-template--contemporary .product-question .question__button__svg,.product-template--contemporary .product-question .question__button__text{display:inline-block;vertical-align:middle;position:relative;margin-top:8px}.product-template--contemporary .dialog--question .question__image{margin-bottom:15px;text-align:center}.product-template--contemporary .dialog--question .btn__question{display:block;margin-bottom:10px;width:100%}.product-template--contemporary .dialog--question .btn__question:hover,.product-template--contemporary .dialog--question .btn__question:active,.product-template--contemporary .dialog--question .btn__question:focus,.product-template--contemporary .dialog--question .btn__question a:hover,.product-template--contemporary .dialog--question .btn__question a:active,.product-template--contemporary .dialog--question .btn__question a:focus,.product-template--contemporary .dialog--question .question__icon:hover,.product-template--contemporary .dialog--question .question__icon:active,.product-template--contemporary .dialog--question .question__icon:focus{text-decoration:none!important}.product-template--contemporary .dialog--question p.question__text:hover,.product-template--contemporary .dialog--question p.question__text:active,.product-template--contemporary .dialog--question p.question__text:focus{text-decoration:underline}.product-template--contemporary .dialog--question .btn__email,.product-template--contemporary .dialog--question .btn__phone,.product-template--contemporary .dialog--question .btn__social,.product-template--contemporary .dialog--question .btn__whatsapp{display:flex}.product-template--contemporary .dialog--question .question__icon{color:#000}.product-template--contemporary .dialog--question .question__text{color:#000;margin-top:-2px;margin-left:8px;display:inline}.product-template--contemporary .product-main__content .proscons__item{padding-bottom:4px;vertical-align:middle}.product-template--contemporary .product-main__content .proscons__item span img{width:12px;height:12px;margin-right:8px;margin-bottom:4px}.product-template--contemporary .product-main__content .product__attachment{margin-bottom:20px}.product-template--contemporary .product-main__content .product__attachment span{margin-right:8px}.product-template--contemporary .product-main__content .product__attachment a{color:#000;text-decoration:underline;font-size:14px}.product-template--contemporary .product-main__content .product__keywords a{color:#000;text-decoration:underline;font-size:14px;margin-bottom:8px}.product-template--contemporary .product-main__content .product__specifications,.product-template--contemporary .product-main__content .product__properties{margin-bottom:20px;width:100%}.product-template--contemporary .product-main__content .product__specifications .product__information{margin-top:10px;border-bottom:2px solid #F6F5F5}.product-template--contemporary .product-main__content .product__specifications .product__information:first-of-type{margin-top:0}.product-template--contemporary .product-main__content .product__specifications div.product__information{display:flex!important}.product-template--contemporary .product-main__content .product__specifications .product__information p{display:inline-block;width:50%;text-align:left}.product-template--contemporary .product-main__content .product__specifications .product__information p:nth-child(2){text-align:right}.product-template--contemporary .property__group--collapsed{display:none}.product-template--contemporary .product-main__content .property__group{margin-bottom:20px}.product-template--contemporary .product__information.product__property p.property__title,.product-template--contemporary .product__information.product__property.property--toggle p.property__title{font-weight:700}.product-template--contemporary .collapse__group .product__information.product__property p.property__title{font-weight:400;margin-top:0}.product-template--contemporary .collapse__group .product__information.product__property{margin-bottom:8px}.product-template--contemporary .product__information.product__property.property--toggle{margin-bottom:0}.product-template--contemporary .property__value a.btn-class i.material-icons{cursor:pointer;font-size:24px;margin-top:4px;color:#000}.product-template--contemporary .product-main__content .product__property{display:flex;flex-wrap:wrap;margin:0 0 16px 0}.product-template--contemporary .product-main__content .product__property p{padding:4px 8px 0 0;margin:4px 8px 0 0;display:inline-flex;align-self:center}.product-template--contemporary .product-main__content .product__property p span{height:16px;width:16px;top:.2em;margin-right:12px}.product-template--contemporary .product-main__content .product__property .property__title .tooltip__content svg{margin-left:6px;width:16px;display:flex;fill:#000}.product-template--contemporary .product-main__content .product__property .property__title .tooltip__content svg:hover{cursor:pointer}.product-template--contemporary .product-main__content .tooltip__content{margin-right:12px}.product-template--contemporary .product-main__content .product__property img{margin-right:8px}.tooltip>.tooltip-inner{background-color:red}.tooltip .arrow{background-color:blue!important}.tooltip .tooltip-inner{background-color:red!important}.product-template--contemporary .product-main__content .product__block--reviews{width:50%}.product-template--contemporary .product-main__content .reviews__wrapper .reviews__sort{margin-bottom:20px}.product-template--contemporary .product-main__content .reviews__wrapper a{background-color:#fc0;outline:0;color:#000;border-radius:10px;text-decoration:none;padding:16px;font-weight:700}.product-template--contemporary .product-main__content .reviews__wrapper a:hover{cursor:pointer}.product-template--contemporary .hook__product-add-review p{top:.3em}.product-template--contemporary .product__reviews{margin-top:32px}.product-template--contemporary .product__reviews .product__review{margin-bottom:12px;padding:16px;background-color:#F6F5F5;border-radius:10px}.product-template--contemporary .product__reviews .product__review .reviews__stars{margin-bottom:0}.product-template--contemporary .product__reviews .product__review .reviews__stars svg{width:16px;height:16px;fill:#ffcd00}.product-template--contemporary .product__reviews .product__review p,.product-template--contemporary .product__reviews .product__review span{font-size:14px;margin:0}.product-template--contemporary .product__reviews .product__review span{color:#595959}.product-template--contemporary .dialog--reviews .dialog__content .dialog__product{display:flex;margin:20px 0 50px 0}.product-template--contemporary .dialog--reviews .dialog__content .dialog__product img{max-width:140px;padding-right:24px}.product-template--contemporary .dialog--reviews .dialog__content .product__info{display:flex;flex-direction:column;justify-content:space-evenly}.product-template--contemporary .dialog--reviews .dialog__content .product__info .product__title{display:block;margin-bottom:20px}.product-template--contemporary .dialog--reviews .dialog__content .product__info .review__note{font-size:14px;color:#656565}.product-template--contemporary .dialog--reviews .dialog__content .form-group{margin-bottom:20px}.product-template--contemporary .dialog--reviews .dialog__content .form-group textarea{min-height:60px;font-size:14px;line-height:20px;width:100%;padding:12px 16px 12px 16px;outline:none;background-color:#F6F5F5;border:2px solid #fff0;border-radius:0;resize:none;transition:.4s;border-radius:10px}.product-template--contemporary .dialog--reviews .dialog__content .form-group input{height:40px;font-size:14px;line-height:20px;width:100%;padding:12px 16px 12px 16px;outline:none;background-color:#F6F5F5;border:2px solid #fff0;border-radius:0;transition:.4s;border-radius:10px}.product-template--contemporary .dialog--reviews .dialog__content .form-group textarea:focus,.product-template--contemporary .dialog--reviews .dialog__content .form-group input:focus{outline:none;border:2px solid #fc0}.product-template--contemporary .dialog--reviews .dialog__content .reviews__send{display:block;text-align:center}.product-template--contemporary .dialog__content a.add__button{width:100%;max-width:100%;height:40px;border:#fff0;border-radius:10px;display:table-cell}.product-template--contemporary .dialog__content p.review__button__text{vertical-align:middle;display:inline-block;top:.1em;position:relative;margin-top:8px}@media (max-width:991px){.product-template--contemporary .product-header__block-right{width:100%}.product-template--contemporary .product-main__container{margin-bottom:20px}.product-template--contemporary .product-question .question__button{height:40px}.product-template--contemporary .product-main__content .product__block--reviews{width:100%}.product-template--contemporary .product-main__content .reviews__wrapper a{padding:12px 16px 12px 16px}}@media (min-width:0) and (max-width:768px){.product-template--contemporary .product-header__block-right .product-order input{width:80px;height:40px}.product-template--contemporary .compare-button-container{height:auto;max-height:40px}.product-template--contemporary .product-favourite{height:40px}.product-template--contemporary .product-header__block-right .product__quantity .minus__amount,.product-template--contemporary .product-header__block-right .product__quantity .plus__amount{width:24px;height:40px;line-height:40px}.product-template--contemporary .product-main__content{font-size:14px;line-height:20px}}@media (max-width:480px){.product-template--contemporary .nav-tabs>li a{border:none!important;border-bottom:2px solid #F6F5F5!important}.product-template--contemporary .product-main__content a.nav-link{display:block;padding-left:0}.product-template--contemporary .product-main__content .tab-content{margin-top:16px}}#QuotationRequest .quotation-product .product-info input{border-radius:0}#QuotationRequest .quotation-product .product-info .stepper .minus{border-radius:10px 0 0 10px}#QuotationRequest .quotation-product .product-info .stepper .plus{border-radius:0 10px 10px 0}#QuotationRequest .quotation-product .product-info .stepper .minus i,.quotation-product .product-info .stepper .plus i{line-height:0!important}#QuotationRequest .quotation-product{margin-bottom:16px}#QuotationRequest{word-break:break-all}.product-template--contemporary .page__product__bundle{margin-bottom:20px}.product-template--contemporary .page__product__bundle .slick-track{margin-left:0}.product-template--contemporary .page__product__bundle .product__bundle{outline:none}.product-template--contemporary .page__product__bundle a{outline:none}.product-template--contemporary .page__product__bundle .product-bundle{margin-bottom:16px;background:#fff}.product-template--contemporary .page__product__bundle .bundle__wrapper{padding:16px;border:1px solid #e3e3e3;border-radius:10px;align-items:center}.product-template--contemporary .page__product__bundle .content__title--bundle{display:block;margin:0;padding:16px;font-weight:700;background:#fff;border:1px solid #e3e3e3;border-bottom:0;border-radius:10px 10px 0 0}.product-template--contemporary .page__product__bundle .content__title--bundle a{color:#000}.product-template--contemporary .page__product__bundle .content__title--bundle span{font-size:14px;font-weight:400;display:block}.product-template--contemporary .page__product__bundle h2.block__title{background:none!important;color:#000000!important;margin:0 0 16px 0!important;padding:0!important;text-align:left!important}.product-template--contemporary .page__product__bundle .content__title--bundle+.bundle__wrapper{border-radius:0 0 10px 10px}.product-template--contemporary .page__product__bundle .bundle__product{margin-bottom:8px;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center}.product-template--contemporary .page__product__bundle .bundle__image{position:relative;width:64px;height:64px;border-radius:10px;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}.product-template--contemporary .page__product__bundle .bundle__image img{position:absolute;top:50%;left:50%;max-width:64px;max-height:64px;-webkit-transform:translate(-50%,-50%);-moz-transform:translate(-50%,-50%);-ms-transform:translate(-50%,-50%);-o-transform:translate(-50%,-50%);transform:translate(-50%,-50%)}.product-template--contemporary .page__product__bundle .bundle__text{padding-left:16px}.product-template--contemporary .page__product__bundle .bundle__attributes{color:#595959}.product-template--contemporary .page__product__bundle .bundle__text a{color:#000}.product-template--contemporary .page__product__bundle .bundle__product--small .bundle__image{height:48px}.product-template--contemporary .page__product__bundle .bundle__product--small .bundle__image img{max-width:64px;max-height:64px}.product-template--contemporary .page__product__bundle .bundle__plus{width:24px;height:24px;margin:0 0 8px 20px}.product-template--contemporary .page__product__bundle .bundle__plus svg{width:24px;height:24px;fill:#C4C4C4}.product-template--contemporary .page__product__bundle .bundle__info{margin-top:20px}.product-template--contemporary .page__product__bundle .bundle__row{margin-top:10px;flex-direction:column;display:flex}.product-template--contemporary .page__product__bundle .bundle__row:last-of-type{margin-bottom:8px}.product-template--contemporary .page__product__bundle .bundle__discount{font-weight:700}.product-template--contemporary .page__product__bundle .product__bundle .bundle__info .bundle__items{margin-bottom:8px}.product-template--contemporary .page__product__bundle .product__bundle .bundle__info .bundle__price{margin-bottom:4px}.product-template--contemporary .page__product__bundle .product__bundle .bundle__info .bundle__price--old,.product-template--contemporary .page__product__bundle .product__bundle .bundle__info .bundle__price--new{display:block;font-size:14px}.product-template--contemporary .page__product__bundle .product__bundle .bundle__info .bundle__price--new{font-size:14px;font-weight:400;color:#000}.product-template--contemporary .page__product__bundle .product__bundle .bundle__info .bundle__price--old{position:relative;color:#999;display:block}.product-template--contemporary .page__product__bundle .product__bundle .bundle__info .bundle__price--old .old__price{display:inline-block;position:relative}.product-template--contemporary .page__product__bundle .product__bundle .bundle__info .bundle__price--old .old__price::before{content:'';position:absolute;top:50%;right:0;left:0;height:1px;background:#F44336;-webkit-transform:translateY(-50%);-moz-transform:translateY(-50%);-ms-transform:translateY(-50%);-o-transform:translateY(-50%);transform:translateY(-50%)}.product-template--contemporary .page__product__bundle h2.block__title{font-size:24px;background:none;padding:0;color:#000;display:block;margin:0 0 16px 0;text-align:left}.product-template--contemporary .page__product__bundle .bundle__info button,.product-template--contemporary .page__product__bundle .bundle__info a{display:block;background-color:#fc0;outline:0;color:#000;text-decoration:none;border-radius:10px;text-align:center;padding:8px;font-weight:700}.product-template--contemporary .page__product__bundle .bundle__info button:hover,.product-template--contemporary .page__product__bundle .bundle__info a:hover{cursor:pointer}.product-template--contemporary .page__product__bundle .bundle__info a.product__button{width:400px;max-width:100%}.attribute-container{padding:24px}.selected-attribute-title,.unselected-attribute-title{font-size:16px;line-height:32px}@media (min-width:992px){.product-template--contemporary .page__product__bundle .bundle__wrapper{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}.product-template--contemporary .page__product__bundle .bundle__image{display:block;margin:0 auto 8px}.product-template--contemporary .page__product__bundle .bundle__product{display:block;max-width:160px;text-align:center;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}.product-template--contemporary .page__product__bundle .bundle__product--small{margin:0 12px;-webkit-flex-shrink:1;-moz-flex-shrink:1;-ms-flex-negative:1;flex-shrink:1}.product-template--contemporary .page__product__bundle .bundle__text{padding-left:0}.product-template--contemporary .page__product__bundle .bundle__plus{margin:8px 12px;align-self:center}.product-template--contemporary .page__product__bundle .bundle__info{min-width:224px;margin-top:0;margin-left:auto;padding-left:24px;flex-shrink:0;justify-content:space-evenly;display:flex;flex-direction:column}.product-template--contemporary .page__product__bundle .bundle__row{margin-top:0}}.product-template--contemporary .slick-prev:before,.product-template--contemporary .slick-next:before{opacity:.9}.product-template--contemporary .page__viewed-by-others,.product-template--contemporary .page__most-viewed,.product-template--contemporary .page__viewed-recently,.product-template--contemporary .page__product__relevant{color:#000;margin-bottom:40px}.product-template--contemporary .page__viewed-by-others .slick-track,.product-template--contemporary .page__most-viewed .slick-track,.product-template--contemporary .page__viewed-recently .slick-track,.product-template--contemporary .page__product__relevant .slick-track{margin-left:0}.product-template--contemporary .page__viewed-by-others .others__block,.product-template--contemporary .page__viewed-by-others .others__block:hover,.product-template--contemporary .page__viewed-by-others .others__block:active,.product-template--contemporary .page__viewed-by-others .others__block:focus,.product-template--contemporary .page__most-viewed .mostviewed__block,.product-template--contemporary .page__most-viewed .mostviewed__block:hover,.product-template--contemporary .page__most-viewed .mostviewed__block:active,.product-template--contemporary .page__most-viewed .mostviewed__block:focus,.product-template--contemporary .page__viewed-recently .viewed__block,.product-template--contemporary .page__viewed-recently .viewed__block:hover,.product-template--contemporary .page__viewed-recently .viewed__block:active,.product-template--contemporary .page__viewed-recently .viewed__block:focus,.product-template--contemporary .page__product__relevant .relevant__block,.product-template--contemporary .page__product__relevant .relevant__block:hover,.product-template--contemporary .page__product__relevant .relevant__block:active,.product-template--contemporary .page__product__relevant .relevant__block:focus{margin-right:16px;outline:none}.product-template--contemporary .page__viewed-by-others .others__image,.product-template--contemporary .page__most-viewed .mostviewed__image,.product-template--contemporary .page__viewed-recently .viewed__image,.product-template--contemporary .page__product__relevant .relevant__image{position:relative;margin-bottom:8px;background-position:center;background-repeat:no-repeat;padding-bottom:75%}.product-template--contemporary .page__viewed-by-others .others__image img,.product-template--contemporary .page__most-viewed .mostviewed__image img,.product-template--contemporary .page__viewed-recently .viewed__image img,.product-template--contemporary .page__product__relevant .relevant__image img{position:absolute;top:0;right:0;bottom:0;left:0;width:auto;max-width:100%;height:100%;object-fit:cover;margin:auto 0}.product-template--contemporary .page__viewed-by-others .others__title,.product-template--contemporary .page__most-viewed .mostviewed__title,.product-template--contemporary .page__viewed-recently .viewed__title,.product-template--contemporary .page__product__relevant .relevant__title{margin-bottom:8px;max-width:30ch;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}.product-template--contemporary .page__viewed-by-others .others__title a,.product-template--contemporary .page__viewed-by-others .others__title:hover,.product-template--contemporary .page__viewed-by-others .others__title:active,.product-template--contemporary .page__viewed-by-others .others__title:focus,.product-template--contemporary .page__most-viewed .mostviewed__title a,.product-template--contemporary .page__most-viewed .mostviewed__title:hover,.product-template--contemporary .page__most-viewed .mostviewed__title:active,.product-template--contemporary .page__most-viewed .mostviewed__title:focus,.product-template--contemporary .page__viewed-recently .viewed__title a,.product-template--contemporary .page__viewed-recently .viewed__title:hover,.product-template--contemporary .page__viewed-recently .viewed__title:active,.product-template--contemporary .page__viewed-recently .viewed__title:focus,.product-template--contemporary .page__product__relevant .relevant__title a,.product-template--contemporary .page__product__relevant .relevant__title:hover,.product-template--contemporary .page__product__relevant .relevant__title:active,.product-template--contemporary .page__product__relevant .relevant__title:focus{color:#000;font-size:14px;line-height:20px;font-weight:700;outline:none}.product-template--contemporary .page__viewed-by-others .reviews__star svg,.product-template--contemporary .page__most-viewed .reviews__star svg,.product-template--contemporary .page__viewed-recently .reviews__star svg,.product-template--contemporary .page__product__relevant .reviews__star svg{width:16px;height:16px;fill:#ffcd00}.product-template--contemporary .page__viewed-by-others .show__prices,.product-template--contemporary .page__most-viewed .show__prices,.product-template--contemporary .page__viewed-recently .show__prices,.product-template--contemporary .page__product__relevant .show__prices{height:auto!important;margin-bottom:8px}.product-template--contemporary .page__viewed-by-others .show__prices>div,.product-template--contemporary .page__most-viewed .show__prices>div,.product-template--contemporary .page__viewed-recently .show__prices>div,.product-template--contemporary .page__product__relevant .show__prices>div{display:flex}.product-template--contemporary .page__viewed-by-others .show__prices>div>div,.product-template--contemporary .page__most-viewed .show__prices>div>div,.product-template--contemporary .page__viewed-recently .show__prices>div>div,.product-template--contemporary .page__product__relevant .show__prices>div>div{margin-right:4px}.product-template--contemporary .page__viewed-by-others .product__price span,.product-template--contemporary .page__most-viewed .product__price span,.product-template--contemporary .page__viewed-recently .product__price span,.product-template--contemporary .page__product__relevant .product__price span{color:#000;font-size:14px;line-height:20px;font-weight:400}.product-template--contemporary .page__viewed-by-others .product__price--from span,.product-template--contemporary .page__most-viewed .product__price--from span,.product-template--contemporary .page__viewed-recently .product__price--from span,.product-template--contemporary .page__product__relevant .product__price--from span{color:#595959}.product-template--contemporary .page__viewed-by-others button.primary,.product-template--contemporary .page__viewed-by-others a.primary,.product-template--contemporary .page__most-viewed button.primary,.product-template--contemporary .page__most-viewed a.primary,.product-template--contemporary .page__viewed-recently button.primary,.product-template--contemporary .page__viewed-recently a.primary,.product-template--contemporary .page__product__relevant button.primary,.product-template--contemporary .page__product__relevant a.primary{background-color:#fc0;outline:0;color:#000;text-decoration:none}.product-template--contemporary .page__viewed-by-others .product__button,.product-template--contemporary .page__most-viewed .product__button,.product-template--contemporary .page__viewed-recently .product__button,.product-template--contemporary .page__product__relevant .product__button{width:100%;height:40px;border:#fff0;border-radius:10px;display:table-cell}.product-template--contemporary .page__viewed-by-others a.product__button,.product-template--contemporary .page__most-viewed a.product__button,.product-template--contemporary .page__viewed-recently a.product__button,.product-template--contemporary .page__product__relevant a.product__button{display:block;max-width:100%}.product-template--contemporary .page__viewed-by-others .product__button__svg,.product-template--contemporary .page__viewed-by-others .product__button__text,.product-template--contemporary .page__viewed-by-others .product__button__text-only,.product-template--contemporary .page__most-viewed .product__button__svg,.product-template--contemporary .page__most-viewed .product__button__text,.product-template--contemporary .page__most-viewed .product__button__text-only,.product-template--contemporary .page__viewed-recently .product__button__svg,.product-template--contemporary .page__viewed-recently .product__button__text,.product-template--contemporary .page__viewed-recently .product__button__text-only,.product-template--contemporary .page__product__relevant .product__button__svg,.product-template--contemporary .page__product__relevant .product__button__text,.product-template--contemporary .page__product__relevant .product__button__text-only{vertical-align:middle;display:inline-block;position:relative}.product-template--contemporary .page__viewed-by-others .product__button__text-only,.product-template--contemporary .page__most-viewed .product__button__text-only,.product-template--contemporary .page__viewed-recently .product__button__text-only,.product-template--contemporary .page__product__relevant .product__button__text-only{margin-top:10px}.max-width{margin-top:40px}.form-inline .form-group{margin-bottom:16px}.form-inline .form-group input{margin-bottom:16px}.form-inline .form-group input:focus{border:2px solid #fc0}.form-inline .form-group select{background-color:#F6F5F5;border:2px solid #fff0;border-radius:10px;height:40px;padding:0 16px 0 16px;outline:none;font-size:14px;line-height:20px;font-weight:400;appearance:none;-webkit-appearance:none;-moz-appearance:none;background-image:url("data:image/svg+xml;utf8,<svg fill='black' height='24' viewBox='0 0 24 24' width='24' xmlns='http://www.w3.org/2000/svg'><path d='M7 10l5 5 5-5z'/><path d='M0 0h24v24H0z' fill='none'/></svg>");background-repeat:no-repeat;background-position-x:98%;background-position-y:7px;margin-bottom:16px}.form-inline .form-group select:hover{cursor:pointer;border:2px solid #fc0}.order-group{border-bottom:2px solid #F6F5F5;border-radius:10px}.fa.fa-chevron-up,.fa.fa-chevron-down{color:#132A32}.orderfield-help{font-size:14px;font-weight:400;color:#8B8786}#page-ma{margin-top:40px}#ma-menu{padding:16px 0 0 0;border:none;border-radius:10px;box-shadow:0 8px 10px 0 rgb(0 0 0 / .04)}#ma-menu #ma-creditpoints{font-size:14px}#ma-menu .ma-menu-toggle .bar-one,#ma-menu .ma-menu-toggle .bar-two,#ma-menu .ma-menu-toggle .bar-three{background-color:#132A32;border-radius:10px;height:1px;width:16px}#ma-menu .ma-menu-toggle .toggle-text{font-size:10px;color:#132A32;line-height:20px;font-weight:700;border-radius:10px;bottom:-12px;left:40%}#ma-menu h3{font-size:16px;line-height:24px;font-weight:700;display:inline-block;vertical-align:middle;padding-right:8px}#ma-menu h3 span{font-size:16px;line-height:24px;font-weight:700;display:inline;vertical-align:baseline}#ma-menu a{color:#132A32}#ma-menu a i{font-size:16px}#ma-menu a span{font-size:14px;font-weight:700;margin-left:8px}#ma-menu a:hover,#ma-menu a.active{background-color:#fc0}#ma-table{border:2px solid #F6F5F5;border-radius:10px}#ma-table .ma-table-header{border-bottom:2px solid #F6F5F5}#ma-table .ma-label-status{border-radius:10px;font-weight:700}#ma-table .ma-table-content i{color:#132A32}#ma-table .ma-table-row-content::before{background-image:linear-gradient(to right,#F6F5F5 50%,#fff0 0%)}#ma-table .ma-table-col-price{text-align:right}.ma-table-inner{border:2px solid #F6F5F5;border-radius:10px}.ma-table-inner-header .table-content-row>div[class^="table-column"]{border-bottom:2px solid #F6F5F5}.table-content-row-product{border-bottom:2px solid #F6F5F5}.table-column-product,.table-column-price,.table-column-price span,.table-column-total{font-size:14px;color:#132A32}.table-column-price span{font-weight:700}.product-attribute,.table-column-product-number,.table-column-price{font-style:normal;font-weight:400;font-size:14px}.table-column-total span,.table-column-product-number span{font-size:14px}.pull-right .NoBgButton>button.close_button{padding-right:20px!important}.btn-basic,.close_button,.ok_button{height:40px;padding:10px 16px 12px 16px;width:auto;border:#fff0;border-radius:10px;outline:0;font-size:14px;color:#132A32;line-height:20px;font-weight:700}.btn-basic[disabled]{opacity:.2}a.tooltips span{border-radius:10px;background-color:#132A32;font-size:14px}a.tooltips span::after{border-top:8px solid #132A32}.wishlist-login-intro,.wishlist-login-section{border-radius:10px}.wishlist-login-intro a,.wishlist-login-section a{color:#000;text-decoration:underline}.HeaderToggle.wishlist-header a{margin-top:40px}.HeaderToggle h3{line-height:14px}.wishlist-buy,.wishlist-buy:hover{background-color:#fc0;color:#000000!important;font-weight:700;border:none;border-radius:10px;opacity:1}.HeaderToggle .wishlist-delete,.wishlist-remove,.HeaderToggle .wishlist-delete:hover,.wishlist-remove:hover{color:#E12D39}.wishlist-headerbutton{border-radius:10px;margin-right:8px;margin-left:0}.wishlists{display:none}.container-content .wishlists{display:none}.ContentContainer.wishlists{border-radius:10px;border:2px solid #F6F5F5}.container-content .wishlists .wishlist-row{color:#000;font-size:14px}.container-content .wishlists .wishlist-row a{color:#000;font-size:14px}.container-content .wishlist-text{color:#595959;font-size:14px}#EditWishlistNotificationForm p,#EditWishlistNotificationForm div{font-size:14px;color:#000}#EditWishlistNotificationForm input{height:16px;background-color:#000}#EditWishlistNotificationDialog{color:#000}@media (min-width:992px){.table-content-row-product>div[class^="table-column"]{border-bottom:2px solid #F6F5F5}}.blogs .header-page-title{font-size:14px;color:#000}.blogs .blog-author{padding-top:4px}.blogs .content-page-link,.blog .content-page-link{font-size:14px;color:#000;text-decoration:underline}.blogs .content-page-text{font-size:14px;color:#000}.blog .content-page-text{font-size:16px;line-height:24px;color:#000}.blogs .hr,.blog .hr{height:2px;border-radius:10px;background-color:#F6F5F5}.blog .hr{margin-top:16px;margin-bottom:16px}.blog{margin-top:20px}@media (max-width:768px){.blogs .content-page-link,.blog .content-page-link{font-size:14px;color:#000;text-decoration:underline}.blogs .content-page-text{font-size:14px;color:#000}.blog .content-page-text{font-size:14px;line-height:18px;color:#000}}.c-blog{display:flex;flex-wrap:wrap;text-decoration:none;color:#000;padding-right:0;padding-left:0;margin-top:40px;margin-bottom:40px}.spacer-l-top{margin-top:0}.c-blog-link,.c-blog-link:hover,.c-blog-link:active,.c-blog-link:focus{color:#000;text-decoration:none}.c-blog-item{line-height:20px;font-weight:400}.post-image{position:relative;margin-bottom:8px;background-position:center;background-repeat:no-repeat;padding-bottom:75%}.post-image img{position:absolute;top:0;right:0;bottom:0;left:0;width:auto;max-width:100%;height:100%;object-fit:cover;margin:auto 0}.post-data h4{margin-bottom:8px}.post-data p{margin-top:8px}.c-blog-info>span{color:#595959}.c-blog-info a{text-decoration:underline;color:#000}.home-images .home-images-container img{width:100%;border-radius:0}.PageElement-contact-form,.PageElement-conditions,.PageElement-mailinglist-opt-in{background-color:#F6F5F5;border-radius:10px;padding:40px}.PageElement-contact-form input[type="text"].form-control,.PageElement-contact-form input[type="password"].form-control,.PageElement-contact-form textarea{background-color:#FFF;border-radius:10px}.PageElement-contact-form .form-horizontal.contact-page-form label{font-size:14px!important;font-weight:400!important}.PageElement-contact-form .form-horizontal.contact-page-form .text-required{font-style:normal;font-size:14px!important;font-weight:400!important;color:#595959!important}.PageElement-contact-form .form-horizontal .form-group{margin-right:0;margin-left:0}#SearchContainer input#ProductSearchInput{border-radius:10px 0 0 10px!important}#SearchContainer #ProductSearch .search-btn{border-radius:0 10px 10px 0!important}#SearchContainer #ProductSearch .search-more{border-radius:10px}#ProductContainer .products{margin:0}#ProductContainer{margin-top:40px}#SearchContainer .ProductSorting.spacer-s-top{margin-top:0}#ProductSearch .search-radio{margin-bottom:16px;padding-bottom:16px}#ProductSearch .search-radio input[type=radio]{height:auto}#ProductSearch #spanSearch a:first-of-type span.StandardButton,#ProductSearch #spanSearch a:first-of-type span.standard__button{margin-right:8px}.ProductSorting select{height:40px;background-position-x:98%;background-position-y:6px}#liveSearchContent{background:#fff;border:2px solid #F6F5F5;margin-top:56px;border-radius:10px}.Livesearch-Products{padding:16px}.StandardButton.LiveSearch-ShowMore,.standard__button.LiveSearch-ShowMore{width:100%}.NewsletterSubscriptionButton,.ProductOrderButton,.ui-dialog-buttonset .ui-button.btn-primary,.wishlist-buy,#ma-personal .btn.btn-primary,.product-order__button,.RegistrationButton,.LoginButton,.MailSubmitButton,.cta__button.cta__primary,.btn-basic,.StandardButton,.standard__button,.cs-button,.cs-button--primary,.takeout-checker .header__order-choice label,.takeout-checker button,.product-template--contemporary .dialog__content a.add__button,#SmallBasket .cart__footer button,#SmallMobileBasket .cart__footer button,.clean-popup-button.ok_button{background:#FFCC01!important;color:#000000!important}.ui-dialog-buttonset{.btn-default.ui-button,.ProductOrderButton.btn-primary{font-weight:700}}.MailSubmitButton a{color:#000000!important}.NewsletterSubscriptionButton:hover,.ProductOrderButton:hover,.ProductOrderButton.btn-primary:hover,.ui-dialog-buttonset .ui-button.btn-primary:hover,.ui-dialog-buttonset .ui-button.btn-primary .ui-button-text:hover,.wishlist-buy:hover,#ma-personal .btn.btn-primary:hover,.product-order__button:hover,.RegistrationButton:hover,.LoginButton:hover,.MailSubmitButton:hover,.cta__button.cta__primary:hover,.btn-basic:hover,.StandardButton:hover,.StandardButton:focus,.StandardButton:active,.standard__button:hover,.standard__button:focus,.standard__button:active,.cs-button:hover,.cs-button:focus,.cs-button:active,.takeout-checker .header__order-choice input[type="radio"]+label:hover,.product-template--contemporary .dialog__content a.add__button:hover,#SmallBasket .cart__footer button:hover,#SmallMobileBasket .cart__footer button:hover{background:#e6b800!important;color:#000000!important;text-decoration:none}.cs-button:hover,.cs-button:focus,.cs-button:active{text-decoration:none}.cta__button.cta__primary svg g{stroke:#000000!important}.product-template--contemporary .dialog__header .dialog__close svg path{fill:#000000!important}.StandardButton.ContinueShoppingButton,.StandardButton.PasswordForgottenButton,.StandardButton.GoBackButton,#ProductSearch #spanSearch a:first-of-type span.StandardButton,.standard__button.ContinueShoppingButton,.standard__button.PasswordForgottenButton,.standard__button.GoBackButton,#ProductSearch #spanSearch a:first-of-type span.standard__button,.ui-dialog-buttonset .ui-button,.PasswordForgottenButton,.cta__button.cta__secondary,.product-template--contemporary .dialog__header .dialog__close{background:#FDF2C5!important;color:#000000!important}.ui-dialog-buttonset .ui-button:hover,.ui-dialog-buttonset .ui-button .ui-button-text:hover,.PasswordForgottenButton:hover,.cta__button.cta__secondary:hover,.takeout-checker .header__order-choice label:hover,.StandardButton.ContinueShoppingButton:hover,#ProductSearch #spanSearch a:first-of-type span.StandardButton:hover,#ProductSearch #spanSearch a:first-of-type span.StandardButton:focus,#ProductSearch #spanSearch a:first-of-type span.StandardButton:active,.standard__button.ContinueShoppingButton:hover,#ProductSearch #spanSearch a:first-of-type span.standard__button:hover,#ProductSearch #spanSearch a:first-of-type span.standard__button:focus,#ProductSearch #spanSearch a:first-of-type span.standard__button:active,.product-template--contemporary .dialog__header .dialog__close:hover,.subcat__two a:hover,.subcat__button a:hover{color:#000000!important;background:#e6b800!important}.product-template--simple .product__image{opacity:0}.product-template--simple .slick-initialized{opacity:1;transition:opacity .3s ease-in}@media (min-width:992px){.product-template--simple .product__grid--row{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}}@media (min-width:992px){.product-template--simple .page__product__photo{width:60%;height:100%}.product-template--simple .product__column--images{width:100%;padding-bottom:64px}.product-template--simple .product__column--images::after{content:'';position:fixed;z-index:9998;top:0;right:0;bottom:0;left:0;opacity:0;visibility:hidden;background:rgb(0 0 0 / .8);-webkit-transition:opacity 0.3s,visibility 0.3s;-moz-transition:opacity 0.3s,visibility 0.3s;-ms-transition:opacity 0.3s,visibility 0.3s;-o-transition:opacity 0.3s,visibility 0.3s;transition:opacity 0.3s,visibility 0.3s}.product-template--simple .product__column--images.zoomed::after{opacity:1;visibility:visible}}@media (min-width:992px){.product-template--simple .product__column--content{width:40%;padding-bottom:64px;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-direction:normal;-webkit-box-orient:vertical;-webkit-flex-direction:column;-moz-flex-direction:column;-ms-flex-direction:column;flex-direction:column}}.product-template--simple .product__title{margin-bottom:20px}.product-template--simple .product__title h1{margin:0;padding:0}.product-template--simple .title__reviews .reviews__stars{display:inline-block;vertical-align:middle;margin-top:4px}.product-template--simple .reviews__stars svg{width:18px;height:18px;fill:#FFB900}.product-template--simple .title__reviews .reviews__count{display:inline-block;vertical-align:middle;margin-top:3px;margin-left:12px;font-size:.8rem;color:#009FDF;cursor:pointer}@media (min-width:768px){.product-template--simple .title__reviews .reviews__count{font-size:1rem}}.product-template--simple .product__prices{margin-bottom:20px;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;font-size:1.5rem}.product-template--simple .product__prices .prices__wrapper .priceperpiece{font-size:14px}.product-template--simple .product__prices .product__price span,.product-calculator.product-calculator--layout1 .product-calculator__summary--sellprice .product__price span{display:inline-block;vertical-align:middle;font-weight:700;font-size:24px;line-height:32px}.product-template--simple .product__prices .product__price--from span{display:inline-block;vertical-align:middle;font-weight:700;font-size:16px;line-height:24px}.product-template--simple .product__price .price__vat{font-size:1rem;font-weight:400;-webkit-transform:translateY(1px);-moz-transform:translateY(1px);-ms-transform:translateY(1px);-o-transform:translateY(1px);transform:translateY(1px)}.product-template--simple .product__price--from{position:relative;margin-bottom:-4px;opacity:.4;font-size:1rem}.product-template--simple .product__price--from .price__currency,.product-template--simple .product__price--from .price__number{text-decoration:line-through}.product-template--simple .product__price--from .price__vat{text-decoration:line-through}.product-template--simple .page__product__deposit .product__deposit-price{margin-top:10px}.product-template--simple .product__stock svg,.product-template--simple .product__stock span{display:inline-block;vertical-align:middle}.product-template--simple .product__stock--high svg{fill:#2ECC71}.product-template--simple .product__stock--high span{color:#2ECC71}.product-template--simple .product__stock--medium svg{fill:#ffa239}.product-template--simple .product__stock--medium span{color:#ffa239}.product-template--simple .product__stock--low svg{fill:#E74C3C}.product-template--simple .product__stock--low span{color:#E74C3C}.product-template--simple .product__actions{margin-top:20px;margin-bottom:20px;display:flex}@media (min-width:992px){.product-template--simple .product__actions{margin-bottom:0;justify-content:space-between}}.product-template--simple .product__block{position:relative;z-index:1;padding:32px 0;border-top:1px solid #ddd}@media (min-width:992px){.product-template--simple .product__block{padding:24px 0;border-top:0}}.product-template--simple .product__block h2{margin:0 0 16px;padding:0;font-weight:700}.product-template--simple .product__block::after{content:'';position:fixed;top:0;right:0;bottom:0;left:0;background:rgb(0 0 0 / .8);opacity:0;visibility:hidden;-webkit-transition:opacity 0.3s,visibility 0.3s;-moz-transition:opacity 0.3s,visibility 0.3s;-ms-transition:opacity 0.3s,visibility 0.3s;-o-transition:opacity 0.3s,visibility 0.3s;transition:opacity 0.3s,visibility 0.3s}.product-template--simple .product__block.toggled,.product-template--simple .product__block.toggled .block__wrapper{position:fixed;z-index:9999;top:0;bottom:0;left:0;width:80%;min-width:300px;padding:24px 16px;background:#fff;overflow:auto}.product-template--simple .product__block.toggled .block__close{display:block}.product-template--simple .product__block.toggled .block__open{display:none}.product-template--simple .product__block.toggled::after{opacity:1;visibility:visible}.product-template--simple .block__wrapper{display:block}@media (min-width:992px){.product-template--simple .block__wrapper{}}.product-template--simple .block__close,.product-template--simple .block__open{color:#009FDF;cursor:pointer}.product-template--simple .block__close{display:none;text-align:right}.product-template--simple .block__close svg{position:absolute;top:16px;right:16px;fill:#4D4D4D}@media (min-width:992px){.product-template--simple .block__open{color:#009FDF;cursor:pointer}}.product-template--simple .product__dialog{position:fixed;z-index:10001;top:0;right:0;bottom:0;left:0;margin:auto;opacity:0;visibility:hidden;-webkit-transition:opacity 0.3s,visibility 0.3s;-moz-transition:opacity 0.3s,visibility 0.3s;-ms-transition:opacity 0.3s,visibility 0.3s;-o-transition:opacity 0.3s,visibility 0.3s;transition:opacity 0.3s,visibility 0.3s}@media (min-width:768px){.product-template--simple .product__dialog{width:60%;max-width:640px}}.product-template--simple .product__dialog.toggled{opacity:1;visibility:visible}.product-template--simple .product__dialog::after{content:'';position:fixed;top:0;right:0;bottom:0;left:0;background:rgb(0 0 0 / .8)}.product-template--simple .product__dialog h3{margin:0 0 16px}.product-template--simple .product__dialog h3+p{margin:0 0 24px}.product-template--simple .product__dialog .dialog__content{position:absolute;z-index:1;top:64px;right:32px;left:32px;padding:24px 16px;background:#fff;border-radius:5px}.product-template--simple .product__dialog .dialog__close{position:absolute;top:16px;right:16px;cursor:pointer}.product-template--simple .product__dialog .dialog__close svg{width:24px;height:24px;fill:#4D4D4D}.product-template--simple .product__dialog .form__row{margin-bottom:20px}.product-template--simple .product__dialog .form__row--submit{margin-bottom:0;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}.product-template--simple .product__dialog .form__row--submit .product__button{margin-left:auto}.product-template--simple .product__dialog input,.product-template--simple .product__dialog textarea{width:100%;padding:12px 16px;border:1px solid #ddd;border-radius:3px}.product-template--simple .product__dialog input:active,.product-template--simple .product__dialog input:focus,.product-template--simple .product__dialog textarea:active,.product-template--simple .product__dialog textarea:focus{border-color:#009FDF;outline:none}.product-template--simple .content__title{display:block;font-size:1.1rem;font-weight:700}.product-template--simple .product__button{display:inline-block;padding:8px 16px;font-weight:700;text-decoration:none;border-radius:3px;cursor:pointer;-webkit-transition:background 0.3s,color 0.3s,border 0.3s;-moz-transition:background 0.3s,color 0.3s,border 0.3s;-ms-transition:background 0.3s,color 0.3s,border 0.3s;-o-transition:background 0.3s,color 0.3s,border 0.3s;transition:background 0.3s,color 0.3s,border 0.3s}.product-template--simple .product__button--primary{color:#fff;background:#009FDF;border:1px solid #009FDF}.product-template--simple .product__button--order{width:100%;max-width:320px;padding:13px 16px;text-align:center}.product-template--simple .product__button--outline{color:#4D4D4D;border:1px solid #4D4D4D;border-radius:3px;height:40px}.product-template--simple .product__button--outline:hover{color:#fff;background:#4D4D4D;border-color:#4D4D4D}.product-template--simple .page__product__button{width:100%;max-width:320px;text-align:center}.product-template--advanced .page__product__button .cs-button{width:100%}.product-template--simple .button--question{display:block;margin-bottom:8px;color:#4D4D4D;border:1px solid #4D4D4D;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center;-webkit-transition:color 0.3s,background 0.3s;-moz-transition:color 0.3s,background 0.3s;-ms-transition:color 0.3s,background 0.3s;-o-transition:color 0.3s,background 0.3s;transition:color 0.3s,background 0.3s}.product-template--simple .button--question:hover{color:#fff!important;background:#4D4D4D}.product-template--simple .button--question:hover svg{fill:#fff}.product-template--simple .button--question svg{width:16px;height:16px;margin-right:8px;-webkit-transition:fill 0.3s;-moz-transition:fill 0.3s;-ms-transition:fill 0.3s;-o-transition:fill 0.3s;transition:fill 0.3s}.product-template--simple .button--question.button--whatsapp{color:#89C965;border-color:#89C965}.product-template--simple .button--question.button--whatsapp svg{fill:#89C965}.product-template--simple .button--question.button--whatsapp:hover{color:#fff;background:#89C965}.product-template--simple .button--question.button--whatsapp:hover svg{fill:#fff}.product-template--simple .button--question.button--Facebook svg{fill:#3b5998}.product-template--simple .button--question.button--Facebook:hover svg{fill:#fff}.product-template--simple .button--question.button--LinkedIn svg{fill:#0072b1}.product-template--simple .button--question.button--LinkedIn:hover svg{fill:#fff}.product-template--simple .button--question.button--Twitter svg{fill:#1da1f2}.product-template--simple .button--question.button--Twitter:hover svg{fill:#fff}.product-template--simple .button--question.button--facebook{color:#3B5998;border-color:#3B5998}.product-template--simple .button--question.button--facebook svg{fill:#3B5998}.product-template--simple .button--question.button--facebook:hover{color:#fff;background:#3B5998}.product-template--simple .button--question.button--facebook:hover svg{fill:#fff}.product-template--simple .button--question.button--twitter{color:#1DA1F2;border-color:#1DA1F2}.product-template--simple .button--question.button--twitter svg{fill:#1DA1F2}.product-template--simple .button--question.button--twitter:hover{color:#fff;background:#1DA1F2}.product-template--simple .button--question.button--twitter:hover svg{fill:#fff}.product-template--simple .button--question.button--linkedin{color:#0c3c71;border-color:#0c3c71}.product-template--simple .button--question.button--linkedin svg{fill:#0c3c71}.product-template--simple .button--question.button--linkedin:hover{color:#fff;background:#0c3c71}.product-template--simple .button--question.button--linkedin:hover svg{fill:#fff}.product-template--simple .button--question.button--YouTube{color:red;border-color:red}.product-template--simple .button--question.button--YouTube svg{fill:red}.product-template--simple .button--question.button--YouTube:hover{color:#fff;background:red}.product-template--simple .button--question.button--YouTube:hover svg{fill:#fff}.product-template--simple .button--question.button--Instagram{color:#E4405F;border-color:#E4405F}.product-template--simple .button--question.button--Instagram svg{fill:#E4405F}.product-template--simple .button--question.button--Instagram:hover{color:#fff;background:#E4405F}.product-template--simple .button--question.button--Instagram:hover svg{fill:#fff}.product-template--simple .button--question.button--Pinterest{color:#BD081C;border-color:#BD081C}.product-template--simple .button--question.button--Pinterest svg{fill:#BD081C}.product-template--simple .button--question.button--Pinterest:hover{color:#fff;background:#BD081C}.product-template--simple .button--question.button--Pinterest:hover svg{fill:#fff}.product-template--simple .button--question.button--TikTok{color:#000;border-color:#000}.product-template--simple .button--question.button--TikTok svg{fill:#000}.product-template--simple .button--question.button--TikTok:hover{color:#fff;background:#000}.product-template--simple .button--question.button--TikTok:hover svg{fill:#fff}.product-template--simple .button--compare{position:relative}.product-template--simple .button--compare span{display:inline-block;vertical-align:middle}.product-template--simple .button--compare:hover .compare__box{border-color:#fff}.product-template--simple .button--compare:hover .compare__box::before{color:#fff}.product-template--simple .compare__box{position:relative;width:16px;height:16px;margin-right:4px;border:1px solid #4D4D4D;border-radius:3px;-webkit-transition:border-color 0.3s;-moz-transition:border-color 0.3s;-ms-transition:border-color 0.3s;-o-transition:border-color 0.3s;transition:border-color 0.3s}.product-template--simple .compare__box::before{content:'\2713';position:absolute;top:50%;left:50%;color:#4D4D4D;opacity:0;visibility:hidden;-webkit-transform:translate(-50%,-50%);-moz-transform:translate(-50%,-50%);-ms-transform:translate(-50%,-50%);-o-transform:translate(-50%,-50%);transform:translate(-50%,-50%);-webkit-transition:color 0.3s,opacity 0.3s,visibility 0.3s;-moz-transition:color 0.3s,opacity 0.3s,visibility 0.3s;-ms-transition:color 0.3s,opacity 0.3s,visibility 0.3s;-o-transition:color 0.3s,opacity 0.3s,visibility 0.3s;transition:color 0.3s,opacity 0.3s,visibility 0.3s}.product-template--simple .compare__box.checked::before{opacity:1;visibility:visible}.product-template--simple .button--wishlist svg{display:inline-block;vertical-align:middle;width:16px;height:16px;margin-right:4px;fill:#4D4D4D;-webkit-transition:fill 0.3s;-moz-transition:fill 0.3s;-ms-transition:fill 0.3s;-o-transition:fill 0.3s;transition:fill 0.3s}.product-template--simple .button--wishlist span{display:inline-block;vertical-align:middle}.product-template--simple .button--wishlist:hover svg{fill:#fff}.product-template--simple .product__images{margin-bottom:20px}@media (min-width:992px){.product-template--simple .product__images{margin-bottom:0;padding-right:64px}}.product-template--simple .product__images .slick-disabled{opacity:0}.product-template--simple .product__image span{position:relative;display:block;height:160px;cursor:pointer}@media (min-width:768px){.product-template--simple .product__image span{height:320px}}@media (min-width:992px){.product-template--simple .product__image span{height:480px}}.product-template--simple .product__image img{position:absolute;top:50%;left:50%;max-width:100%;max-height:160px;-webkit-transform:translate(-50%,-50%);-moz-transform:translate(-50%,-50%);-ms-transform:translate(-50%,-50%);-o-transform:translate(-50%,-50%);transform:translate(-50%,-50%)}@media (min-width:768px){.product-template--simple .product__image img{max-height:320px}}@media (min-width:992px){.product-template--simple .product__image img{max-height:480px}}.product-template--simple .product__image .slick-next,.product-template--simple .product__image .slick-prev{position:absolute;z-index:1;top:50%;padding:6px 0;background:rgb(255 255 255 / .5);text-align:center;-webkit-transform:translateY(-50%);-moz-transform:translateY(-50%);-ms-transform:translateY(-50%);-o-transform:translateY(-50%);transform:translateY(-50%);-webkit-transition:background 0.3s;-moz-transition:background 0.3s;-ms-transition:background 0.3s;-o-transition:background 0.3s;transition:background 0.3s}.product-template--simple .product__image .slick-next svg,.product-template--simple .product__image .slick-prev svg{display:inline-block;width:32px;height:32px}.product-template--simple .product__image .slick-next:hover,.product-template--simple .product__image .slick-prev:hover{background:rgb(255 255 255 / .9)}.product-template--simple .product__image .slick-next{right:0}.product-template--simple .product__image .slick-prev{left:0}.product-template--simple .product__thumb{margin:auto;text-align:center;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-pack:center;-ms-flex-pack:center;-webkit-justify-content:center;-moz-justify-content:center;justify-content:center}@media (min-width:992px){.product-template--simple .product__thumb{margin-top:20px;max-width:none}}.product-template--simple .product__thumb span{position:relative;display:inline-block;vertical-align:middle;margin:16px 4px 0;max-width:100px;text-align:center;border:1px solid #ddd;border-radius:3px;cursor:pointer;-webkit-box-flex:1;-webkit-flex:1 0 auto;-moz-box-flex:1;-moz-flex:1 0 auto;-ms-flex:1 0 auto;flex:1 0 auto}.product-template--simple .product__thumb span:first-child::before{content:'';display:block;padding-bottom:100%}.product-template--simple .product__thumb span.thumb--hide{display:none}.product-template--simple .product__thumb span.thumb--active{border-color:#009FDF}.product-template--simple .product__thumb span[data-count]::after{content:attr(data-count);position:absolute;z-index:2;top:50%;left:50%;color:#fff;-webkit-transform:translate(-50%,-50%);-moz-transform:translate(-50%,-50%);-ms-transform:translate(-50%,-50%);-o-transform:translate(-50%,-50%);transform:translate(-50%,-50%)}@media (min-width:768px){.product-template--simple .product__thumb span[data-count]::after{font-size:1.2rem}}.product-template--simple .product__thumb span[data-count]::before{content:'';position:absolute;z-index:1;top:0;right:0;bottom:0;left:0;font-weight:700;border-radius:3px;background:rgb(0 0 0 / .6)}.product-template--simple .product__thumb img{position:absolute;top:50%;left:50%;max-width:90%;max-height:90%;-webkit-transform:translate(-50%,-50%);-moz-transform:translate(-50%,-50%);-ms-transform:translate(-50%,-50%);-o-transform:translate(-50%,-50%);transform:translate(-50%,-50%)}.product-template--simple .product__attributes{margin-top:20px}.product-template--simple .product__attribute{margin-top:12px}.product-template--simple .product__attribute .product-variations__picture{display:inline-block;vertical-align:middle;margin:0;margin-right:6px;margin-bottom:16px;cursor:pointer}.product-template--simple .product__attribute .product-variations__picture picture{position:relative;display:block;background:#fff;cursor:pointer;max-height:60px;max-width:60px}.product-template--simple .product__attribute .product-variations__picture img{width:100%}.product-template--simple .product__attribute input{width:100%;padding:12px 16px;border:1px solid #ddd;border-radius:3px}.product-template--simple .product__attribute input:active,.product-template--simple .product__attribute input:focus{border-color:#009FDF;outline:none}.product-template--simple .product__attribute select{width:100%;border-color:#ddd;border-radius:3px;border-width:1px;appearance:none;-webkit-appearance:none;-moz-appearance:none}.product-template--simple .attribute__color{display:inline-block;vertical-align:middle;margin-right:4px;cursor:pointer}.product-template--simple .attribute__color label{position:relative;display:block;width:30px;height:30px;background:#fff;border:1px solid #ddd;border-radius:50%;cursor:pointer}.product-template--simple .attribute__color label span{position:absolute;z-index:1;top:3px;left:3px;display:block;width:22px;height:22px;border-radius:50%;cursor:pointer}.product-template--simple .attribute__color input{display:none}.product-template--simple .attribute__color--selected label{border:1px solid #000}.product-template--simple .content__title--attribute{margin-bottom:8px}.product-template--simple .product__usps{margin-bottom:20px}.product-template--simple .product__usp{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center}.product-template--simple .usp__icon{width:24px;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}.product-template--simple .usp__icon svg{width:24px;height:24px;fill:#2ECC71}.product-template--simple .usp__text{padding-left:8px}.product-template--simple .plusmin__item{margin-bottom:8px;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}.product-template--simple .plusmin__item span{font-size:14px;line-height:22px}.product-template--simple .plusmin__item img{width:16px;height:16px;margin-right:10px}.product-template--simple .plusmin__icon{width:24px;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}.product-minimum-age__icon{border-color:#fc0;color:#fc0}.product-template--simple .product__description{position:relative;margin-bottom:16px;overflow:hidden}@media (min-width:992px){.product-template--simple .product__description{height:auto!important;overflow:visible}}.product-template--simple .product__description::after{content:'';text-align:right;position:absolute;bottom:0;right:0;width:70%;height:1rem;background:linear-gradient(to right,#fff0,white 50%)}@media (min-width:992px){.product-template--simple .product__description::after{display:none}}.product-template--simple .product__description p{margin:0 0 16px}.product-template--simple .product__block--description.toggled .product__description{height:auto!important;margin-bottom:0}.product-template--simple .product__block--properties.toggled .property__group{display:block}.product-template--simple .product__block--properties.toggled .property__group:first-child .product__property:nth-child(n+6){display:flex}.product-template--simple .property__group{display:none;margin:0 0 16px;font-size:1rem}@media (min-width:992px){.product-template--simple .property__group{display:block}}.product-template--simple .property__group:first-child{display:block}.product-template--simple .property__group:first-child .product__property:nth-child(n+6){display:none}.product-template--simple .property__group h4{margin:0 0 4px}.product-template--simple .product__property,.product-template--simple .property__title,.product-template--simple .property__value,.product-template--simple .property__tooltip{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center}.product-template--simple .product__property{padding:4px 0}.product-template--simple .product__property.property--toggle .property__value{justify-content:flex-end}.product-template--simple .product__property.property--toggle i{color:#404040;font-size:16px}.product-template--simple .property__list .property__group--collapsed{display:none}.product-template--simple .product__property:nth-child(even){background:#fafafa}.product-template--simple .collapse__group .product__property{background:none}.product-template--simple .property__title,.product-template--simple .property__value{width:50%;padding-right:8px}@media (min-width:992px){.product-template--simple .property__title{width:33.3333%}}@media (min-width:1200px){.product-template--simple .property__title{width:25%}}.product-template--simple .product__property .property__title img{margin-left:6px}.product-template--simple .product__property .property__title .tooltip__content svg{margin-left:6px;width:16px;display:flex;fill:#009fdf}@media (min-width:992px){.product-template--simple .property__value{width:66.6666%;padding-left:16px}}@media (min-width:1200px){.product-template--simple .property__value{width:75%}}.product-template--simple .property__value--true svg{fill:#2ECC71}.product-template--simple .property__value--false svg{fill:#ddd}.product-template--simple .property__tooltip{position:relative;cursor:pointer}.product-template--simple .property__tooltip::after{content:'';position:absolute;top:2px;left:100%;display:none;width:16px;height:16px;background:#4D4D4D;-webkit-transform:translateX(4px) rotate(45deg);-moz-transform:translateX(4px) rotate(45deg);-ms-transform:translateX(4px) rotate(45deg);-o-transform:translateX(4px) rotate(45deg);transform:translateX(4px) rotate(45deg)}.product-template--simple .property__tooltip.toggled::after,.product-template--simple .property__tooltip.toggled .tooltip__content{display:block}.product-template--simple .product__block--reviews{position:relative}.product-template--simple .product__block--reviews .reviews__sort select{min-width:200px}.product-template--simple .product__block--reviews .reviews__wrapper{display:flex;justify-content:space-between;align-items:flex-end}.product-template--simple .product__review{margin-bottom:20px}.product-template--simple .product__reviews .product__review-approval-text{margin-bottom:20px;font-size:14px}.product-template--simple .product__review p{margin-bottom:8px}.product-template--simple .reviews__stars{margin-bottom:4px}.product-template--simple .reviews__star img{display:inline-block;width:16px;height:16px;margin-right:-2px}@media (min-width:768px){.product-template--simple .reviews__star img{width:20px;height:20px}}.product-template--simple .reviews__author{font-style:italic}.product-template--simple .product__question{padding-top:24px;margin-bottom:32px;border-top:1px solid #ddd;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}@media (min-width:992px){.product-template--simple .product__question{margin-top:auto;margin-bottom:0;border-top:0}}.product-template--simple .question__image{-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}.product-template--simple .question__content{padding-left:16px}.product-template--simple .product__bundle{margin-bottom:16px}.product-template--simple .bundle__wrapper{padding:16px;border:1px solid #ddd;border-radius:3px;align-items:center}@media (min-width:992px){.product-template--simple .bundle__wrapper{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}}.product-template--simple .content__title--bundle{display:block;margin:0;padding:8px 16px;font-weight:700;background:#fafafa;border:1px solid #ddd;border-bottom:0;border-radius:3px 3px 0 0}.product-template--simple .content__title--bundle span{font-size:14px;font-weight:400;display:block}.product-template--simple .content__title--bundle+.bundle__wrapper{border-radius:0 0 3px 3px}.product-template--simple .bundle__product{margin-bottom:8px;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center}@media (min-width:992px){.product-template--simple .bundle__product{display:block;max-width:160px;text-align:center;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}}.product-template--simple .bundle__image{position:relative;width:64px;height:64px;border:1px solid #ddd;border-radius:3px;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}@media (min-width:992px){.product-template--simple .bundle__image{display:block;margin:0 auto 8px}}.product-template--simple .bundle__image img{position:absolute;top:50%;left:50%;max-width:58px;max-height:58px;-webkit-transform:translate(-50%,-50%);-moz-transform:translate(-50%,-50%);-ms-transform:translate(-50%,-50%);-o-transform:translate(-50%,-50%);transform:translate(-50%,-50%)}.product-template--simple .bundle__text{padding-left:16px}.product-template--simple .bundle__free{display:block;color:#2ECC71}@media (min-width:992px){.product-template--simple .bundle__text{padding-left:0}}@media (min-width:992px){.product-template--simple .bundle__product--small{margin:0 12px;-webkit-flex-shrink:1;-moz-flex-shrink:1;-ms-flex-negative:1;flex-shrink:1}}.product-template--simple .bundle__product--small .bundle__image{width:48px;height:48px}.product-template--simple .bundle__product--small .bundle__image img{max-width:40px;max-height:40px}.product-template--simple .bundle__plus{width:24px;height:24px;margin:8px 0 8px 12px}@media (min-width:992px){.product-template--simple .bundle__plus{margin:8px 12px;align-self:center}}.product-template--simple .bundle__plus svg{width:24px;height:24px;fill:#C4C4C4}.product-template--simple .bundle__info{margin-top:20px}.product-template--simple .order__button{margin-top:10px;text-align:center;display:block}@media (max-width:991px){.product-template--simple .order__button{max-width:320px}}.product-template--simple .order__button--false{cursor:not-allowed;opacity:.3}@media (min-width:992px){.product-template--simple .bundle__info{min-width:224px;margin-top:0;margin-left:auto;padding-left:24px;flex-shrink:0;justify-content:space-evenly;display:flex;flex-direction:column}.product-template--simple .bundle__row{margin-top:0}}.product-template--simple .bundle__row{margin-top:10px;flex-direction:column;display:flex}.product-template--simple .bundle__discount{font-weight:700}.product-template--simple .bundle__price--old{text-decoration:line-through;opacity:.4;margin-bottom:4px}.product-template--simple .bundle__price--new{font-weight:700}.product-template--simple .product__related,.product-template--simple .product__viewed,.product-template--simple .product__others,.product-template--simple .product__mostviewed{position:relative;margin-right:-8px;margin-left:-8px}.product-template--simple .product__related .slick-arrow,.product-template--simple .product__viewed .slick-arrow,.product-template--simple .product__others .slick-arrow,.product-template--simple .product__mostviewed .slick-arrow{position:absolute;top:-60px;padding:10px;background:#fafafa;border-radius:3px;cursor:pointer}.product-template--simple .product__related .slick-prev,.product-template--simple .product__viewed .slick-prev,.product-template--simple .product__others .slick-prev,.product-template--simple .product__mostviewed .slick-prev{right:60px}.product-template--simple .product__related .slick-next,.product-template--simple .product__viewed .slick-next,.product-template--simple .product__others .slick-next,.product-template--simple .product__mostviewed .slick-next{right:8px}.product-template--simple .product__related .slick-arrow.slick-disabled,.product-template--simple .product__viewed .slick-arrow.slick-disabled,.product-template--simple .product__others .slick-arrow.slick-disabled,.product-template--simple .product__mostviewed .slick-arrow.slick-disabled{cursor:not-allowed;opacity:.5}@media (min-width:992px){.product-template--simple .product__related,.product-template--simple .product__viewed,.product-template--simple .product__others,.product-template--simple .product__mostviewed{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-flex-wrap:wrap;-moz-flex-wrap:wrap;-ms-flex-wrap:wrap;flex-wrap:wrap}}.product-template--simple .product__related .slick-list,.product-template--simple .product__related .slick-track,.product-template--simple .product__viewed .slick-list,.product-template--simple .product__viewed .slick-track,.product-template--simple .product__others .slick-list,.product-template--simple .product__others .slick-track,.product-template--simple .product__mostviewed .slick-list,.product-template--simple .product__mostviewed .slick-track{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;flex:1}.product-template--simple .product__related .slick-slide,.product-template--simple .product__viewed .slick-slide,.product-template--simple .product__others .slick-slide,.product-template--simple .product__mostviewed .slick-slide{width:25%}@media (min-width:992px){.product-template--simple .product__related .slick-slide,.product-template--simple .product__viewed .slick-slide,.product-template--simple .product__others .slick-slide,.product-template--simple .product__mostviewed .slick-slide{width:25%}}.product-template--simple .product__related .slick-slide>div,.product-template--simple .product__viewed .slick-slide>div,.product-template--simple .product__others .slick-slide>div,.product-template--simple .product__mostviewed .slick-slide>div{height:100%}.product-template--simple .related__block,.product-template--simple .viewed__block,.product-template--simple .others__block,.product-template--simple .mostviewed__block{width:25%;padding-right:8px;padding-left:8px;text-align:center;display:-webkit-box!important;display:-webkit-flex!important;display:-moz-flex!important;display:-ms-flexbox!important;display:flex!important;-webkit-box-direction:normal;-webkit-box-orient:vertical;-webkit-flex-direction:column;-moz-flex-direction:column;-ms-flex-direction:column;flex-direction:column}.product-template--simple .related__container,.product-template--simple .viewed__container,.product-template--simple .others__container,.product-template--simple .mostviewed__container{height:100%;min-height:315px;padding:16px;border:1px solid #ddd;border-radius:3px}.product-template--simple .related__image,.product-template--simple .viewed__image,.product-template--simple .others__image,.product-template--simple .mostviewed__image{position:relative;height:160px;margin-right:auto;margin-bottom:16px;margin-left:auto;padding:0 16px}@media (min-width:992px){.product-template--simple .related__image,.product-template--simple .viewed__image,.product-template--simple .others__image,.product-template--simple .mostviewed__image{width:100%}}.product-template--simple .related__image img,.product-template--simple .viewed__image img,.product-template--simple .others__image img,.product-template--simple .mostviewed__image img{position:absolute;top:0;right:0;bottom:0;left:0;margin:auto;max-height:100%;max-width:100%}.product-template--simple .related__title,.product-template--simple .related__price,.product-template--simple .viewed__title,.product-template--simple .viewed__price,.product-template--simple .others__title,.product-template--simple .others__price,.product-template--simple .mostviewed__title,.product-template--simple .mostviewed__price{display:block}.product-template--simple .related__title,.product-template--simple .viewed__title,.product-template--simple .others__title,.product-template--simple .mostviewed__title{margin-top:auto;margin-bottom:8px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.product-template--simple .product__bulk{margin-top:20px;padding:24px 0;border-top:1px solid #ddd}@media (min-width:992px){.product-template--simple .product__bulk{padding:0;border-top:0}}.product-template--simple .bulk__headers,.product-template--simple .bulk__item{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center}.product-template--simple .bulk__headers{margin-top:8px}.product-template--simple .bulk__headers span{font-weight:700}.product-template--simple .bulk__item{padding:4px 0}.product-template--simple .bulk__item:nth-child(odd){background:#fafafa}.product-template--simple .bulk__amount{flex-basis:20%}.product-template--simple .bulk__price{flex-basis:40%}.product-template--simple .bulk__from{text-decoration:line-through;opacity:.5}.product-template--simple .product__add .page__product__buttons{margin-top:20px;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}.product-template--simple .page__product__amount .add__amount{position:relative;height:40px;margin-right:15px;border:1px solid #DDD;border-radius:3px;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}.product-template--simple .page__product__amount input{width:100%;height:100%;padding:0 40px;border:0;text-align:center}.product-template--simple .page__product__amount input:focus{outline:none}.product-template--simple .page__product__amount span{position:absolute;top:0;bottom:0;width:36px;background:#fafafa;cursor:pointer}.product-template--simple .page__product__amount span svg{position:absolute;top:50%;left:50%;fill:#4D4D4D;-webkit-transform:translate(-50%,-50%);-moz-transform:translate(-50%,-50%);-ms-transform:translate(-50%,-50%);-o-transform:translate(-50%,-50%);transform:translate(-50%,-50%)}.product-template--simple .amount__minus{left:0;border-right:1px solid #DDD}.product-template--simple .amount__plus{right:0;border-left:1px solid #DDD}.product-template--simple .bundle__discounttekst p,.product-template--simple .minimum-order-message,.product-template--simple .error-messages{font-size:14px;font-weight:700;margin-bottom:14px;margin-top:6px;display:block}.product-template--simple .bundle__discounttekst p,.product-template--simple .minimum-order-message{color:#999}.product-template--simple .error-messages{color:#E74C3C;margin-bottom:0}.product-template--simple .dialog{position:fixed;z-index:10000;top:0;left:0;visibility:hidden;width:100%;height:100%}.product-template--simple .dialog.dialog--visible{visibility:visible}.product-template--simple .dialog__overlay{position:fixed;z-index:10;top:0;left:0;width:100%;height:100%;background:hsl(0 0% 0% / .5);visibility:hidden;opacity:0;transition:visibility 0s linear 0.3s,opacity 0.3s}.product-template--simple .dialog.dialog--visible .dialog__overlay{opacity:1;visibility:visible;transition-delay:0s}.product-template--simple .dialog__wrapper{position:absolute;z-index:9999;top:1em;right:24px;left:24px;margin:0 auto;max-width:500px;max-height:100%;overflow-y:auto;background-color:#fff}.product-template--simple .dialog--transition{transition:all 0.3s 0.12s;transform:translateY(-10%);opacity:0}.product-template--simple .dialog.dialog--visible .dialog--transition{transform:translateY(0);opacity:1}.product-template--simple .dialog__header{display:flex;align-items:center;justify-content:center;position:relative;background-color:#F5F5F5;height:60px}.product-template--simple .dialog__heading{font-size:14px;color:#000;text-transform:uppercase;margin:0;padding:0;-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.product-template--simple .dialog__header .dialog__close{position:absolute;right:10px;top:10px;width:40px;height:40px;padding:5px;transition:.4s;cursor:pointer;background:#fc0}.product-template--simple .dialog__header .dialog__close:hover{opacity:.8}.product-template--simple .dialog__header .dialog__close svg{width:30px}.product-template--simple .dialog__header .dialog__close svg path{fill:#fff}.product-template--simple .dialog__body{padding:40px;color:#000}.product-template--simple .dialog__content .content__title{display:block;text-align:center;font-weight:600;font-size:12px;color:#000;text-transform:uppercase}.product-template--simple .dialog__content .content__subtitle{display:block;font-size:12px;color:#999;text-align:center}.product-template--simple .product__keywords .product__keyword{display:inline-block;margin-right:6px}.product-template--simple .product__keywords .product__keyword a{cursor:pointer;color:#009fdf;font-size:14px}.product-template--simple .dialog--reviews .dialog__content .dialog__product{display:flex;margin:20px 0 50px 0}.product-template--simple .dialog--reviews .dialog__content .dialog__product img{max-width:140px;padding-right:24px}.product-template--simple .dialog--reviews .dialog__content .product__info{display:flex;flex-direction:column;justify-content:space-evenly}.product-template--simple .dialog--reviews .dialog__content .product__info .product__title{display:block;margin-bottom:20px}.product-template--simple .dialog--reviews .dialog__content .product__info .review__note{font-size:14px;color:#656565}.product-template--simple .dialog--reviews .dialog__content .form-group{margin-bottom:20px}.product-template--simple .dialog--reviews .dialog__content .form-group textarea{min-height:60px;font-size:12px;width:100%;padding:10px;outline:none;border:1px solid #b1b1b1;border-radius:0;resize:none;transition:.4s}.product-template--simple .dialog--reviews .dialog__content .form-group input{height:40px;font-size:12px;width:100%;padding:0 10px;outline:none;border:1px solid #b1b1b1;border-radius:0;transition:.4s}.product-template--simple .dialog--reviews .dialog__content .form-group textarea:focus,.product-template--simple .dialog--reviews .dialog__content .form-group input:focus{outline:none;border:1px solid #000}.product-template--simple .dialog--reviews .dialog__content .reviews__send{display:block;text-align:center}.product-template--simple .product__column.product__column--uploads{margin-top:20px}.product-template--simple .page__product__upload .uploads__title{margin-bottom:10px}.product-template--simple .page__product__upload .product__upload{display:inline-block;margin-right:4px}.product-template--simple .page__product__upload .product__upload label{text-transform:none;color:#999}.product-template--simple .page__product__upload .product__upload span{display:block}.product-template--simple .page__product__upload .product__upload label{display:block;font-size:14px}.product-template--simple .page__product__upload .product__upload .upload__wrapper{margin-top:6px}.product-template--simple .page__product__upload .product__uploads{display:flex}.product-template--simple .page__product__upload .hook__product-upload--delete{color:#f44336;display:block;margin:10px 0;font-size:14px;cursor:pointer}.dialog.dialog__product-upload .hook__product-upload{margin-top:20px}.dialog.dialog__product-upload .dialog__content p{margin:15px 0 20px 0}.product-template--simple .product__actions .page__wishlist,.product-template--simple .product__actions .page__compare{display:flex;flex-direction:column;text-align:center}@media (min-width:992px){.product-template--simple .product__actions .page__wishlist,.product-template--simple .product__actions .page__compare{flex-grow:1}}.product-template--simple .product__actions .page__compare .compare-button-container{height:100%;display:flex;justify-content:center;min-height:50px}.product-template--simple .product__actions .page__wishlist{margin-right:5px;position:relative}.product-template--simple .product__actions .page__wishlist .wishlist__popup{display:block;width:100%;position:absolute;z-index:1;background:#fff;border-bottom-left-radius:3px;border-bottom-right-radius:3px;border:1px solid #4D4D4D;border-top:0;top:50px;transform:none}.product-template--simple .product__actions .page__wishlist .wishlist__popup .wishlist-dropdown-new{border-radius:0}.product-template--simple .product__actions .page__wishlist .wishlist__popup .wishlist-dropdown-items{padding:10px}.product-template--simple .product__actions .page__wishlist .product__button--outline:hover a{color:#fff}.product-template--simple .product__actions .page__compare .product__button--outline:hover label{color:#fff}.product-template--simple .product__actions .page__wishlist .product__button--outline:hover svg{fill:#fff}.product-template--simple .product__actions .page__compare .compare-button{display:inline-block;max-width:100%;font-size:inherit;font-weight:700;color:initial;padding:0;margin:0}.product-template--simple .product__actions .page__compare .compare-button label{color:#4D4D4D;display:flex;align-items:center;margin:0}.product-template--simple .product__actions .page__compare .comparison-shortlist{color:initial}.product-template--simple .product__actions .page__wishlist svg{width:24px;vertical-align:middle;margin-right:5px}.product-template--simple .product__actions .page__wishlist a{color:#4D4D4D}.product-template--simple .product__add .product__quantity{display:flex;flex-direction:column}.product-template--simple .product__add .product__quantity .quantity__btns{display:flex;height:40px}.product-template--simple .product__add .product__quantity .quantity__btns input{text-align:center;width:120px;border:1px solid #b1b1b1;outline:none;transition:.4s}.product-template--simple .product__add .add__amount select{height:45px;width:160px;padding:0 21px}.product-template--simple .product__add .product__quantity .quantity__btns input:focus{outline:none;border:1px solid #000}.product-template--simple .product__add .product__quantity .quantity__btns .minus,.product-template--simple .product__add .product__quantity .quantity__btns .plus{height:40px;width:40px;background:#fff;border:1px solid #b1b1b1}.product-template--simple .product__add .product__quantity .quantity__btns .minus{border-right:0}.product-template--simple .product__add .product__quantity .quantity__btns .plus{border-left:0}.product-template--simple .product__add .product__quantity .quantity__btns .minus i,.product-template--simple .product__add .product__quantity .quantity__btns .plus i{line-height:38px;color:#000}.lg-backdrop,.lg-outer{z-index:10000}.lg-on{overflow:hidden}.product-template--advanced .slider__nav,.product-template--advanced .slider__for,.product-template--advanced .lastviewed__container,.product-template--advanced .relevant__container,.product-template--advanced .othersviewed__container,.product-template--advanced .mostviewed__container{opacity:0}.product-template--advanced .slick-initialized{opacity:1;transition:opacity .3s ease-in}.product-template--advanced a{text-decoration:none}.product-template--advanced .btn__primary{display:block;margin-top:8px;padding:10px 20px;font-size:14px;background:#000;text-align:center;color:#fff;transition:.4s}.product-template--advanced .btn__primary:hover{opacity:.8}.product-template--advanced .btn__secondary{display:flex;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center;font-size:14px;padding:0 20px;cursor:pointer;height:40px;line-height:40px;-webkit-transition:.4s;-moz-transition:.4s;-ms-transition:.4s;-o-transition:.4s;transition:.4s}.product-template--advanced .btn__secondary--border{border:1px solid #B1B1B1;color:#000}.product-template--advanced .btn__secondary:hover{border:1px solid #000}.product-template--advanced .button--question svg{width:16px;height:16px;margin-right:8px;-webkit-transition:fill 0.3s;-moz-transition:fill 0.3s;-ms-transition:fill 0.3s;-o-transition:fill 0.3s;transition:fill 0.3s}.product-template--advanced .btn__primary a,.product-template--advanced .btn__secondary a{text-decoration:none}.product-template--advanced .page__product__review-summary{margin-bottom:10px}.product-template--advanced .reviews__stars{vertical-align:middle}.product-template--advanced .page__product__review-summary .reviews__stars,.product-template--advanced .page__product__review-summary .reviews__count{display:inline-block;color:#009fdf;cursor:pointer}.product-template--advanced .reviews__stars svg{width:16px;height:16px;fill:#FFB900}.product-template--advanced .slick-slider img{margin-left:auto;margin-right:auto}.product-template--advanced label{display:block;font-size:12px;color:#000;text-transform:uppercase}.product-template--advanced .product{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;flex-direction:row;width:100%}.product-template--advanced .product .product__images__wrapper .product__images{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}.product-template--advanced .product .product__image{display:block;padding-left:10px}.product-template--advanced .product .product__info{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;flex-direction:column;align-items:center;width:100%;margin-top:30px}.product-template--advanced .product .product__info .hover__zoom{display:block;margin-bottom:20px}.product-template--advanced .product .product__info .hover__zoom span{font-size:12px;color:#999;vertical-align:middle}.product-template--advanced .product .product__info .hover__zoom svg{width:16px;height:16px;vertical-align:middle}.product-template--advanced .product .product__info .usps{margin-top:20px;width:100%;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;justify-content:space-evenly}.product-template--advanced .product .product__info .usp{display:inline-block}.product-template--advanced .product .product__info .usp span{font-size:12px;color:#232323;vertical-align:middle}.product-template--advanced .product .product__info .usp svg{width:26px;vertical-align:middle}.product-template--advanced .product .product__image a.img__container{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;align-items:center;min-height:500px}.product-template--advanced .product .product__image img{max-width:100%}.product-template--advanced .product .product__thumb{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;width:100px;align-items:center;justify-content:center}.product-template--advanced .product .product__thumb .slider__nav{width:100px}.product-template--advanced .product .product__thumb .slider__nav .slider__image a{opacity:.5;border-bottom:3px solid #fff0;display:block;max-height:100%;margin:2px 0;transition:.4s;background:#fafafa}.product-template--advanced .product .product__thumb .slider__nav .slider__image a:hover{opacity:1}.product-template--advanced .product .product__thumb .slider__nav .slider__image a:focus{outline:none}.product-template--advanced .product .product__thumb .slider__nav .slick-current .slider__image a{opacity:1;border-bottom:3px solid #000}.product-template--advanced .product .product__thumb .slider__nav .slider__image img{max-width:100%}.product-template--advanced .slick-prev i,.product-template--advanced .slick-next i{color:#000;font-size:30px}.product-template--advanced .slick-prev,.product-template--advanced .slick-next{z-index:1;border:0;cursor:pointer;top:0!important;right:0!important;bottom:0!important;left:0!important;position:inherit}.product-template--advanced .product .product__thumb .slider__nav .slick-arrow{margin:0 auto 0 auto;height:40px;width:40px;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;justify-content:center;align-items:center}.product-template--advanced .product .product__thumb .slider__nav .slick-arrow.slick-disabled{opacity:.3;-ms-filter:"progid:DXImageTransform.Microsoft.Alpha(opacity=30)";filter:alpha(opacity=30);cursor:default}.product-template--advanced .product-attributes{display:flex;-webkit-box-flex:0;-ms-flex:0 0 500px;flex:0 0 500px;flex-direction:column;padding-left:30px}.product-template--advanced .product-attributes .order__button--false,.product-template--advanced .product-attributes .order__button{margin-bottom:20px}.product-template--advanced .order__button--false{cursor:not-allowed;opacity:.3}.product-template--advanced .product-attributes .product__title h1{font-size:24px;color:#232323;margin-bottom:0}.product-template--advanced .product-attributes .page__product__review{margin-bottom:10px}.product-template--advanced .product-attributes .page__product__review .reviews__count{color:#000;font-size:14px;cursor:pointer;text-decoration:underline}.product-template--advanced .product-attributes .page__product__stock .product__stock{margin-bottom:10px}.product-template--advanced .product-attributes .page__product__stock svg{width:20px;height:20px;vertical-align:middle}.product-template--advanced .product__stock--high{color:#2ECC71;margin-bottom:4px}.product-template--advanced .product__stock--high svg{fill:#2ECC71}.product-template--advanced .product__stock--medium{color:#ffa239}.product-template--advanced .product__stock--medium svg{fill:#ffa239}.product-template--advanced .product__stock--low{color:#E74C3C}.product-template--advanced .product__stock--low svg{fill:#E74C3C}.product-template--advanced .product__delivery-message,.product-template--advanced .product__shipping-costs{margin-bottom:4px}.product-template--advanced .product-attributes .page__product__price{margin-bottom:20px}.product-template--advanced .product-attributes .page__product__price .priceperpiece{font-size:14px;margin-top:4px;display:inline-block}.product-template--advanced .product-attributes .page__product__deposit .product__deposit-price span:first-child,.product-template--advanced .product-attributes .page__product__stock span:first-child{font-size:14px;font-weight:500;color:#000}.product-template--advanced .product-attributes .prices__wrapper .product__price{font-size:20px;font-weight:700;display:inline-block}.product-template--advanced .product-attributes .prices__wrapper .product__price span{font-size:24px}.product-template--advanced .prices__wrapper .product__price{color:#232323}.product-template--advanced .staffel__price .product__price--old::before,.product-template--advanced .product-attributes .prices__wrapper .product__price--old{position:relative;margin-right:6px;font-size:14px;color:#999;font-weight:400}.product-template--advanced .product-attributes .product__attribute select,.product-template--advanced .product-attributes .product__attribute input,.product-template--advanced .product-attributes .product-calculator input{background-color:transparent!important}.product-template--advanced .prices__wrapper .product__price--old{color:#999}.product-template--advanced .product-attributes .prices__wrapper .price__vat{font-size:14px;font-weight:400}.product-template--advanced .staffel__price .product__price--old::before,.product-template--advanced .prices__wrapper .product__price--old::before{content:'';position:absolute;top:50%;right:0;left:0;height:1px;background:#F44336;-webkit-transform:translateY(-50%);-moz-transform:translateY(-50%);-ms-transform:translateY(-50%);-o-transform:translateY(-50%);transform:translateY(-50%)}.product-template--advanced .product-attributes .staffel__btn{margin:10px 0 16px}.product-template--advanced .product-attributes .staffel__btn a{color:#000;font-size:12px;cursor:pointer;vertical-align:middle;text-decoration:underline}.product-template--advanced .product-attributes .staffel__btn svg{width:24px;fill:#000;vertical-align:middle}.product-template--advanced .product-attributes p.product__shortdescription{font-size:14px;line-height:22px}.product-template--advanced .product-attributes .page__product__variation .product__attribute{margin-top:20px}.product-template--advanced .product-attributes .content__title{display:block;font-weight:700;margin-bottom:8px;font-size:12px;color:#000;text-transform:uppercase}.product-template--advanced .product-attributes .page__product__attribute .product__attribute{margin-top:10px}.product-template--advanced .product-attributes .product__attribute select{height:40px;min-width:200px;padding:0 10px;-moz-appearance:none;-webkit-appearance:none}.product-template--advanced .product-attributes .product-variations__picture{display:inline-block;vertical-align:middle;margin:0;margin-right:6px;margin-bottom:6px;cursor:pointer}.product-template--advanced .product-attributes .product-variations__picture img{width:auto;height:100%;max-height:60px;margin-left:auto;margin-right:auto;display:block;max-width:100%}.product-template--advanced .product-attributes .product-variations__picture picture{position:relative;max-height:60px;max-width:60px;display:block;background:#fff;cursor:pointer}.product-template--advanced .product__attribute input,.product-template--advanced .product__attribute select{width:100%;padding:12px 16px;border:1px solid #ddd;border-radius:3px}.product-template--advanced .product__attribute input:active,.product-template--advanced .product__attribute input:focus{border-color:#009FDF;outline:none}.product-template--advanced .product-attributes .page__product__amount{margin-top:20px}.product-template--advanced .product-attributes .product__quantity{display:flex;flex-direction:column}.product-template--advanced .product-attributes .product__quantity .quantity__btns{display:flex;height:40px}.product-template--advanced .product-attributes .product__quantity .quantity__btns input{text-align:center;width:125px;border:1px solid #ddd;border-radius:0;outline:none;transition:.4s;height:40px;background-color:#fff0}.product-template--advanced .product__quantity .add__amount select{height:40px;min-width:200px;padding:0 10px}.product-template--advanced .product-attributes .product__quantity .quantity__btns input:focus{outline:none;border:1px solid #000}.product-template--advanced .product-attributes .product__quantity .quantity__btns .minus,.product-template--advanced .product-attributes .product__quantity .quantity__btns .plus{height:40px;width:40px;line-height:40px;background:#fff;border:1px solid #ddd}.product-template--advanced .product-attributes .product__quantity .quantity__btns .minus{border-right:0}.product-template--advanced .product-attributes .product__quantity .quantity__btns .plus{border-left:0}.product-template--advanced .product-attributes .product__quantity .quantity__btns .minus i,.product-template--advanced .product-attributes .product__quantity .quantity__btns .plus i{color:#000}.product-template--advanced .bundle__discounttekst p,.product-template--advanced .minimum-order-message,.product-template--advanced .error-messages{font-size:14px;font-weight:700;margin-bottom:14px;margin-top:6px;display:block}.product-template--advanced .bundle__discounttekst p,.product-template--advanced .minimum-order-message{color:#999}.product-template--advanced .error-messages{color:#E74C3C;margin-bottom:0}.product-template--advanced .product-attributes .product-buttons{display:flex;justify-content:space-between;text-align:center;flex-wrap:wrap;gap:2%}.product-template--advanced .product-attributes .product-buttons .wishlist__btn svg{width:24px;vertical-align:middle;margin-right:5px;margin-top:-10px}.product-template--advanced .product-attributes .product-buttons .page__wishlist{width:48%;flex-grow:1;position:relative}.product-template--advanced .product-attributes .product-buttons .page__wishlist .wishlist__popup{display:block;width:100%;position:absolute;z-index:1;background:#fff;border:1px solid #B1B1B1;border-top:0;top:40px;transform:none}.product-template--advanced .product-attributes .product-buttons .page__wishlist .wishlist__popup .wishlist-dropdown-items{padding:10px}.product-template--advanced .product-attributes .product-buttons .page__wishlist .wishlist__popup .wishlist-dropdown-new{border-radius:0}.product-template--advanced .product-attributes .product-buttons .page__compare{width:48%;flex-grow:1}.product-template--advanced .product-attributes .product-buttons .wishlist__btn a{width:100%;height:40px;line-height:40px;padding:0 20px}.product-template--advanced .product-attributes .product-buttons .compare__btn a{padding:9px 20px;width:100%}.product-template--advanced .product-attributes .product-buttons .compare__btn a input{margin-right:5px}.product-template--advanced .product-attributes .compare-button--hover{margin:0;width:100%;padding:8px 20px;height:40px;display:flex;justify-content:center;align-items:center}.product-template--advanced .product-attributes .compare-button--hover label{margin:0;text-transform:none;font-size:14px;font-weight:400}.product-template--advanced .product-attributes .compare-button--hover label:before{margin-top:2px}.product-template--advanced .product-information{display:flex;align-items:center;margin-top:70px}.product-template--advanced .product-information .page__product__main-photo{width:50%}.product-template--advanced .product-information .specs__image img{max-width:100%;margin-left:auto;margin-right:auto;display:block}.product-template--advanced .product-information .product__specs{padding-left:30px;width:50%}.product-template--advanced .page__product-property .specs__table{width:100%;top:20px}.product-template--advanced .page__product-property .property__group{margin-top:20px}.product-template--advanced .page__product-property .property__group h4{font-size:14px;color:#999}.product-template--advanced .product__property,.product-template--advanced .product__property .property__title,.product-template--advanced .product__property .property__value{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center}.product-template--advanced .product__property{padding:8px 0;border-top:none;border-bottom:1px solid #EAEAEA}.product-template--advanced .product__property.property--toggle{background:#f6f6f6}.product-template--advanced .product__property.property--toggle .property__value{justify-content:flex-end}.product-template--advanced .property__list .property__group--collapsed{display:none}.product-template--advanced .product__property .property__title{width:50%;font-weight:600;letter-spacing:.05em;color:#0f0f0f;text-transform:uppercase;font-size:12px}.product-template--advanced .product__property .property__title img{margin-left:6px}.product-template--advanced .product__property .property__title .tooltip__content svg{margin-left:6px;width:16px;display:flex;fill:#009fdf}.product-template--advanced .product__property .property__value{width:50%;font-size:14px}.product-template--advanced .product__property .property__value i{font-size:16px;display:inline-block;color:#0f0f0f;margin-right:10px}.product-template--advanced .product-information .product__specs .information__content{margin-top:30px}.product-template--advanced .product-information .product__specs .information__content .page__product__description h2{margin:0;font-size:18px}.product-template--advanced .product-information .product__specs .information__content .page__product__description{margin-bottom:30px}.product-template--advanced .product-information .product__specs .information__content .page__product__description .fullArticle,.product-template--advanced .product-information .product__specs .information__content .page__product__description p{font-size:14px;line-height:22px}.product-template--advanced .product-information .product__specs .information__content .page__product__description a{cursor:pointer;margin-left:4px;color:#009fdf}.product-template--advanced .product-information .product__specs .information__content .proscons__title,.product-template--advanced .product-information .product__specs .information__content .attachment__title{margin-bottom:10px;display:block;font-weight:600;font-size:14px}.product-template--advanced .product-information .product__specs .information__content .proscons__item{display:flex;margin-bottom:10px}.product-template--advanced .product-information .product__specs .information__content .proscons__item img{width:16px;height:16px;margin-right:10px}.product-template--advanced .product-information .product__specs .information__content .proscons__item span{font-size:14px;line-height:22px}.product-template--advanced .product-information .product__specs .information__content .page__product__keyword{margin-top:20px}.product-template--advanced .product-information .product__specs .information__content .product__keywords .product__keyword{display:inline-block;margin-right:6px}.product-template--advanced .product-information .product__specs .information__content .product__keywords .product__keyword a{cursor:pointer;color:#009fdf;font-size:14px}.product-template--advanced .product-bundle{display:block;margin-top:70px;text-align:center}.product-template--advanced .page__viewed-recently,.product-template--advanced .page__product__relevant,.product-template--advanced .page__viewed-by-others,.product-template--advanced .page__most-viewed{margin-bottom:50px}.product-template--advanced .page__viewed-recently .slick-slide,.product-template--advanced .page__product__relevant .slick-slide,.product-template--advanced .page__viewed-by-others .slick-slide,.product-template--advanced .page__most-viewed .slick-slide{width:250px;text-align:center}.product-template--advanced .lastviewed__container,.product-template--advanced .relevant__container,.product-template--advanced .othersviewed__container,.product-template--advanced .mostviewed__container{display:flex;align-items:center}.product-template--advanced .lastviewed__container .slick-list,.product-template--advanced .lastviewed__container .slick-track,.product-template--advanced .relevant__container .slick-list,.product-template--advanced .relevant__container .slick-track,.product-template--advanced .othersviewed__container .slick-list,.product-template--advanced .othersviewed__container .slick-track,.product-template--advanced .mostviewed__container .slick-list,.product-template--advanced .mostviewed__container .slick-track{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;flex:1}.product-template--advanced .product__content{width:25%;font-size:12px;padding-right:10px;padding-left:10px;margin:40px 0 20px 0}.product-template--advanced .product__content picture{padding-bottom:56.25%;position:relative;display:block;height:0;margin-bottom:10px;background-position:center;background-repeat:no-repeat}.product-template--advanced .product__content .product__image img{position:absolute;top:0;right:0;bottom:0;left:0;max-width:100%;max-height:100%;margin:auto}.product-template--advanced .product__content span.product__title{display:block;margin-top:auto;margin-bottom:8px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.product-template--advanced .product__content .product__price{font-size:14px;display:inline-block}.product-template--advanced .product__content .cs-product__offer{margin:0;padding-top:10px;display:block}.product-template--advanced .product__price--old{position:relative;margin-right:6px;font-size:14px;font-weight:400}.product-template--advanced .order__button--false,.product-template--advanced .order__button{margin-top:20px;display:block;text-align:center;font-size:14px}.product-template--advanced .page__viewed-recently .slick-prev,.product-template--advanced .page__viewed-recently .slick-next,.product-template--advanced .page__product__relevant .slick-prev,.product-template--advanced .page__product__relevant .slick-next,.product-template--advanced .page__viewed-by-others .slick-prev,.product-template--advanced .page__viewed-by-others .slick-next,.product-template--advanced .page__most-viewed .slick-prev,.product-template--advanced .page__most-viewed .slick-next{position:absolute;z-index:1;height:40px;width:40px}.product-template--advanced .page__viewed-recently .slick-prev,.product-template--advanced .page__product__relevant .slick-prev,.product-template--advanced .page__viewed-by-others .slick-prev,.product-template--advanced .page__most-viewed .slick-prev{left:0;text-align:left}.product-template--advanced .page__viewed-recently .slick-next,.product-template--advanced .page__product__relevant .slick-next,.product-template--advanced .page__viewed-by-others .slick-next,.product-template--advanced .page__most-viewed .slick-next{right:0;text-align:right}.product-template--advanced .page__viewed-recently .slick-arrow.slick-disabled,.product-template--advanced .page__product__relevant .slick-arrow.slick-disabled,.product-template--advanced .page__viewed-by-others .slick-arrow.slick-disabled,.product-template--advanced .page__most-viewed .slick-arrow.slick-disabled{opacity:.3;-ms-filter:"progid:DXImageTransform.Microsoft.Alpha(opacity=30)";filter:alpha(opacity=30);cursor:default}.product-template--advanced .product-bundle{margin-bottom:16px;background:#fff}.product-template--advanced .bundle__wrapper{padding:16px;border:1px solid #ddd;border-radius:3px;align-items:center}@media (min-width:992px){.product-template--advanced .bundle__wrapper{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}}.product-template--advanced .content__title--bundle{display:block;margin:0;padding:8px 16px;font-weight:700;background:#fff;border:1px solid #ddd;border-bottom:0;border-radius:3px 3px 0 0}.product-template--advanced .content__title--bundle span{font-size:14px;font-weight:400;display:block}.product-template--advanced .content__title--bundle+.bundle__wrapper{border-radius:0 0 3px 3px}.product-template--advanced .bundle__product{margin-bottom:8px;display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex;-webkit-box-align:center;-ms-flex-align:center;-webkit-align-items:center;-moz-align-items:center;align-items:center}@media (min-width:992px){.product-template--advanced .bundle__product{display:block;max-width:160px;text-align:center;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}}.product-template--advanced .bundle__image{position:relative;width:64px;height:64px;border:1px solid #ddd;border-radius:3px;-webkit-flex-shrink:0;-moz-flex-shrink:0;-ms-flex-negative:0;flex-shrink:0}@media (min-width:992px){.product-template--advanced .bundle__image{display:block;margin:0 auto 8px}}.product-template--advanced .bundle__image img{position:absolute;top:50%;left:50%;max-width:58px;max-height:58px;-webkit-transform:translate(-50%,-50%);-moz-transform:translate(-50%,-50%);-ms-transform:translate(-50%,-50%);-o-transform:translate(-50%,-50%);transform:translate(-50%,-50%)}.product-template--advanced .bundle__text{padding-left:16px}@media (min-width:992px){.product-template--advanced .bundle__text{padding-left:0}}@media (min-width:992px){.product-template--advanced .bundle__product--small{margin:0 12px;-webkit-flex-shrink:1;-moz-flex-shrink:1;-ms-flex-negative:1;flex-shrink:1}}.product-template--advanced .bundle__product--small .bundle__image{width:48px;height:48px}.product-template--advanced .bundle__product--small .bundle__image img{max-width:40px;max-height:40px}.product-template--advanced .bundle__plus{width:24px;height:24px;margin:8px 0 8px 12px}@media (min-width:992px){.product-template--advanced .bundle__plus{margin:8px 12px;align-self:center}}.product-template--advanced .bundle__plus svg{width:24px;height:24px;fill:#C4C4C4}.product-template--advanced .bundle__info{margin-top:20px}@media (max-width:991px){.product-template--advanced .order__button{max-width:320px}}@media (min-width:992px){.product-template--advanced .bundle__info{min-width:224px;margin-top:0;margin-left:auto;padding-left:24px;flex-shrink:0;justify-content:space-evenly;display:flex;flex-direction:column}.product-template--advanced .bundle__row{margin-top:0}}.product-template--advanced .bundle__row{margin-top:10px;flex-direction:column;display:flex}.product-template--advanced .bundle__discount{font-weight:700}.product-template--advanced .product__bundle .bundle__info .bundle__price--old,.product-template--advanced .product__bundle .bundle__info .bundle__price--new{display:block;font-size:14px}.product-template--advanced .product__bundle .bundle__info .bundle__price--new{font-size:16px;font-weight:600;color:#000}.product-template--advanced .product__bundle .bundle__info .bundle__price--old{position:relative;color:#999;display:block}.product-template--advanced .product__bundle .bundle__info .bundle__price--old .old__price{display:inline-block;position:relative}.product-template--advanced .product__bundle .bundle__info .bundle__price--old .old__price::before{content:'';position:absolute;top:50%;right:0;left:0;height:1px;background:#F44336;-webkit-transform:translateY(-50%);-moz-transform:translateY(-50%);-ms-transform:translateY(-50%);-o-transform:translateY(-50%);transform:translateY(-50%)}.product-template--advanced h2.block__title{font-size:24px;background:#f6f6f6;padding:30px 0;color:#232323;display:block;margin:70px 0 0 0;text-align:center}.product-template--advanced .reviews-title{margin-top:70px;text-align:center;padding:40px 0;background:#fafafa}.product-template--advanced .reviews-title h3{font-size:24px;color:#232323;display:block;margin:0;margin-bottom:4px}.product-template--advanced .reviews-title p{font-size:16px;color:#5F5F5F;display:block;margin:0}.product-template--advanced .page__product__review{margin-bottom:50px}.product-template--advanced .page__product__review .reviews__top{display:flex;justify-content:space-between;align-items:flex-end;margin-top:40px;padding-bottom:30px;border-bottom:1px solid #EAEAEA}.product-template--advanced .page__product__review .reviews__top .reviews__sort select{height:40px;padding:0 10px;min-width:200px}.product-template--advanced .page__product__review .reviews__comments{margin-top:30px}.product-template--advanced .page__product__review .reviews__comments .product__review-approval-text{margin-bottom:20px}.product-template--advanced .page__product__review .reviews__comments .product__review{margin-bottom:20px}.product-template--advanced .page__product__review .reviews__comments .reviews__stars{margin-bottom:4px}.product-template--advanced .page__product__review .reviews__comments .user__comment{display:flex;margin-bottom:4px;font-size:14px;color:#000;font-weight:700}.product-template--advanced .page__product__review .reviews__comments .user__namedate{display:flex;margin-bottom:12px;font-size:14px;color:#B3B3B3}.product-template--advanced .page__product__review .reviews__comments .user__description{display:flex;margin-bottom:20px;font-size:14px;color:#747474}.product-template--advanced .page__product__review .reviews__comments .user__review{margin-top:20px;width:100%}.product-template--advanced .page__product__review .reviews__comments .user__review .user__like,.product-template--advanced .page__product__review .reviews__comments .user__review .user__dislike{display:inline-block}.product-template--advanced .page__product__review .reviews__comments .user__review span{font-size:12px;color:#232323;vertical-align:middle}.product-template--advanced .page__product__review .reviews__comments .user__review svg{width:26px;vertical-align:middle}.product-template--advanced .dialog{position:fixed;z-index:10000;top:0;left:0;visibility:hidden;width:100%;height:100%}.product-template--advanced .dialog.dialog--visible{visibility:visible}.product-template--advanced .dialog__overlay{position:fixed;z-index:10;top:0;left:0;width:100%;height:100%;background:hsl(0 0% 0% / .5);visibility:hidden;opacity:0;transition:visibility 0s linear 0.3s,opacity 0.3s}.product-template--advanced .dialog.dialog--visible .dialog__overlay{opacity:1;visibility:visible;transition-delay:0s}.product-template--advanced .dialog__wrapper{position:absolute;z-index:9999;top:1em;right:24px;left:24px;margin:0 auto;max-width:500px;max-height:100%;overflow-y:auto;background-color:#fff}.product-template--advanced .dialog--transition{transition:all 0.3s 0.12s;transform:translateY(-10%);opacity:0}.product-template--advanced .dialog.dialog--visible .dialog--transition{transform:translateY(0);opacity:1}.product-template--advanced .dialog__header{display:flex;align-items:center;justify-content:center;position:relative;background-color:#F5F5F5;height:60px}.product-template--advanced .dialog__heading{font-size:14px;color:#000;text-transform:uppercase;margin:0;padding:0;-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.product-template--advanced .dialog__header .dialog__close{position:absolute;right:10px;top:10px;width:40px;height:40px;padding:5px;background:#fc0;transition:.4s;cursor:pointer}.product-template--advanced .dialog__header .dialog__close:hover{opacity:.8}.product-template--advanced .dialog__header .dialog__close svg{width:30px}.product-template--advanced .dialog__header .dialog__close svg path{fill:#fff}.product-template--advanced .dialog__body{padding:40px;color:#000}.product-template--advanced .dialog__content .content__title{display:block;text-align:center;font-weight:600;font-size:12px;color:#000;text-transform:uppercase}.product-template--advanced .dialog__content .content__subtitle{display:block;font-size:12px;color:#999;text-align:center}.askaquestion-button-container{display:flex;flex-wrap:wrap;gap:4px}.askaquestion-button-container a{display:flex}.product-template--advanced .dialog--question .content__subtitle{display:block;margin:10px 0 30px 0}.product-template--advanced .dialog--question .dialog__body .question__image{margin-bottom:15px;text-align:center}.product-template--advanced .dialog--question .dialog__body .btn__secondary{margin-bottom:10px;width:100%;color:#000}.product-template--advanced .dialog--question .dialog__body .btn__secondary:hover{background:#000;color:#fff}.product-template--advanced .dialog--question .dialog__body .button--x{border:1px solid #000}.product-template--advanced .dialog--question .dialog__body .button--whatsapp{border:1px solid #25d366}.product-template--advanced .dialog--question .dialog__body .button--whatsapp:hover{background:#25d366;color:#fff}.product-template--advanced .dialog--question .dialog__body .button--whatsapp:hover svg{fill:#fff}.product-template--advanced .dialog--question .dialog__body .button--facebook{border:1px solid #3b5998}.product-template--advanced .dialog--question .dialog__body .button--facebook:hover{background:#3b5998;color:#fff}.product-template--advanced .dialog--question .dialog__body .button--facebook:hover svg{fill:#fff}.product-template--advanced .dialog--question .dialog__body .button--linkedin{border:1px solid #0072b1}.product-template--advanced .dialog--question .dialog__body .button--linkedin:hover{background:#0072b1;color:#fff}.product-template--advanced .dialog--question .dialog__body .button--linkedin:hover svg{fill:#fff}.product-template--advanced .dialog--question .dialog__body .button--twitter{border:1px solid #1da1f2}.product-template--advanced .dialog--question .dialog__body .button--twitter:hover{background:#1da1f2;color:#fff}.product-template--advanced .dialog--question .dialog__body .button--twitter:hover svg{fill:#fff}.product-template--advanced .dialog--question .dialog__body .button--youtube{border:1px solid red}.product-template--advanced .dialog--question .dialog__body .button--youtube:hover{background:red;color:#fff}.product-template--advanced .dialog--question .dialog__body .button--youtube:hover svg{fill:#fff}.product-template--advanced .dialog--question .dialog__body .button--instagram{border:1px solid #E4405F}.product-template--advanced .dialog--question .dialog__body .button--instagram:hover{background:#E4405F;color:#fff}.product-template--advanced .dialog--question .dialog__body .button--instagram:hover svg{fill:#fff}.product-template--advanced .dialog--question .dialog__body .button--pinterest{border:1px solid #BD081C}.product-template--advanced .dialog--question .dialog__body .button--pinterest:hover{background:#BD081C;color:#fff}.product-template--advanced .dialog--question .dialog__body .button--pinterest:hover svg{fill:#fff}.product-template--advanced .dialog--question .dialog__body .button--tiktok{border:1px solid #000}.product-template--advanced .dialog--question .dialog__body .button--tiktok:hover{background:#000;color:#fff}.product-template--advanced .dialog--question .dialog__body .button--tiktok:hover svg{fill:#fff}.product-template--advanced .dialog--reviews .dialog__content .dialog__product{display:flex;margin:20px 0 50px 0}.product-template--advanced .dialog--reviews .dialog__content .dialog__product img{max-width:140px;padding-right:24px}.product-template--advanced .dialog--reviews .dialog__content .product__info{display:flex;flex-direction:column;justify-content:space-evenly}.product-template--advanced .dialog--reviews .dialog__content .product__info .product__title{display:block;margin-bottom:20px}.product-template--advanced .dialog--reviews .dialog__content .product__info .review__note{font-size:14px;color:#656565}.product-template--advanced .dialog--reviews .dialog__content .form-group{margin-bottom:20px}.product-template--advanced .dialog--reviews .dialog__content .form-group textarea{min-height:60px;font-size:12px;width:100%;padding:10px;outline:none;border:1px solid #b1b1b1;border-radius:0;resize:none;transition:.4s}.product-template--advanced .dialog--reviews .dialog__content .form-group input{height:40px;font-size:12px;width:100%;padding:0 10px;outline:none;border:1px solid #b1b1b1;border-radius:0;transition:.4s}.product-template--advanced .dialog--reviews .dialog__content .form-group textarea:focus,.product-template--advanced .dialog--reviews .dialog__content .form-group input:focus{outline:none;border:1px solid #000}.product-template--advanced .dialog--reviews .dialog__content .reviews__send{display:block;text-align:center}.product-template--advanced .dialog--staffel .dialog__body{padding:20px 0}.product-template--advanced .dialog--staffel .staffel__list .staffel__headers,.product-template--advanced .dialog--staffel .staffel__list .staffel__item{display:flex}.product-template--advanced .dialog--staffel .staffel__list .staffel__item_selected{font-weight:700}.product-template--advanced .dialog--staffel .staffel__list .staffel__headers{font-weight:600;font-size:14px;padding:10px 40px}.product-template--advanced .dialog--staffel .staffel__list .staffel__item{padding:6px 40px;font-size:12px}.product-template--advanced .dialog--staffel .staffel__list .staffel__amount{flex-basis:20%}.product-template--advanced .dialog--staffel .staffel__list .staffel__price{flex-basis:40%}.product-template--advanced .dialog--staffel .staffel__list .staffel__item:nth-child(odd){background:#fafafa}.product-template--advanced .product__column{margin-top:20px}.product-template--advanced .uploads__title{display:block;font-size:12px;font-weight:700;color:#000;text-transform:uppercase;margin-bottom:10px}.product-template--advanced .product__upload{display:inline-block;margin-right:4px}.product-template--advanced .product__upload label{text-transform:none}.dialog.dialog__product-upload .hook__product-upload{margin-top:20px}.dialog.dialog__product-upload .dialog__content p{margin:15px 0 20px 0}.product-template--advanced .page__product__attachment,.product-template--advanced .page__product__pro-con{margin-top:30px}.product-template--advanced .page__product__attachment .product__attachment span{display:block}@media (max-width:499px){.product-template--advanced .product .product__image a.img__container{min-height:0}.product-template--advanced .product-bundle .smallbundel__wrapper{flex-wrap:wrap}.product-template--advanced .product-bundle .bundle__product--small{max-width:33.33%;margin-top:20px}.product-template--advanced .product-bundle .bundle__info .bundle__row{margin-bottom:10px}.product-template--advanced .product-reviews .reviews__top{flex-direction:column}.product-template--advanced .product-reviews .reviews__top .reviews__sort{width:100%;order:2}.product-template--advanced .product-reviews .reviews__top .reviews__add{width:100%;margin-bottom:20px}.product-template--advanced .product-reviews .reviews__top .reviews__add span{display:block}.product-template--advanced .product-reviews .reviews__top .reviews__sort select{width:100%}.product-template--advanced .dialog__wrapper{width:100%;right:0;left:0;top:0}.discount-coupon__button--add{margin-top:10px}.basket-row__product-amount select,.basket-row__product-amount__input,.basket-product-amount-input{max-width:50px}}@media (min-width:768px){.product-template--advanced .product-information .product__specs .information__content.active{max-height:370px;overflow:scroll}.product-template--advanced .lastviewed__container,.product-template--advanced .relevant__container,.product-template--advanced .othersviewed__container,.product-template--advanced .mostviewed__container{padding:0 40px}}@media (max-width:991px){.product-template--advanced .product .product__images__wrapper .product__images{flex-direction:column}.product-template--advanced .product .product__thumb .slider__nav .slider__image a{margin:0 5px}.product-template--advanced .product .product__thumb{order:2;width:100%;margin:20px 0 0 0}.product-template--advanced .product .product__thumb .slider__nav{width:100%;display:flex;align-items:center}.product-template--advanced .product .product__thumb .slider__nav .slick-slide{width:100px}.product-template--advanced .product .product__thumb .slider__nav .slick-prev i,.product-template--advanced .product .product__thumb .slider__nav .slick-next i{width:40px}.product-template--advanced .product .product__image{order:1}.product-template--advanced .product .product__thumb .slider__nav .slick-prev i{text-align:left}.product-template--advanced .product .product__thumb .slider__nav .slick-next i{text-align:right}.product-template--advanced .product-attributes .product__attribute select,.product-template--advanced .product-attributes .product__quantity .quantity__btns input{width:100%}.product-template--advanced .page__product-property .specs__table{width:100%}}@media (min-width:992px){.product-template--advanced .product .product__thumb .slider__nav{width:100px}.product-template--advanced .product .product__thumb .slider__nav .slick-prev{align-items:flex-start}.product-template--advanced .product .product__thumb .slider__nav .slick-next{align-items:flex-end}.product-template--advanced .product .product__image{width:-moz-calc(100% - 100px);width:-webkit-calc(100% - 100px);width:-ms-calc(100% - 100px);width:calc(100% - 100px);min-height:0;min-width:0}}@media (min-width:768px) and (max-width:1199px){.product-template--advanced .product .product__images__wrapper{-webkit-box-flex:0;-ms-flex:0 0 60%;flex:0 0 60%;max-width:60%;min-height:0;min-width:0}.product-template--advanced .product-attributes{-webkit-box-flex:0;-ms-flex:0 0 40%;flex:0 0 40%;max-width:40%;min-height:0;min-width:0}}@media (min-width:768px) and (max-width:991px){.product-template--advanced .product-attributes .product-buttons .page__wishlist,.product-template--advanced .product-attributes .product-buttons .page__compare{width:100%}.product-template--advanced .product-attributes .product-buttons .page__compare{margin-top:10px}.product-template--advanced .product-attributes .product-buttons{display:block}}@media (min-width:1200px){.product-template--advanced .product .product__images__wrapper{-webkit-box-flex:0;-ms-flex:0 0 calc(100% - 500px);flex:0 0 calc(100% - 500px);max-width:-moz-calc(100% - 500px);max-width:-webkit-calc(100% - 500px);max-width:-ms-calc(100% - 500px);max-width:calc(100% - 500px);flex-direction:column}}.product-template--advanced .slider__for .slick-track,.product-template--advanced .slider__for .slick-slide{min-width:320px}.product-template--simple .wishlist__btn{height:100%;padding-top:14px}.product-template--simple .wishlist__btn svg{margin-top:-7px}.product-template--advanced .uploads__title,.product-template--simple .uploads__title{font-weight:700}.product-template--advanced .upload-button,.product-template--simple .upload-button{display:block}.product-template--advanced .button-label,.product-template--simple .button-label{display:block;font-weight:400}.product-template--advanced input[type="file"],.product-template--simple input[type="file"]{display:none}.product-template--simple .custom-file-upload{border:2px solid #F6F5F5;border-radius:3px;padding:6px 12px;cursor:pointer;margin-right:8px}.product-template--simple .custom-file-upload:hover{background-color:#F6F5F5}.product-template--advanced .custom-file-upload{border:1px solid #B1B1B1;;border-radius:0;padding:6px 12px;cursor:pointer}.product-template--advanced .custom-file-upload:hover{background-color:#F6F5F5}.product-template--simple .cs-button,.product-template--advanced .cs-button{background:#FFCC01;color:#000;position:relative;display:inline-block;padding:0 15px;border:0;border-radius:3px;cursor:pointer;-webkit-transition:opacity .3s;-moz-transition:opacity .3s;-ms-transition:opacity .3s;-o-transition:opacity .3s;transition:opacity .3s;height:40px;line-height:40px}.product-template--simple .cs-button:hover,.product-template--advanced .cs-button:hover{background:#e6b800;color:#000;text-decoration:none}.product-template--simple .slick-prev:before,.product-template--simple .slick-next:before,.product-template--advanced .slick-prev:before,.product-template--advanced .slick-next:before{display:none}.product-template--simple .slick-prev,.product-template--simple .slick-next,.product-template--advanced .slick-prev,.product-template--advanced .slick-next{height:auto!important;width:auto!important;border-radius:3px}.product-template--simple .icon,.product-template--advanced .icon{padding-top:0;background:#fc0;color:#000;height:auto;border-radius:10px 0 0 10px;min-width:auto;text-align:center}.clearfix{clear:both}.ProductTemplate_Responsive span.SpecificationButton{background:none!important;padding:0!important;text-decoration:underline}.ProductTemplate_Responsive span.SpecificationButton a{font-weight:400}.ProductTemplate_Responsive a.add-review{font-weight:400;text-decoration:underline}.ProductBundle a{color:#000;font-weight:700}.ProductBundle .bundle-attribute-info{font-size:14px}.ProductTemplate_Responsive #Price1_inc,.ProductTemplate_Responsive #Price1_exc{font-size:24px;font-weight:700}.ProductBundle .row{margin-bottom:8px;margin-top:8px}.ProductBundle select{background-color:#F6F5F5;border:2px solid #fff0;border-radius:10px;min-width:80px;width:auto;height:40px;padding:0 16px 0 16px;outline:none;font-size:14px;line-height:20px;font-weight:400;appearance:none;-webkit-appearance:none;-moz-appearance:none;background-image:url("data:image/svg+xml;utf8,<svg fill='black' height='24' viewBox='0 0 24 24' width='24' xmlns='http://www.w3.org/2000/svg'><path d='M7 10l5 5 5-5z'/><path d='M0 0h24v24H0z' fill='none'/></svg>");background-repeat:no-repeat;background-position-x:98%;background-position-y:7px;margin-bottom:16px}.ShowProductSplitLayoutBorder{background-image:linear-gradient(90deg,#F3F3F3 0%,#FAFAFA 100%);font-size:inherit;padding:5px 15px;border:0;line-height:unset}.ProductTemplate_Standard #ProductPrice{background-image:linear-gradient(90deg,#F3F3F3 0%,#FAFAFA 100%);padding:10px 15px}.ProductTemplate_Standard .container-productprice{margin:0}.ProductTemplate_Standard legend{border:0;margin-bottom:12px;font-size:24px;font-family:'Raleway',Arial,sans-serif}.ProductTemplate_Standard #AttributeCombinationInformation{margin-top:20px;background-image:linear-gradient(90deg,#F3F3F3 0%,#FAFAFA 100%);padding:5px 15px}.ProductTemplate_Standard .wishlist-button{margin-top:20px}.ProductTemplate_Responsive #OrderButton1{display:block;margin-top:20px}.ProductPage .wishlist-button{line-height:36px;padding:0 15px}.TopDescription img,.BottomDescription img{max-width:100%}.ui-dialog-buttonset .ui-button.btn-text-only{background:none;color:#000}.product-calculator .product-calculator__title{margin-top:10px;font-weight:700;font-size:12px;line-height:20px;display:inline-block;max-width:100%;margin-bottom:5px}.product-calculator .product-calculator__content{display:-webkit-box;display:-webkit-flex;display:-moz-flex;display:-ms-flexbox;display:flex}.product-calculator .product-calculator__content .product-calculator__content--wrapper{margin-right:15px;flex-basis:100%}.product-calculator .product-calculator__label{line-height:20px;margin-bottom:0;padding-right:10px;font-size:12px;display:block}.product-calculator .product-calculator__content .product-calculator__label{min-height:20px}.product-calculator .product-calculator__content .product-calculator__input,.product-calculator .product-calculator__content .product-calculator__button{display:flex;flex-direction:column;flex-grow:1;text-align:center}.product-calculator .product-calculator__content .product-calculator__input{position:relative;margin-right:15px}.product-calculator .product-calculator__icon--right{width:40px;line-height:40px;display:inline-block;text-align:center;border-radius:0 10px 10px 0;z-index:1;font-weight:700;font-size:14px;position:absolute;top:0;bottom:0;right:0;background-color:#fc0;color:#000}.product-calculator .product-calculator__input input{width:calc(100% - 40px);border-radius:10px 0 0 10px;float:left}.product-calculator .product-calculator__info{background:#F6F5F5;padding:15px}.product-calculator.product-calculator--layout3 .product-calculator__info{margin-top:8px}.product-calculator .product-calculator__summary--sellprice{vertical-align:middle}.product-calculator .cs-button.cs-button--primary{display:inline-block;cursor:pointer;font-weight:700}.product-calculator--layout1 .product-calculator__title{margin-top:12px}.product-calculator.product-calculator--tablayout .product-calculator__input-amount:focus{border-color:#66afe9}.product-calculator.product-calculator--tablayout .product-calculator__summary--sellprice span{font-size:20px;font-weight:700;line-height:20px;color:#505050}.product-calculator.product-calculator--layout1 .product-calculator__input input{border-radius:4px 0 0 4px;border:1px solid #dfdfdf;box-shadow:unset}.product-calculator.product-calculator--layout1 .product-calculator__icon--right{border-radius:0 4px 4px 0}.product-calculator.product-calculator--layout1 .product-calculator__input input:focus{border-color:#009FDF;outline:none}.product-calculator.product-calculator--layout1 .text--big{font-size:20px;line-height:32px}.product-calculator.product-calculator--layout2 .product-calculator__input input{border:1px solid #ddd;padding:12px 16px;box-shadow:unset;border-radius:3px 0 0 3px}.product-calculator.product-calculator--layout2 .product-calculator__icon--right{border-radius:0 3px 3px 0}.product-calculator.product-calculator--layout2 .product-calculator__input-amount:focus{border-color:#009FDF;outline:none}.product-calculator.product-calculator--layout2 .text--big{font-size:20px;line-height:32px}.product-calculator.product-calculator--layout2 .product-calculator__label{min-height:20px}.product-calculator.product-calculator--layout3 .product-calculator__input input{box-shadow:unset}.product-calculator.product-calculator--layout3 .product-calculator__info .product-calculator__summary--sellprice .price__currency,.product-calculator.product-calculator--layout3 .product-calculator__info .product-calculator__summary--sellprice .price__number{font-size:20px;font-weight:700}.product-calculator.product-calculator--layout3 .product-calculator__info .product-calculator__summary--sellprice .price__vat::before{content:' ';display:block}.product-calculator.product-calculator--layout1 .product-calculator__input:last-child,.product-calculator.product-calculator--layout2 .product-calculator__input:last-child,.product-calculator.product-calculator--layout3 .product-calculator__input:last-child{margin-right:0!important}.page__basket .basket-row__product-container .plusicon-winkelwagen{display:inline-block;position:absolute;width:15px;top:21px;right:-9px;z-index:1}.page__basket__credit-point .credit-points__current{line-height:18px}.page__basket__credit-point .credit-points__current div{padding:8px}.page__basket__credit-point .credit-points__title{min-width:200px}.page__basket__credit-point .credit-points{margin-left:0}.basket-row__summary-header{display:flex;flex-wrap:wrap}.basket-row__summary-header .basket-row__summary-header--amount{justify-content:flex-end}.basket-row__product{margin:0;padding:10px 0}.basket-row__product:last-child{margin-bottom:10px}.basket-row__product .basket-row__product-price__content{flex-wrap:nowrap}.basket-row__summary-header .basket-row__summary-header--total,.basket-row__product .basket-row__product-price__content{justify-content:flex-end}.basket-row__product-amount,.CustomerWishlist{display:flex;justify-content:flex-end;align-self:center;width:100%}.CustomerWishlist{position:relative}.wishlist__dropdown,.wishlist-dropdown{min-width:200px;top:30px;right:0}.basket-row__product-amount select{width:70px;float:left}.basket__price--total{display:flex;flex-wrap:wrap}.basket__price--total .basket__price--total-label{justify-content:flex-end;display:flex}.basket-product-info .product-attributes,.basket-product-attributes{font-size:11px;opacity:.8}.basket-product-attributes-title,.basket-product-info .product-attributes .product-attributes__title,.basket-product-uploads-title,.basket-product-title,.basket-row__product .product-info,.basket-product-price,.basket-row__product-title{font-weight:700}.basket-product-info .product-attributes,.basket-product-info .basket-product-uploads{padding-bottom:5px;font-size:14px;opacity:.8}.basket-row__product-image{width:100%}.basket-row__product-options .fa.fa-refresh.bm-icons,.basket-row__product-options--sm .fa.fa-refresh.bm-icons,.basket-product-options .fa.fa-refresh.bm-icons,.basket-product-options-sm .fa.fa-refresh.bm-icons{margin-right:7px}.basket-row__product-options:has(.basket-row__product-amount__input[data-cannot-be-modified]){margin-right:90px}.basket-row__product-options .fa.fa-refresh.bm-icons,.basket-row__product-options--sm .fa.fa-refresh.bm-icons,.basket-product-options .fa.fa-refresh.bm-icons,.basket-product-options-sm .fa.fa-refresh.bm-icons,.basket-row__product-options .fa.fa-trash-o.bm-icons,.basket-row__product-options--sm .fa.fa-trash-o.bm-icons,.basket-product-options .fa.fa-trash-o.bm-icons,.basket-product-options-sm .fa.fa-trash-o.bm-icons{border-radius:10px}.container-credit-points{display:block;float:left}.credit-points .credit-points__current,.credit-points .credit-points__to-receive,.credit-points .credit-points__after{width:auto}.credit-points .credit-points__current:hover,.credit-points .credit-points__to-receive:hover,.credit-points .credit-points__after:hover{background:#f5f5f5}.credit-points__to-receive div:nth-child(-n+2){width:100%}.basket-row__product-info .product-info,.basket-row__product-info .basket-product-info .product-attributes{padding-bottom:5px}.basket-row__product-info .product-info .product-delivery__title,.basket-row__product-info .basket-product-info .product-attributes .product-attributes__title{font-weight:700;font-size:14px;line-height:18px}.ui-dialog.quotation_dialog{top:50px!important;max-height:calc(100vh - 100px)!important;max-width:100vw!important}.basket-row__product-info>div>a.basket-product-title,.basket-row__product-info>div>a.basket-row__product-title{color:inherit;font-size:inherit;font-style:inherit;font-family:inherit}.basket-row__product-info{max-width:calc(85% - 10px)}.page__basket__calculator select.checkout-input{height:40px!important;line-height:normal;padding:6px 17px 6px 0!important}#calculator-overlay select.checkout-input{line-height:normal}.bundle-attribute-info span{display:inline}.page__product__button .cta__button.product-order__button{text-align:center;padding:0 24px}.page__product__button .cta__button.product-order__button span.product-order__button__svg{display:inline-block;vertical-align:middle}#spinner_infiniteScrollClick{margin:50px auto}.PayPalButton>.PayPalButton__label-container img{border-radius:0}.ma-flex-inner-content .table-content-row-product.compound-main,.ma-flex-inner-content .table-content-row-product.compound-main>div[class^="table-column"],.ma-flex-inner-content .table-content-row-product.compound-row{border-bottom:none}div.radio.basket-extraoptions-input{margin:1px 0}div.radio.basket-extraoptions-input>label{display:flex;align-items:center;gap:4px;padding:0}div.radio.basket-extraoptions-input>label>input[type="radio"]{position:relative;height:24px;margin:0;padding:0}.scroll-to-top{position:fixed;bottom:20px;right:20px;background:#fff;color:#000;border:1px solid #e5e5e5;border-radius:4px;cursor:pointer;z-index:9999;padding:10px 16px;font-size:13px;&:hover{background:#FDF2C5;color:#000}.arrow-icon{width:16px;height:16px;vertical-align:text-bottom;fill:#000}}.cs-filters{position:fixed;z-index:1000;top:0;right:0;bottom:0;left:0;height:100%;-webkit-transform:translateX(-100%);-moz-transform:translateX(-100%);-ms-transform:translateX(-100%);-o-transform:translateX(-100%);transform:translateX(-100%);-webkit-transition:transform .5s ease-out;-moz-transition:transform .5s ease-out;-ms-transition:transform .5s ease-out;-o-transition:transform .5s ease-out;transition:transform .5s ease-out;&.toggled{-webkit-transform:translateX(0);-moz-transform:translateX(0);-ms-transform:translateX(0);-o-transform:translateX(0);transform:translateX(0);&::after{opacity:1;-webkit-transition:opacity .3s .4s ease-in-out;-moz-transition:opacity .3s .4s ease-in-out;-ms-transition:opacity .3s .4s ease-in-out;-o-transition:opacity .3s .4s ease-in-out;transition:opacity .3s .4s ease-in-out}}&::after{content:'';position:absolute;top:0;right:0;bottom:0;left:0;opacity:0;background:rgb(19 42 50 / .5);-webkit-transition:opacity .2s;-moz-transition:opacity .2s;-ms-transition:opacity .2s;-o-transition:opacity .2s;transition:opacity .2s}.cs-filters__content{position:absolute;z-index:1;top:0;left:0;bottom:0;width:300px;background:#fff;overflow-y:auto;border-radius:0 10px 10px 0;padding:16px 16px 72px 16px;@media (min-width:769px){width:400px}.checked-filters-header .checked-filters-reset{align-items:center;display:flex}.checked-filters-items{display:flex;justify-content:space-between;padding:8px 16px;font-weight:400;.material-icons{font-size:16px}.checked-filters-values{display:flex;flex-wrap:wrap;gap:8px;.checked-filters-item-value{font-weight:700}}}.Filter-Window-Header{display:flex;justify-content:space-between;font-weight:700;.cs-filters__close i{font-size:16px}}.page__filters .Filter-Window{.Title{position:relative;margin:0;color:#000;border:none;background:none;padding:8px 0}.filter-checkbox-item,.filter-list-item,.RangeSlider-Container{padding:8px 16px}.RangeSlider-Values{.MinValue,.MaxValue{padding:0 16px}}.has-checkboxes{.filter-checkbox-item:has(.filter-checkbox-input){display:flex;align-items:flex-start;justify-content:center;flex-direction:column;.filter-checkbox-input{display:none;+.filter-checkbox-label{display:flex;align-items:center;gap:10px;font-weight:400;cursor:pointer;&::before{content:'';display:flex;align-items:center;justify-content:center;width:16px;height:16px;border-radius:2px;border:1px solid #C9C9C9;-webkit-transition:all 0.3s ease;-moz-transition:all 0.3s ease;-ms-transition:all 0.3s ease;-o-transition:all 0.3s ease;transition:all 0.3s ease}}&:checked+.filter-checkbox-label::before{content:'\2713 ';color:#fff;background:#fc0;border-color:#fc0}}}}}.cs-filters__footer{z-index:2;position:fixed;width:300px;left:0;bottom:0;padding:16px;background:#fff;box-shadow:0 -8px 10px 0 rgb(0 0 0 / .04);border-radius:0 0 10px 0;@media (min-width:769px){width:400px}.cs-button{height:40px;width:100%;border:#fff0;border-radius:10px;background-color:#fc0;outline:0;font-size:14px;color:#000;line-height:20px;font-weight:700;display:block;text-align:center;cursor:pointer}}}}.cs-category{width:100%;.open-filter{padding:12px;margin-right:8px;margin-top:8px;display:inline-block;border-radius:10px;color:#000;text-decoration:none;font-weight:700;.open-filter__svg{display:inline-block;vertical-align:middle;position:relative;width:24px;height:24px}.open-filter__text{font-weight:700}&:first-of-type{margin-left:0;display:inline;border:3px solid #fff0}&:first-of-type:hover{background-color:#fc0}&:hover{background-color:#FDF2C5;text-decoration:none;color:#000}}.product__buttons{display:flex;flex-direction:row;width:100%}}.page__products{display:flex;flex-direction:column}.cs-products{display:flex;flex-wrap:wrap;padding:0;margin:0 -12px;list-style:none;&.cs-products--block{.cs-product{display:flex;flex-flow:column wrap;margin-top:20px;padding-left:12px;padding-right:12px;.cs-product__image{position:relative;border-radius:10px;margin-bottom:8px;background-position:center;background-repeat:no-repeat;padding-bottom:75%;.cs-product__picture,.cs-product__img{position:absolute;top:0;right:0;bottom:0;left:0;width:auto;max-width:100%;height:100%;object-fit:cover;margin:auto}}.cs-product__labels{display:flex;flex-flow:row wrap;.discount__perc{border-radius:10px;padding:4px 8px 4px 8px;margin:0 8px 8px 0;font-size:14px;line-height:20px;font-weight:700;background-color:#FDF2C5}}}}&.cs-products--list{margin:-24px -12px 0 -12px;flex:0 1 100%;.cs-product{display:flex;flex-flow:row wrap;margin-top:40px;padding-left:12px;padding-right:12px}&.list--one{.cs-product{width:100%;.wrapper{display:flex;flex-flow:row wrap;margin-top:40px;width:100%;.product__col-one{width:15%;display:flex;flex-flow:column wrap;justify-content:space-between;vertical-align:top;margin-bottom:auto;position:relative;.cs-product__image{position:relative;background-position:center;background-repeat:no-repeat;padding-bottom:75%;border-radius:10px;background-size:cover;.cs-product__picture,.cs-product__img{position:absolute;top:0;left:0;bottom:0;right:0;display:block;margin-left:auto;margin-right:auto;width:auto;max-width:100%;height:auto;max-height:116px}}}.product__col-two{width:50%;padding-left:12px;padding-right:12px;.cs-product__title{display:block;padding-top:0}.cs-product__labels{display:flex;flex-flow:row wrap}.cs-product__short{margin-bottom:10px}}.product__col-three{width:35%;display:flex;flex-flow:column;.cs-product__prices{display:flex;flex-direction:column;justify-content:flex-start;flex:1 1 100%;.cs-product__price,.price__from{margin-right:8px}}.cs-product__action{.product__quantity{min-width:fit-content;@media screen and (min-width:992px) and (max-width:1199px){.product__quantity-input{width:45px}}}& .cs-button{width:50%;&.cs-button--primary{margin-right:8px}}}@media screen and (max-width:991px){.cs-product__action{flex-wrap:wrap;& .product__quantity{margin-bottom:8px}}}}.cs-product__stock{@media screen and (max-width:768px){&.hide-mobile{display:none}}@media screen and (min-width:769px){&.show-mobile{display:none}}}}}}&.list--two{.cs-product{width:50%;@media screen and (max-width:991px){width:100%}.wrapper{display:flex;width:100%;.product__col-one{display:flex;flex-flow:column wrap;justify-content:space-between;vertical-align:top;margin-bottom:auto;margin-right:8px;width:25%;.cs-product__image{position:relative;margin-bottom:8px;background-repeat:no-repeat;padding-bottom:75%;border-radius:10px;background-size:cover;display:block;.cs-product__picture,.cs-product__img{position:absolute;top:0;right:0;bottom:0;left:0;max-width:100%;max-height:100%;margin:0 auto}}.cs-product__order{width:100%;display:flex;flex-flow:row wrap;height:auto;.product__quantity{width:100%;display:flex;margin-right:0;margin-bottom:8px}.cs-product__action{align-items:center;display:flex;flex-grow:1;.cs-button{align-items:center;display:flex;flex-grow:1;justify-content:center}}}@media screen and (min-width:320px) and (max-width:480px){width:50%}}.product__col-two{padding-left:16px;padding-right:16px;width:75%;.cs-product__title{display:block}.cs-product__short,.cs-product__labels,.cs-product__prices{margin-bottom:8px}.cs-product__short{.cs-product__readmore{display:block}}.cs-product__prices{display:flex;flex-direction:column;justify-content:flex-start;flex:1 1 100%;font-weight:700;.cs-product__price,.price__from{margin-right:8px}.price__from{font-weight:400;text-decoration:line-through}}@media screen and (min-width:320px) and (max-width:480px){width:50%}}}}}}.cs-product__title{padding-top:8px;margin-bottom:8px;font-size:14px;line-height:20px;font-weight:700}.cs-product__data-below{margin-top:auto;.cs-product__short{margin-bottom:10px}.cs-product__prices{font-size:14px;line-height:20px;display:flex;flex-direction:column;justify-content:flex-start;.cs-product__price{margin-right:8px}.cs-product__price-value{font-weight:700;&.price__from{margin-right:8px;font-weight:400;text-decoration:line-through}}}.cs-product__unit{font-size:14px;line-height:20px;font-weight:400;margin-left:8px}}.cs-product__labels{.discount__perc,.label__new{border-radius:10px;padding:4px 8px 4px 8px;margin:0 8px 8px 0;font-size:14px;line-height:20px;font-weight:700;display:inline-block;background-color:#FDF2C5}}.cs-product__action{height:40px;display:flex;.wishlist-button{height:40px;display:flex}.product__quantity{.stepper{width:20px}}.cs-button{&.cs-button--view{flex-grow:1;display:flex;align-items:center;justify-content:center}}}&.block--one{.cs-product{width:calc(100% / 3);@media screen and (min-width:481px) and (max-width:991px){width:50%}@media screen and (max-width:480px){width:100%}}.cs-product__action{position:relative;.wishlist-dropdown{top:56px;left:16px;border-radius:10px}.cs-button.cs-button--view{flex-grow:1;display:flex;align-items:center;justify-content:center}}}&.block--two{margin:0;width:100%;.cs-product{.cs-button{flex-grow:1;display:flex;align-items:center;justify-content:center}@media screen and (max-width:550px){width:100%;.cs-product__action .cs-button{width:100%;display:flex;justify-content:center}}@media screen and (min-width:550px) and (max-width:991px){width:50%}@media screen and (min-width:992px) and (max-width:1280px){width:calc(100% / 3)}@media screen and (min-width:1281px){width:25%}}.cs-product__action{position:relative;.wishlist-dropdown{top:56px;left:16px;border-radius:10px}}}&.list--one{.cs-product__action{position:relative;.wishlist-dropdown{top:56px;right:10px;border-radius:10px}}}&.list--two{.cs-product__action{position:relative;.wishlist-dropdown{top:56px;right:8px;border-radius:10px;width:max-content}}}.paginator{.paginator__selected{color:#132A32;font-weight:400;background-color:#FDF2C5;border-radius:10px;padding:2px 4px}}}.Paginator-Container{margin-top:40px;.paginator__link{color:#132A32;font-weight:400;cursor:pointer;&.paginator__page{padding:4px 6px 4px 6px}}strong{&.paginator__selected{color:#132A32;background-color:#FDF2C5;border-radius:10px;padding:2px 4px 2px 4px}}}@media (max-width:500px){.cs-button__text{display:none}}@media (min-width:320px) and (max-width:767px){header{margin-top:8px}.header__img-title1{max-width:100%}h1.header__img-title1,h2.header__img-title1{font-size:22px;line-height:30px}.header-field-container,.header__order-title,.header__order-choice{margin-bottom:8px}.header-order-message{margin-top:8px}.c-certificates{width:100%;margin:16px 0 16px 0;padding:0}.newsletter__input input,.newsletter__input .newsletter__button{height:40px}.footer__top{margin-top:20px}.footer__top .footer__social{width:100%;margin-top:8px}.footer__top .footer__logo img{max-width:120px;max-height:80px}#NewsLetterEmailError .message,#NewsMailRegistration .message{padding:12px;font-size:14px}.container-footer .footer__legal{margin-bottom:8px}.container-footer .footer__astrix-text-text,.container-footer .footer__shipping-text,.container-footer .footer__powered-text{font-size:14px}.c-payment{width:100%;margin:16px 0 16px 0;padding:0}.c-payment img{max-width:100%}#SmallMobileBasket .SmallBasketWrapper{width:300px}#SmallMobileBasket .cart__footer{width:300px}#SmallMobileBasket .cart__footer button{height:40px}#SmallMobileBasket .cart__footer button span{font-size:14px;line-height:20px}#SmallMobileBasket .cart__none p{font-size:14px;line-height:20px}#SmallMobileBasket .cart__row1{padding:4px 0 4px 0}#SmallMobileBasket .cart__row2{padding:0 0 8px 0}#SmallMobileBasket .cart__row{padding:0 0 8px 0}#SmallMobileBasket .row__image{width:56px}#SmallMobileBasket .row__product{padding:0 0 0 8px;width:100%}.bundle-attribute-info a.tooltips span{padding:8px;border-radius:10px;padding-right:40px;position:fixed;right:10px}.bundle-attribute-info a.tooltips span:after{display:none}.bundle-attribute-info a.tooltips span:before{content:'';position:absolute;bottom:100%;right:4%;margin-left:-8px;width:0;height:0;border-bottom:8px solid #132a32;border-right:8px solid #fff0;border-left:8px solid #fff0}.GenericDialogStyling .ui-dialog-titlebar .ui-dialog-title{font-size:18px;line-height:26px}.products .product__button{height:40px}.products__block .wishlist__popup__content{top:-8px}.products__list .product{margin-top:20px}.list__one .product-order:not(.product-view){display:flex;flex-flow:row wrap}.list__one .quantity{width:100%;margin-right:0;margin-bottom:8px}.list__one input{width:calc(100% - 40px)}.list__one select{width:100%}.list__one .product__quantity-buttons .minus,.list__one .product__quantity-buttons .plus{width:20px}.list__one .product-info--desktop p,.list__one .product-info--desktop span.asterix{display:none}.list__one .hide--mobile{display:none}.list__one .wishlist__popup__content{top:-8px}.compare-button{margin-top:0}.compare-button label{font-size:14px;margin-bottom:8px}.compare-button--link{padding:0 0 0 8px}.compare-button--link a{font-size:14px}.subcats.subcats__block .subcat{width:33.3%;margin-bottom:48px}.subcat__one h6.subcat__title{bottom:-4px}.subcat__two .subcat__button{height:40px;padding:10px 12px 0 12px}.filter__sidebar__content{padding:4px 16px 0 16px}.filter__sidebar__footer{width:300px}.filter__sidebar__footer button{height:40px;font-size:14px;line-height:20px}.product-template--contemporary .product-header__slider__img .product-header__img,.product-template--contemporary .product-header__slider__img .product-header__video{min-height:320px}.cta__button.hook__product-quotation{height:40px}.product-template--contemporary .compare-button{margin-top:8px}.product-template--contemporary .page__viewed-by-others .product__button__text,.product-template--contemporary .page__most-viewed .product__button__text,.product-template--contemporary .page__viewed-recently .product__button__text,.product-template--contemporary .page__product__relevant .product__button__text{margin-top:-2px}.product-template--contemporary .page__viewed-by-others,.product-template--contemporary .page__most-viewed,.product-template--contemporary .page__viewed-recently,.product-template--contemporary .page__product__relevant{margin-bottom:20px}.form-inline .form-group input{margin-bottom:0}.form-inline label{color:#132A32}.StandardButton,.standard__button,.cs-button{height:40px;font-size:14px;padding:10px 24px 10px 24px}.btn-basic{height:32px;padding:8px 16px 8px 16px;font-size:10px;line-height:14px}a.tooltips span{font-size:14px}.container-header{border-bottom:none}.c-blog-info,.c-blog-time,.c-blog-author,.c-blog-date,.c-blog-comments{font-size:14px}.PageElement-contact-form,.PageElement-conditions,.PageElement-mailinglist-opt-in{padding:16px 8px 16px 8px}.ProductFilterLayout.filter_layout{margin-bottom:8px}button.StandardButton.cta__button.cta__primary.product-order__button.hook__product-order,button.standard__button.cta__button.cta__primary.product-order__button.hook__product-order{margin-top:0}.discount-coupon__button--add{width:100%;margin-top:15px}.basket__order-button{display:flex;flex-direction:column}.basket__order-button--continue{order:2}.basket__order-button--order{order:1}.basket-row__product-amount select,.basket-row__product-amount__input,.basket-product-amount-input{width:75px}}@media (max-width:767px){.basket-product-amount{width:50%!important;display:flex}.cs-button__text{display:none}.basket-price{width:50%!important}.basket-product-amount{width:50%!important;display:flex}.basket-price{width:50%!important}.global__breadcrumbs ul{margin:16px 0 8px 0}.nav__logo img{max-height:40px;max-width:80px}.nav-field-container--desktop{display:none}.nav-field-container--mobile{width:100%;margin-bottom:8px}.nav__icons{display:none}.icon__cart.mobile{margin-bottom:0}.icon__cart.mobile svg{margin-bottom:-5px}.nav__bottom{display:none}.nav__bottom .container{width:auto}.product-template--advanced .product,.product-template--advanced .product-attributes{flex-direction:column;width:100%;padding:0}.product-template--advanced .product-attributes{margin-top:40px}.product-template--advanced .product .product__thumb{order:1;width:100%;margin-top:10px}.product-template--advanced .product-information{display:block}.product-template--advanced .product-information .product__specs{margin-left:0;width:100%}.product-template--advanced .product-bundle .bundle__container .bundle__products,.product-template--advanced .product-bundle .bundle__container{flex-direction:column}.product-template--advanced .product-bundle .bundle__plus svg{margin:10px 0}.product-template--advanced .product-bundle .bundle__info{flex-direction:column;margin-top:30px;padding-left:0}.product-template--advanced .product-bundle .bundle__info .bundle__discount,.product-template--advanced .product-bundle .bundle__info .bundle__items,.product-template--advanced .product-bundle .bundle__info .bundle__price--old,.product-template--advanced .product-bundle .bundle__info .bundle__price--new{display:inline-block;margin-bottom:10px}.product-template--advanced .product-bundle .bundle__info .bundle__price--old,.product-template--advanced .product-bundle .bundle__info .bundle__price--new{margin-right:6px}#CookieBar{width:100%}.CookieBarSize{flex-direction:column;-ms-flex-direction:column;-webkit-flex-direction:column}.CookieBarDisable{display:block}#form__cookie-preference{margin-right:20px}#form__cookie-preference ul{margin-top:10px;padding-left:0}#form__cookie-preference ul li{list-style-type:none;padding:0;margin:0;float:none}.CookieBarButtonAccept,.CookieBarButtonDisableAccept,.CookieBarButtonReject,.CookieBarButtonDisableReject{text-align:center;width:100%;display:block;margin-right:0;margin-top:10px}.ui-dialog .ui-dialog-buttonpane .ui-dialog-buttonset{flex-direction:column}.ui-dialog .ui-dialog-buttonpane button{width:100%}.GenericDialogStyling.cookie_popup_dialog{width:auto!important;position:absolute;left:50%!important;transform:translateX(-50%)}.product-template--simple .product__image .slick-slide iframe{position:absolute;max-width:100%;max-height:160px}.container-order-button .StandardButton,.container-order-button .standard__button{margin-top:0}.basket-row__product{flex-wrap:wrap;flex-direction:row}.basket-row__product .basket-row__product-price__content{display:block;width:50%;text-align:right;line-height:40px}.basket-row__summary .basket__price--total .basket__price--total-label{justify-content:flex-start}.basket-row__product-amount{justify-content:flex-start}.CustomerWishlist{justify-content:flex-start}.filter_bar{display:flex;flex-direction:column}.product__quantity{display:flex}.page__basket__discount-coupon .discount-coupons .discount-coupon__remove,.page__basket__discount-coupon .discount-coupons .discount-coupon__remove .discount-coupon__button--remove,.page__basket__discount-coupon .discount-coupons .discount-coupon__add,.page__basket__discount-coupon .discount-coupons .discount-coupon__add .discount-coupon__button--add,.page__basket__order-button .basket__order-button--continue,.page__basket__order-button .basket__order-button--order{width:100%}.page__basket__discount-coupon .discount-coupons>div{margin-bottom:16px}.page__row-summary .basket__price--total .basket__price--total-label,.page__basket__summary .basket-summary .basket-summary--text,.page__basket__summary .basket__price--total .basket__price--text{text-align:left}.page__basket__order-button .basket__order-button .basket__order-button--order,.page__basket__order-button .basket__order-button .basket__order-button--continue{margin-bottom:16px}}@media (min-width:768px) and (max-width:991px){.product-calculator.product-calculator--layout2 .product-calculator__content{flex-wrap:wrap}.product-calculator.product-calculator--layout2 .product-calculator__content--wrapper{flex:calc(50% - 15px);margin-right:15px}.product-calculator.product-calculator--layout2 .product-calculator__content--wrapper:nth-child(2){margin-right:0!important}.discount-coupon__button--add{width:100%}}@media screen and (min-width:769px) and (max-width:1199px){.basket-row__product-image-container{width:30%}}@media screen and (min-width:769px) and (max-width:1199px){.basket-row__product-amount select,.basket-row__product-amount__input,.basket-product-amount-input{width:100px;max-width:100px}}@media (min-width:769px) and (max-width:1199px) and (orientation:landscape){.basket-row__product-amount select,input[type="text"].basket-row__product-amount__input.form-control,input[type="password"].basket-row__product-amount__input.form-control,.basket-product-amount-input{width:75px}}@media screen and (min-width:1200px){.basket-row__product-image-container{margin:10px 10px 10px 0}.basket-row-content-product-info,.basket-row__product-info{width:100%}.basket-row__product-amount select,.basket-row__product-amount__input,.basket-product-amount-input{width:100px;max-width:100px}.basket-row__product-amount,.CustomerWishlist{justify-content:flex-end}}.page__compound{display:flex;flex-direction:column;align-items:stretch;justify-content:center;gap:30px}.compound-element__title{margin-bottom:10px;font-weight:700;display:flex;gap:15px}.compound-element__title--multi{color:#999;font-weight:400}.page__compound__element>.page__compound__element__error,.product__button__error{margin-top:10px;display:flex;flex-direction:column;align-items:flex-start;justify-content:center}.page__compound__element>.page__compound__element__error>span,.product__button__error>span{color:red}.compound-element__items>.item{position:relative;border:1px solid #DDD;border-radius:3px;text-align:center;padding:1px;-webkit-user-select:none;-moz-user-select:none;-ms-user-select:none;user-select:none}.compound-element__items>.item.item--selected{border:2px solid #000;cursor:pointer;padding:0}.compound-element__items>.item.item--disabled{cursor:default;&::before{content:'';position:absolute;top:0;bottom:0;left:0;right:0;background-color:rgb(241 241 241 / .67);z-index:1}}.compound-element__items>.item>.item__information>.item__price{display:flex;flex-direction:column;align-items:center;justify-content:stretch;color:#333}.compound-element__items>.item>.item__information>.item__price>.item__price--discount{color:#999;font-size:13px;text-decoration:line-through 1px solid #999}.compound-element__items>.item>.item__amount{display:flex;align-items:center;justify-content:center;flex-direction:row-reverse;max-width:fit-content;margin:0 auto;position:relative}.compound-element__items>.item>.item__amount>.amount__input{text-align:center;padding:13px;margin:10px;max-width:50px;border:1px solid #3333;outline:0}.compound-element__items>.item>.item__amount>.amount__minmax{display:none;align-items:flex-start;justify-content:center;flex-direction:column;position:absolute;left:-100px;background-color:#000;opacity:80%;color:#FFF;padding:6px 10px;border-radius:5px}.compound-element__items--blocklayout{--numCols:3;display:grid;grid-template-columns:repeat(var(--numCols),1fr);gap:5px}.compound-element__items--blocklayout.compound-element__items--one{--numCols:1}.compound-element__items--blocklayout.compound-element__items--two{--numCols:2}.compound-element__items--blocklayout.compound-element__items--three{--numCols:3}.compound-element__items--blocklayout>.item{display:grid;grid-template-rows:subgrid;grid-row:span 5}.compound-element__items--blocklayout>.item>.item__image{align-self:center;padding:10px;grid-row:1 / span 1}.compound-element__items--blocklayout>.item>.item__image img{max-width:100%}.compound-element__items--blocklayout>.item>.item__information{display:grid;grid-row:2 / span 2;grid-template-rows:subgrid;.item__price{justify-content:center}}.compound-element__items--blocklayout .item__attributes{display:flex;align-items:center;justify-content:center;font-size:13px;grid-row:4 / span 1}@media (max-width:399px){.compound-element__items--blocklayout.compound-element__items--three .item__attributes>.attributes__text{flex-basis:0%}}.compound-element__items--blocklayout .item__attributes>.attributes__text{color:#999;padding-left:5px}.compound-element__items--blocklayout>.item>.item__amount{grid-row:5 / span 1}.compound-element__items--listlayout{display:grid;grid-template-columns:auto 3fr auto auto;gap:10px}.compound-element__items--listlayout>.item{display:grid;grid-template-columns:subgrid;grid-column:span 4;align-items:center;justify-content:center;column-gap:15px}.compound-element__items--listlayout>.item>.item__image{min-width:52px;margin:10px 15px;grid-column:1}.compound-element__items--listlayout>.item>.item__image img{max-width:52px}.compound-element__items--listlayout>.item>.item__information>.item__title{grid-column:2;text-align:start;word-break:break-word}.compound-element__items--listlayout>.item>.item__information>.item__price{grid-column:3}.compound-element__items--listlayout>.item>.item__amount{grid-column:4}.compound-element__items--listlayout>.item>.item__amount>.amount__input{margin-right:15px}.compound-element__items--listlayout>.item>.item__attributes{grid-column:1 / span 4;background-color:#F5F5F5;border-top:1px dashed #DDD;padding:10px 15px;display:flex;align-items:center;justify-content:stretch;flex-direction:column;gap:5px}.item__attributes>.attributes__title{align-self:flex-start;font-weight:700;margin:0}.item__attributes>.attributes__options{align-self:stretch;padding:8px 8px 8px 15px;border:1px solid #000}.item__attributes>select.attributes__options{background:url('data:image/svg+xml,<svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><g clip-path="url(%23a)"><path d="m6 9 6 6 6-6" stroke="%23000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></g><defs><clipPath id="a"><path fill="%23fff" d="M0 0h24v24H0z"/></clipPath></defs></svg>') no-repeat right #FFF;background-size:24px;background-position-y:50%;background-position-x:calc(100% - 8px);-webkit-appearance:none;-moz-appearance:none}.page__compound__composition{padding:20px;background-color:#FAFAFA;margin:30px 0 15px 0;line-height:150%}.page__compound__composition>h4{margin:0;margin-bottom:5px;font-size:18px;font-weight:700}.page__compound__composition>.page__composition-element{display:grid;grid-template-columns:repeat(2,1fr);font-size:14px}.page__compound__composition>.page__composition-element>.element__items{display:flex;flex-direction:column;flex-wrap:wrap;align-items:flex-start;justify-content:stretch}.page__compound__composition>.page__composition-element>.element__items>.item__name{display:flex;flex-direction:column;flex-wrap:wrap;align-items:flex-start;justify-content:stretch}.page__compound__composition>.page__composition-element>.element__items>.item__name>.item__name--options:nth-of-type(2){display:none}.page__compound__composition>.page__composition-element>.element__items>.item__name>.item__name--options{text-decoration:underline 1px}.page__compound__composition>.page__composition-element>.element__items>.item__name>.item__composition--attributes{display:none;flex-direction:column}.page__compound__composition>.page__composition-element>.element__items>.item__name>.item__name--options:hover{cursor:pointer}.attribute__popup>.item__attributes{width:100%;display:flex;flex-direction:column}.attribute__popup>.item__attributes>.attributes__options{margin-bottom:12px;margin-top:3px;border:2px solid #E1E1E180}.compound__attribute__dialog--visible{display:block}.compound__button--order{min-width:100%}.compound__product__variants__title--container{display:flex;flex-direction:row;gap:10px;align-items:center}.page__product__variants--title{font-weight:700}.page__product__variants--subtitle{color:#999;font-weight:400;font-size:12px}.page__product__variants{display:flex;flex-direction:row;gap:10px;margin-top:10px;margin-bottom:10px;flex-wrap:wrap}.page__product__variants>a{display:flex;align-items:center;border:1px solid #DDD;padding:1px;border-radius:3px}.page__product__variants>a:hover{border:1px solid #000}.page__product__variants>a.color-variant{border:none}.product-variations__picture>picture>img{max-width:70px}@media (max-width:499px){.compound-element__items--blocklayout.compound-element__items--three{--numCols:2}.compound-element__items>.item>.item__information{display:flex;justify-content:center;flex-direction:column}.compound-element__items--blocklayout>.item>.item__information{align-items:center}.compound-element__items--listlayout>.item>.item__information{align-items:flex-start;text-align:start}.page__basket__row a.tooltips>span{display:flex;flex-direction:column}}@media (min-width:992px) and (max-width:1200px){.compound-element__items--blocklayout.compound-element__items--three{--numCols:2}}@media (hover:hover){.compound-element__items>.item:not(.item--disabled):hover{border:2px solid #000;cursor:pointer;padding:0}.compound-element__items>.item>.item__amount>.amount__input:hover+.amount__minmax{display:flex;cursor:auto}}@media (hover:none){.compound-element__items>.item>.item__amount>.amount__input:focus+.amount__minmax{display:flex;cursor:auto}}</style><!-- loading non-essential non-framework css --><script type="text/javascript">
    const ConsentManager = {
        init: function() {
            this.applyConsents();
        },
        applyConsents: function() {

            let aJavascriptCookieErrors = [];

            $('[type="opt-in"]').each(function() {
								if (!Cookiepolice.isAllowed($(this).data('category'))) {
																						return;
					
										if ($(this).attr('id') !== 'GoogleAnalytics') {
						return;
					}
				}

                if ($(this).is('SCRIPT')) {
                    try {
                        let newElement = document.createElement('script');
                        newElement.innerText = $(this).text();
                        newElement.text = $(this).text();
                        newElement.id = $(this).attr('id');
                        newElement.name = $(this).attr('name');
                        newElement.defer = $(this).attr('defer');
                        newElement.async = $(this).attr('async');

                        if (typeof $(this).data('src') != 'undefined') {
                            newElement.src = $(this).data('src');
                        }

                                                $(newElement).attr('type', 'application/javascript');
                        $(this).replaceWith(newElement);
                    } catch (error) {
                        let oError = new Object();
                        oError.name = $(this).attr('name');
                        oError.src = $(this).data('src');
                        oError.category = $(this).data('category');
                        oError.exampleText = $(this).text().substr(0, 40);
                        oError.error = new Object();
                        oError.error.name = error.name;
                        oError.error.message = error.message;
                        oError.error.stack = error.stack;
                        aJavascriptCookieErrors.push(oError);
                    }
                }
            });

            if (aJavascriptCookieErrors.length !== 0) {
                xajax_NotifyJavascriptCookieErrors(aJavascriptCookieErrors);
            }
        },
    };


    Cookiepolice.init(["functional","statistic","marketing"], []);

    $(function() {
        ConsentManager.init();
	});
</script>
				<meta property="og:title" content="Lakopmaat"><meta property="og:locale" content="nl_NL"><meta property="og:url" content="https://www.lakopmaat.nl"><meta property="og:site_name" content="Lakopmaat"><meta property="og:description" content="Bij Lakopmaat maken wij professionele spuitbussen en lakstiften volledig op basis van de originele kleurcode van uw voertuig. Of u nu een kleine kras wilt bijwerken of een onderdeel opnieuw wilt spuiten: met onze lak krijgt u een perfecte kleurmatch zoals af fabriek."><meta name="description" content="Bij Lakopmaat maken wij professionele spuitbussen en lakstiften volledig op basis van de originele kleurcode van uw voertuig. Of u nu een kleine kras wilt bijwerken of een onderdeel opnieuw wilt spuiten: met onze lak krijgt u een perfecte kleurmatch zoals af fabriek."><meta name="keywords" content="lakopmaat"><meta name="robots" content="index, follow"><link rel="alternate" type="application/rss+xml" title="Nieuwste producten van Lakopmaat" href="/ExportBestanden/RSS.php?Type=product"><link rel="alternate" type="application/rss+xml" title="Populairste aanbiedingen van Lakopmaat" href="/ExportBestanden/RSS.php?Type=offer"><link rel="alternate" type="application/rss+xml" title="Laatste nieuws van Lakopmaat" href="/ExportBestanden/RSS.php?Type=news"><script id="GoogleAnalytics" type="application/javascript">	

</script><script>
    	function GA_linkByPost(url) {
		GA_link(url, '_linkByPost')
	}

    	function GA_link(url, pushType = '_link') {
		if (url === undefined) {
			return false;
		}
					document.location = url;
        		return false;
	}
</script>
<!-- Google analytics -->
<script>
	function GTMGetConsent(type) {
				if (Cookiepolice.isAllowed(type)) {
			return "granted"
		}
		return "denied"
	}

	function GTMPushConsent() {
		window.dataLayer = window.dataLayer || [];
		window.dataLayer.push(arguments);
	}

	function GTMUpdateConsent() {
						GTMPushConsent("consent", "update", {
			ad_storage: GTMGetConsent('marketing'),
			ad_user_data: GTMGetConsent('marketing'),
			ad_personalization: GTMGetConsent('marketing'),
			analytics_storage: GTMGetConsent('statistic'),
			functionality_storage: GTMGetConsent('functional'),
			personalization_storage: GTMGetConsent('marketing'),
			security_storage: GTMGetConsent('functional')
		});

		window.dataLayer.push({
			event: 'cookie_consent_update'
		});
	}

			let DefaultsSet = Cookiepolice.isAllowed('statistic') || Cookiepolice.isAllowed('marketing');

		function GTMDefaultConsent() {
		if (DefaultsSet) {
			return;
		}
		DefaultsSet = true;

				GTMPushConsent("consent", "default", {
			ad_storage: "denied",
			ad_user_data: "denied",
			ad_personalization: "denied",
			analytics_storage: "denied",
			functionality_storage: "granted",
			personalization_storage: "denied",
			security_storage: "granted",
			wait_for_update: 500
		});
	}

	let GTMContainerLoaded = false;
	
		function GTMLoadContainer(DoUpdate = true) {
		if (GTMContainerLoaded) {
			GTMUpdateConsent();
						return;
		}

		GTMDefaultConsent();
		if (DoUpdate) {
			GTMUpdateConsent();
		}

		(function(w,d,s,l,i){ w[l]=w[l]||[];w[l].push({ 'gtm.start':
					new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
				j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
				'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
		})(window,document,'script','dataLayer', '');

		GTMContainerLoaded = true;
	}

	// End Google Tag Manager
</script>

<script id="undefined" type="application/javascript">

			// Google Tag Manager
		    </script>
<!-- End Google analytics -->
<script></script><!-- JsonLd --><script type="application/ld+json">[{"@context":"http:\/\/schema.org","@type":"Organization","@id":"https:\/\/www.lakopmaat.nl\/","address":{"@type":"PostalAddress","streetAddress":"Eikebladvlinder 13","addressLocality":"Enschede","postalCode":"7534LE","addressCountry":"NL"},"telephone":"0652021613","name":"Cipolletti"},{"@context":"http:\/\/schema.org","@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"Home"}]} ]</script>
<script>

				const PRODUCT_COMPARISON_ENABLED = true;
	

	// Init Global ajaxRequest variabele.
    var ajaxRequest = {
        callbacks: [],
        doOrder: function(obj) {
			if(typeof(this.callbacks['doOrder']) == 'undefined') {
				this.callbacks['doOrder'] = [];
			}

			this.callbacks['doOrder'][this.callbacks['doOrder'].length] = {
				'onError': obj.onError,
				'onSuccess': obj.onSuccess ,
			}

        },
		doMultipleOrder: function(obj) {
			if(typeof(this.callbacks['doMultipleOrder']) == 'undefined') {
				this.callbacks['doMultipleOrder'] = [];
			}

			this.callbacks['doMultipleOrder'][this.callbacks['doMultipleOrder'].length] = {
				'onError': obj.onError,
				'onSuccess': obj.onSuccess ,
			}
		},
		doAskAQuestion: function(obj) {
			/* Call back hooks voor stel een vraag formulier. */
			if(typeof(this.callbacks['doAskAQuestion']) == 'undefined') {
				this.callbacks['doAskAQuestion'] = [];
			}

			this.callbacks['doAskAQuestion'][this.callbacks['doAskAQuestion'].length] = {
				'onError': obj.onError,
				'onSuccess': obj.onSuccess ,
			}
		},
        callbackSuccess: function(name, data) {
            if(typeof(data) == 'undefined') {
                data = {};
            }
			this.callbacks[name].forEach(function( element ) {
				if(typeof(element['onSuccess']) != 'undefined') {
					element['onSuccess'](data);
				}
			});
        },
        callbackError: function(name, data) {
			if(typeof(data) == 'undefined') {
				data = {};
			}
			this.callbacks[name].forEach(function( element ) {
				if(typeof(element['onError']) != 'undefined') {
					element['onError'](data);
				}
			});
        },
		loadTakeoutChecker: function(obj) {
			if(typeof(this.callbacks['loadTakeoutChecker']) == 'undefined') {
				this.callbacks['loadTakeoutChecker'] = [];
			}

			this.callbacks['loadTakeoutChecker'][this.callbacks['loadTakeoutChecker'].length] = {
				'onError': obj.onError,
				'onSuccess': obj.onSuccess ,
			}
		},
		doSetCookiePreference: function (obj) {
			if (typeof (this.callbacks['doSetCookiePreference']) == 'undefined') {
				this.callbacks['doSetCookiePreference'] = [];
			}
			this.callbacks['doSetCookiePreference'][this.callbacks['doSetCookiePreference'].length] = {
				'onError': obj.onError,
				'onSuccess': obj.onSuccess,
			}
		}
    };

	ajaxRequest.doSetCookiePreference({
		onSuccess: function() {
			// Hide cookiebar + init modulaire element voor als die op dezelfde pagina zit.
			$("#CookieBar").hide();
			ReloadModularElementCookiesForm();

			// Init de consentmanager.
			ConsentManager.init();
		}
	});

	function ReloadModularElementCookiesForm()
	{
		// Zoek het cookie element.
		let Cookies = document.cookie.replace(/(?:(?:^|.*;\s*)cookie_preference\s*\=\s*([^;]*).*$)|^.*$/, "$1");

		// Split naar array, dat maakt de controle overzichtelijk.
		let CookieSettings = Cookies.split('%2C');

		if (CookieSettings.includes('marketing')) {
			$('#Marketing').attr('checked', true);
		}

		if (CookieSettings.includes('statistic')) {
			$('#Analytics').attr('checked', true);
		}
	}

	// Search form triggers for specific templates:
	// - Abeo
	// - Aperto
	// - BBStyle
	// - Enoza
	// - Guido
	// - Kameleon
	const SearchTriggers = document.getElementsByClassName("banner__search-button");

	$(function() {
		for(let i = 0; i < SearchTriggers.length; i++) {
			SearchTriggers[i].addEventListener('click', function(event) {
				event.target.closest('form').submit();
			});
		}
	});

</script>

<!-- cookie permission setten -->
<script>function SetCookiePreference() {xajax_SetCookiePreference(xajax.getFormValues('form__cookie-preference'));}function CookiePermission(event, Value, url) {event.preventDefault();xajax_SetCookiePermission(Value);}function ResetMobileRedirect(){xajax_ResetMobileRedirect();}</script>
</head>

<body style="cursor: default;">























<nav class="container-nav">
	<!-- Nav boven -->
		<div class="nav-bg__top">
		<div class="container">
			<div class="nav__top slick slick-initialized slick-slider" data-cy="nav-bg__top" style="display: block; visibility: visible; opacity: 1;">
									<div class="slick-list"><div class="slick-track" style="opacity: 1; width: 2820px;"><div class="nav__notification nav__usp slick-slide" data-slick-index="0" aria-hidden="true" style="width: 940px; position: relative; left: 0px; top: 0px; z-index: 998; opacity: 0; transition: opacity 500ms;" tabindex="-1">
												<span class="nav__usp-text text--extra-small text--strong">
							USP&nbsp;1
						</span>
					</div><div class="nav__notification nav__usp slick-slide slick-current slick-active" data-slick-index="1" aria-hidden="false" style="width: 940px; position: relative; left: -940px; top: 0px; z-index: 999; opacity: 1;" tabindex="0">
												<span class="nav__usp-text text--extra-small text--strong">
							USP&nbsp;2
						</span>
					</div><div class="nav__notification nav__usp slick-slide" data-slick-index="2" aria-hidden="true" style="width: 940px; position: relative; left: -1880px; top: 0px; z-index: 998; opacity: 0;" tabindex="-1">
												<span class="nav__usp-text text--extra-small text--strong">
							USP&nbsp;3
						</span>
					</div></div></div>
													
													
							</div>
		</div>
	</div>
		<!-- Nav midden -->
	<div class="nav-bg__center">
		<div class="container">
			<div class="nav__center">
				<!-- Toggle -->
				<div class="nav__toggle">
					<div class="nav__toggle-line"></div>
					<div class="nav__toggle-line"></div>
					<div class="nav__toggle-line"></div>
				</div>
				<!-- Logo -->
				<a href="/" class="nav__logo"><img alt="logo" src="https://www.lakopmaat.nl/Files/10/399000/399149//Oliver/Media/280x160/logo.png"></a>
				<!-- Zoeken -->
				<div class="nav-field-container--desktop">
					<i class="fa fa-search icon" onclick="window.location='https://www.lakopmaat.nl/nl/website/index.php?Show=Search&amp;KeyWord=' + encodeURIComponent($('#SearchField-desktop').val());"></i>
					<input id="SearchField-desktop" type="search" class="nav__search" name="zoeken" placeholder="Waar ben je naar op zoek?" onkeydown="if (event.keyCode == 13) window.location='https://www.lakopmaat.nl/nl/website/index.php?Show=Search&amp;KeyWord=' + encodeURIComponent($('#SearchField-desktop').val());">
									</div>
				<!-- Icon winkelwagen mobiel -->
				<span class="nav__icon icon__cart mobile">
					<span data-cart-counter="" class="cart-counter cart__counter hide-it">0</span>
					<svg width="24px" height="24px" viewBox="0 0 24 24" version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
						<title>Winkelwagen</title>
						<g id="icons/icon-basket" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">
							<g id="icon-basket" stroke="#132A32" stroke-width="2">
								<g id="basket" transform="translate(6.000000, 6.000000)">
									<polyline id="Path" points="8 0 12.8 4.8 11.7024 12 1.0976 12 0 4.8 4.8 0"></polyline>
									<line x1="0" y1="4.8" x2="12.8" y2="4.8" id="Path"></line>
								</g>
							</g>
						</g>
					</svg>
					<div id="SmallMobileBasket">
						<div class="SmallBasketWrapper">
	<input class="cartQuantity" type="hidden" value="0">
	<div class="cart  cart-empty">
		<div class="cart__container">
			<div class="cart__header">
								<h4>Winkelwagen</h4>
				<span class="cart__close">
    			<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 32 32" version="1.1">
                    <g id="surface1">
                        <path d="M 7.21875 5.78125 L 5.78125 7.21875 L 14.5625 16 L 5.78125 24.78125 L 7.21875 26.21875 L 16 17.4375 L 24.78125 26.21875 L 26.21875 24.78125 L 17.4375 16 L 26.21875 7.21875 L 24.78125 5.78125 L 16 14.5625 Z "></path>
                    </g>
                </svg>
    		</span>
			</div>
			<div class="cart__content">
									<div class="cart__none">
						<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 32 32" version="1.1">
							<g id="surface1">
								<path d="M 8.5 5 L 5 9.65625 L 5 27 L 27 27 L 27 9.65625 L 23.5 5 Z M 9.5 7 L 22.5 7 L 24 9 L 8 9 Z M 7 11 L 25 11 L 25 25 L 7 25 Z M 13 13 C 12.449219 13 12 13.449219 12 14 C 12 14.550781 12.449219 15 13 15 L 19 15 C 19.554688 15 20 14.550781 20 14 C 20 13.449219 19.554688 13 19 13 Z M 19 18 L 18 19 L 18 21 L 20 21 L 20 19 Z M 23 18 L 22 19 L 22 21 L 24 21 L 24 19 Z M 18 22 L 18 24 L 24 24 L 24 22 Z "></path>
							</g>
						</svg>
						<p>Er zijn nog geen producten in jouw winkelwagen geplaatst. </p>
					</div>
							</div>
			<div class="cart__footer">
									<button type="button" class="primary product-order__button" onclick="window.location.href='https://www.lakopmaat.nl/nl/website/index.php?Show=WebShopBasket'"><span>Winkelwagen (€ 0,00)</span></button>
							</div>
		</div>
	</div>
</div>
					</div>
				</span>

				<!-- Icons -->
				<div class="nav__icons">
															<div class="profile__wrapper">
						<span class="nav__icon profile__dropdown">
							<svg width="24px" height="24px" viewBox="0 0 24 24" version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
							  <title>Mijn account</title>
							  <g id="icons/icon-person" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">
							    <g id="icon-person" stroke="#132A32" stroke-width="2">
							      <g id="person" transform="translate(6.000000, 4.800000)">
							        <path d="M0,12.8 C0,10.4 3.2,10.4 4.8,8.8 C5.6,8 3.2,8 3.2,4 C3.2,1.3336 4.2664,0 6.4,0 C8.5336,0 9.6,1.3336 9.6,4 C9.6,8 7.2,8 8,8.8 C9.6,10.4 12.8,10.4 12.8,12.8" id="Path"></path>
							      </g>
							    </g>
							  </g>
							</svg>
						</span>
            <ul>
              <li>
                                  <a href="https://www.lakopmaat.nl/nl/website/index.php?Show=WebShopUserLogin">Login</a>
                              </li>
            </ul>
          </div>
															<a href="/nl/website/index.php?Show=CustomerWishlistLogin">
						<span class="nav__icon favourites">
							<svg width="24px" height="24px" viewBox="0 0 24 24" version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
							  <title>Verlanglijstje</title>
							  <g id="icons/icon-favourite" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">
							    <g id="icon-favourite" stroke="#132A32" stroke-width="2">
							      <g id="favourite" transform="translate(5.000000, 6.000000)">
							        <path d="M6.66666667,12 L5.7,11.1367847 C2.26666667,8.0828338 0,6.06866487 0,3.59673025 C0,1.58256131 1.61333333,0 3.66666667,0 C4.82666667,0 5.94,0.529700273 6.66666667,1.36675749 C7.39333333,0.529700273 8.50666667,0 9.66666667,0 C11.72,0 13.3333333,1.58256131 13.3333333,3.59673025 C13.3333333,6.06866487 11.0666667,8.0828338 7.63333333,11.1433243 L6.66666667,12 Z" id="Path"></path>
							      </g>
							    </g>
							  </g>
							</svg>
						</span>
					</a>
										<span class="nav__icon icon__cart desktop">
						<span data-cart-counter="" class="cart-counter cart__counter hide-it">0</span>
						<svg width="24px" height="24px" viewBox="0 0 24 24" version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
							<title>Winkelwagen</title>
							<g id="icons/icon-basket" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">
								<g id="icon-basket" stroke="#132A32" stroke-width="2">
									<g id="basket" transform="translate(6.000000, 6.000000)">
										<polyline id="Path" points="8 0 12.8 4.8 11.7024 12 1.0976 12 0 4.8 4.8 0"></polyline>
										<line x1="0" y1="4.8" x2="12.8" y2="4.8" id="Path"></line>
									</g>
								</g>
							</g>
						</svg>
						<div id="SmallBasket">
							<div class="SmallBasketWrapper">
  <input class="cartQuantity" type="hidden" value="0">
  <div class="cart  cart-empty">
    <div class="cart__container">
      <div class="cart__header">
                <h4>Winkelwagen</h4>
        <span class="cart__close">
          <svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 32 32" version="1.1">
              <g id="surface1">
                  <path d="M 7.21875 5.78125 L 5.78125 7.21875 L 14.5625 16 L 5.78125 24.78125 L 7.21875 26.21875 L 16 17.4375 L 24.78125 26.21875 L 26.21875 24.78125 L 17.4375 16 L 26.21875 7.21875 L 24.78125 5.78125 L 16 14.5625 Z "></path>
              </g>
          </svg>
  		  </span>
      </div>
      <div class="cart__content">
                  <div class="cart__none">
              <svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 32 32" version="1.1">
                  <g id="surface1">
                      <path d="M 8.5 5 L 5 9.65625 L 5 27 L 27 27 L 27 9.65625 L 23.5 5 Z M 9.5 7 L 22.5 7 L 24 9 L 8 9 Z M 7 11 L 25 11 L 25 25 L 7 25 Z M 13 13 C 12.449219 13 12 13.449219 12 14 C 12 14.550781 12.449219 15 13 15 L 19 15 C 19.554688 15 20 14.550781 20 14 C 20 13.449219 19.554688 13 19 13 Z M 19 18 L 18 19 L 18 21 L 20 21 L 20 19 Z M 23 18 L 22 19 L 22 21 L 24 21 L 24 19 Z M 18 22 L 18 24 L 24 24 L 24 22 Z "></path>
                  </g>
              </svg>
              <p>Er zijn nog geen producten in jouw winkelwagen geplaatst. </p>
          </div>
              </div>
      <div class="cart__footer">
                  <button type="button" class="primary product-order__button" onclick="window.location.href='https://www.lakopmaat.nl/nl/website/index.php?Show=WebShopBasket'"><span>Winkelwagen (€ 0,00)</span></button>
              </div>
    </div>
  </div>
</div>
						</div>
					</span>
				</div>
			</div>
		</div>
	</div>
	<!-- Nav onder -->
	<div class="nav-bg__bottom">
		<div class="nav__bottom" style="z-index: 100;">
			<div class="container container__inline-single   ">

				<!-- NAVIGATION : CATEGORIES -->

				
					<div class="nav_main-item nav__categories">
						<div class="mega__toggle mega__categories" style="background: rgb(252, 252, 252);">
							<span>Categorieën</span>
							<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 32 32" version="1.1">
								<g id="surface1">
									<path d="M 4.21875 10.78125 L 2.78125 12.21875 L 15.28125 24.71875 L 16 25.40625 L 16.71875 24.71875 L 29.21875 12.21875 L 27.78125 10.78125 L 16 22.5625 Z "></path>
								</g>
							</svg>
						</div>
						<h5>Categorieën</h5>
						<div class="categories__wrapper" style="top: 52.4531px; display: none; z-index: 0;">
							<ul class="nav-level__main" data-max="5" style="min-height: 220px;">
																	<li class="category_item">
										<a class="nav__parent" href="https://www.lakopmaat.nl/nl/Spuitbussen">
											<span>Spuitbussen</span>
																							<span class="sub__arrow">
													<svg viewBox="0 0 16 28" version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" fill=""><g id="cs-icon__collapse-arrow" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd"><g id="cs-icon__collapse-arrow" transform="translate(8.000000, 14.000000) rotate(-270.000000) translate(-8.000000, -14.000000) translate(-6.000000, 6.000000)" fill="" fill-rule="nonzero"><polygon id="Path" points="14 0.59375 13.28125 1.28125 0.78125 13.78125 2.21875 15.21875 14 3.4375 25.78125 15.21875 27.21875 13.78125 14.71875 1.28125"></polygon></g></g></svg>
												</span>
																					</a>
																					<ul class="nav__sub nav-level__1" data-max="5" style="min-height: 220px;">
												<li>
													<span class="nav__back nav__back--all">Categorieën</span>
												</li>
												<li>
													<h5>Spuitbussen</h5>
												</li>
																									<li class="category_item">
														<a href="https://www.lakopmaat.nl/nl/Spuitbussen-Primer">
															<span>Spuitbussen Primer</span>
																													</a>
																											</li>
																									<li class="category_item">
														<a href="https://www.lakopmaat.nl/nl/Spuitbussen-Blanke-Lak">
															<span>Spuitbussen Blanke Lak</span>
																													</a>
																											</li>
																									<li class="category_item">
														<a href="https://www.lakopmaat.nl/nl/Spuitbussen-Technische-Sprays">
															<span>Spuitbussen Technische Sprays</span>
																													</a>
																											</li>
																							</ul>
																			</li>
																	<li class="category_item">
										<a class="nav__parent" href="https://www.lakopmaat.nl/nl/Lakstiften">
											<span>Lakstiften</span>
																					</a>
																			</li>
																	<li class="category_item">
										<a class="nav__parent" href="https://www.lakopmaat.nl/nl/Schuurmiddelen">
											<span>Schuurmiddelen</span>
																					</a>
																			</li>
																	<li class="category_item">
										<a class="nav__parent" href="https://www.lakopmaat.nl/nl/Autoparfum">
											<span>Autoparfum</span>
																					</a>
																			</li>
																	<li class="category_item">
										<a class="nav__parent" href="https://www.lakopmaat.nl/nl/Persoonlijke-Bescherming">
											<span>Persoonlijke Bescherming</span>
																							<span class="sub__arrow">
													<svg viewBox="0 0 16 28" version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" fill=""><g id="cs-icon__collapse-arrow" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd"><g id="cs-icon__collapse-arrow" transform="translate(8.000000, 14.000000) rotate(-270.000000) translate(-8.000000, -14.000000) translate(-6.000000, 6.000000)" fill="" fill-rule="nonzero"><polygon id="Path" points="14 0.59375 13.28125 1.28125 0.78125 13.78125 2.21875 15.21875 14 3.4375 25.78125 15.21875 27.21875 13.78125 14.71875 1.28125"></polygon></g></g></svg>
												</span>
																					</a>
																					<ul class="nav__sub nav-level__1" data-max="5" style="min-height: 220px;">
												<li>
													<span class="nav__back nav__back--all">Categorieën</span>
												</li>
												<li>
													<h5>Persoonlijke Bescherming</h5>
												</li>
																									<li class="category_item">
														<a href="https://www.lakopmaat.nl/nl/Handschoenen">
															<span>Handschoenen</span>
																													</a>
																											</li>
																							</ul>
																			</li>
															</ul>
						</div>
					</div>

				
				<!-- NAVIGATION : PAGES -->

				
											<div class="pages__inline">
							<a href="/nl/">Home</a>
						</div>
											<div class="pages__inline">
							<a href="https://www.lakopmaat.nl/nl/algemene-voorwaarden">Algemene voorwaarden</a>
						</div>
											<div class="pages__inline">
							<a href="https://www.lakopmaat.nl/nl/contact">Contact</a>
						</div>
											<div class="pages__inline">
							<a href="https://www.lakopmaat.nl/nl/Account">Account gegevens</a>
						</div>
											<div class="pages__inline">
							<a href="https://www.lakopmaat.nl/nl/Privacy-Policy">Privacy Policy</a>
						</div>
					
				


			</div>
		</div>
		<div class="container">
			<!-- Zoeken mobiel -->
			<div class="nav-field-container--mobile">
				<i class="fa fa-search icon" onclick="window.location='https://www.lakopmaat.nl/nl/website/index.php?Show=Search&amp;KeyWord=' + encodeURIComponent($('#SearchField-mobile').val());"></i>
				<input id="SearchField-mobile" type="search" class="nav__search--mobile" name="zoeken" placeholder="Waar ben je naar op zoek?" onkeydown="if (event.keyCode == 13) window.location='https://www.lakopmaat.nl/nl/website/index.php?Show=Search&amp;KeyWord=' + encodeURIComponent($('#SearchField-mobile').val());">
							</div>
		</div>
	</div>
<div class="mega__overlay" style="display: none;"></div>
</nav>

<nav class="nav__mobile__slide">
	<div class="nav__mobile__slide__header">
		<h4 class="nav__title">Menu</h4>
		<span class="nav__mobile__slide__close">
            <svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 32 32" version="1.1">
				<g id="surface1">
					<path d="M 7.21875 5.78125 L 5.78125 7.21875 L 14.5625 16 L 5.78125 24.78125 L 7.21875 26.21875 L 16 17.4375 L 24.78125 26.21875 L 26.21875 24.78125 L 17.4375 16 L 26.21875 7.21875 L 24.78125 5.78125 L 16 14.5625 Z "></path>
				</g>
			</svg>
        </span>
	</div>
	<div class="nav__mobile__slide__content">
		<h4 class="nav__title">Categorieën</h4>
		<ul class="nav__mobile" data-max="5">
							<li>
					<a class="nav__parent" href="https://www.lakopmaat.nl/nl/Spuitbussen">
						<span>Spuitbussen</span>
													<span class="sub__arrow">
                <i class="fa fa-angle-down"></i>
              </span>
							</a><ul class="nav__mobile nav__sub nav-level__1" data-max="5"><a class="nav__parent" href="https://www.lakopmaat.nl/nl/Spuitbussen">
																	</a><li><a class="nav__parent" href="https://www.lakopmaat.nl/nl/Spuitbussen">
										</a><a href="https://www.lakopmaat.nl/nl/Spuitbussen-Primer">
											<span>Spuitbussen Primer</span>
																					</a>
									</li>
																	<li>
										<a href="https://www.lakopmaat.nl/nl/Spuitbussen-Blanke-Lak">
											<span>Spuitbussen Blanke Lak</span>
																					</a>
									</li>
																	<li>
										<a href="https://www.lakopmaat.nl/nl/Spuitbussen-Technische-Sprays">
											<span>Spuitbussen Technische Sprays</span>
																					</a>
									</li>
															</ul>
											
				</li>
							<li>
					<a class="nav__parent" href="https://www.lakopmaat.nl/nl/Lakstiften">
						<span>Lakstiften</span>
											</a>
				</li>
							<li>
					<a class="nav__parent" href="https://www.lakopmaat.nl/nl/Schuurmiddelen">
						<span>Schuurmiddelen</span>
											</a>
				</li>
							<li>
					<a class="nav__parent" href="https://www.lakopmaat.nl/nl/Autoparfum">
						<span>Autoparfum</span>
											</a>
				</li>
							<li>
					<a class="nav__parent" href="https://www.lakopmaat.nl/nl/Persoonlijke-Bescherming">
						<span>Persoonlijke Bescherming</span>
													<span class="sub__arrow">
                <i class="fa fa-angle-down"></i>
              </span>
							</a><ul class="nav__mobile nav__sub nav-level__1" data-max="5"><a class="nav__parent" href="https://www.lakopmaat.nl/nl/Persoonlijke-Bescherming">
																	</a><li><a class="nav__parent" href="https://www.lakopmaat.nl/nl/Persoonlijke-Bescherming">
										</a><a href="https://www.lakopmaat.nl/nl/Handschoenen">
											<span>Handschoenen</span>
																					</a>
									</li>
															</ul>
											
				</li>
					</ul>
		<h4 class="nav__title">Pagina's</h4>
		<ul class="nav__mobile">
							<li>
					<a href="/nl/">
						<span>Home</span>
					</a>
				</li>
							<li>
					<a href="https://www.lakopmaat.nl/nl/algemene-voorwaarden">
						<span>Algemene voorwaarden</span>
					</a>
				</li>
							<li>
					<a href="https://www.lakopmaat.nl/nl/contact">
						<span>Contact</span>
					</a>
				</li>
							<li>
					<a href="https://www.lakopmaat.nl/nl/Account">
						<span>Account gegevens</span>
					</a>
				</li>
							<li>
					<a href="https://www.lakopmaat.nl/nl/Privacy-Policy">
						<span>Privacy Policy</span>
					</a>
				</li>
					</ul>
							<h4 class="nav__title">Instellingen</h4>
				<ul class="nav__mobile">
			<!-- Account mobiel -->
							<div class="account--mobile">
					<li>
						<span class="nav__icon--mobile">
						   <svg width="24px" height="24px" viewBox="0 0 24 24" version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
						  <title>Mijn account</title>
						  <g id="icons/icon-person" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">
							<g id="icon-person" stroke="#132A32" stroke-width="2">
							  <g id="person" transform="translate(6.000000, 4.800000)">
								<path d="M0,12.8 C0,10.4 3.2,10.4 4.8,8.8 C5.6,8 3.2,8 3.2,4 C3.2,1.3336 4.2664,0 6.4,0 C8.5336,0 9.6,1.3336 9.6,4 C9.6,8 7.2,8 8,8.8 C9.6,10.4 12.8,10.4 12.8,12.8" id="Path"></path>
							  </g>
							</g>
						  </g>
						  </svg>
						</span>
						<span>Account
							<span class="sub__arrow">
								<i class="fa fa-angle-down"></i>
							</span>
						</span>
					</li>
					<ul>
													<li><a href="https://www.lakopmaat.nl/nl/website/index.php?Show=WebShopUserLogin">Login</a></li>
											</ul>
				</div>
				<!-- Verlanglijstjes mobiel -->
								<li>
					<a href="/nl/website/index.php?Show=CustomerWishlistLogin">
					  <span class="nav__icon--mobile">
						<svg width="24px" height="24px" viewBox="0 0 24 24" version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
						  <title>Verlanglijstje</title>
						  <g id="icons/icon-favourite" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">
							<g id="icon-favourite" stroke="#132A32" stroke-width="2">
							  <g id="favourite" transform="translate(5.000000, 6.000000)">
								<path d="M6.66666667,12 L5.7,11.1367847 C2.26666667,8.0828338 0,6.06866487 0,3.59673025 C0,1.58256131 1.61333333,0 3.66666667,0 C4.82666667,0 5.94,0.529700273 6.66666667,1.36675749 C7.39333333,0.529700273 8.50666667,0 9.66666667,0 C11.72,0 13.3333333,1.58256131 13.3333333,3.59673025 C13.3333333,6.06866487 11.0666667,8.0828338 7.63333333,11.1433243 L6.66666667,12 Z" id="Path"></path>
							  </g>
							</g>
						  </g>
						</svg>
					  </span>
						<span>Verlanglijstje</span>
					</a>
				</li>
										<!-- Taalswitch mobiel -->
					</ul>
	</div>
</nav>


			<header>
			<div class="container">
				<div class="header__blocks">
					<div class="header__block-static header__block-full" style="display: none;">
													<div class="header__img1">
								<img src="https://www.lakopmaat.nl/Files/10/399000/399149//Oliver/Media/1650x800/food.png" alt="food.png" width="825" height="400">
							</div>
											</div>
					<div class="header__block-left header__block-full slick-initialized slick-slider" data-type="SLIDER_DELIVERY" style="visibility: visible; opacity: 1;">
													<div class="slick-list"><div class="slick-track" style="opacity: 1; width: 940px;"><div class="slick-slide slick-current slick-active" data-slick-index="0" aria-hidden="false" style="width: 940px; position: relative; left: 0px; top: 0px; z-index: 999; opacity: 1;" tabindex="0">
								<div class="header__img1">
									<img src="https://www.lakopmaat.nl/Files/10/399000/399149//Oliver/Media/1650x800/food.png" alt="food.png" width="16" height="9">
								</div>
								<div class="header__img-text1">
									<h2 class="header__img-title1 text--white">Dit is een titel</h2>
									<p class="header__img-body1 text--white">Dit is een subtitel</p>
																			<a href="/contact" tabindex="0">
											<button class="header__img-button1 cta__button cta__primary" tabindex="0">
												<span class="text--small text--strong">Knop tekst</span>
											</button>
										</a>
																	</div>
							</div></div></div>
																							</div>

											
					
									</div>
			</div>
		</header>
	
	<!-- Logo's certificeringen -->
	<div>
			</div>

<main>
	<div class="container" id="page-content">
        
        				
		<!-- Modulaire Pagina -->
<script type="text/javascript">
    //<![CDATA[
    /* CONFIG */
    var xOffset = 30;
    var yOffset = 10;
    // these 2 variable determine popups distance from the cursor
    // you might want to adjust to get the right result
    /* END CONFIG */

    function GetPreviewPosition(e) {
        var iViewportWidth = $(window).width();
        var iViewportCenter = (iViewportWidth / 2);

        var oPosition = new Object();
        oPosition.Y = (e.pageY-yOffset);
        if(e.clientX >= iViewportCenter && ($('#preview').length > 0)) {
            // rechterkant
            var iPreviewWidth = $('#preview').outerWidth();
            oPosition.X = ((e.pageX-iPreviewWidth)-xOffset);
        } else {
            // linkerkant
            oPosition.X = (e.pageX + xOffset);
        }
        return oPosition;
    }

    this.imagePreview = function(){
        $("a.preview").hover(function(e) {
            this.t = this.title;
            var c = '';

            $("body").append("<p id='preview'><img src='"+ this.t +"' alt='Image preview' />"+ c +"</p>");

            var oPosition = GetPreviewPosition(e);
            $("#preview")
                    .css("top", oPosition.Y + "px")
                    .css("left", oPosition.X + "px")
                    .fadeIn("fast");
        }, function() {
            $("#preview").remove();
        });

		$("a.preview").on("mousemove", function (e) {
            var oPosition = GetPreviewPosition(e);
            $("#preview")
                    .css("top", oPosition.Y + "px")
                    .css("left", oPosition.X + "px");
        });
    };


    // starting the script on page load
    $(document).ready(function(){
        imagePreview();
    });
    <!--  Nodig voor Safari om de pagina goed te vernieuwen -->
    
        window.onunload = function(){};
    
    //]]>
</script>

<script type="text/javascript">
	function attributeSelectChange() {
		$(".loader2").show();
		$('.ui-dialog-buttonset .ProductOrderButton').attr('disabled','disabled').append("<div class='loader2'><div class='center'><i class='fa fa-spinner fa-pulse' aria-hidden='true'></i></div></div>");



		xajax_UpdateAttributeFieldsFloatingBasket(xajax.getFormValues('AttributeBasketForm'), '', '', $('#ProductAmount').val());
	}

	function processOrder(){
		LockOrderButtons();
		xajax_AddProductToCart(xajax.getFormValues('Product'));
	}


	function getContextSelector(contextSelector) {
		if(contextSelector === undefined) {
			return $(document);
		} else {
			return $(contextSelector);
		}
	}


    function updatePriceDetail() {
    	// Zoals vele plekken een lege placeholder. Deze functie wordt o.a. van een categorie weergave met floatingbasket aangeroepen als er attributen geselecteerd moeten worden.
		// Zonder deze functie krijg je een JS error
    }
</script>



<script>
    function InitAttributeBasketDialog() {
        $("#AttributeBasketDialog").dialog({
            autoOpen: false,
            width: 600,
            bgiframe: true,
            modal: true,
            resizable: false,
            closeOnEscape: false,
            dialogClass: 'GenericDialogStyling product_attribute_dialog',
            title: "Attributen",
            buttons: [
                {
                    class: "btn-default",
                    html: "Annuleren",
                    click: function () {
                        $(this).dialog('close');
                    }
                }, {
                    class: "ProductOrderButton btn-primary",
                    html: "Bestellen",
                    click: function () {
                        submitAttributeBasketForm();
                    }
                }
            ],
            open: function (event, ui) {

            }
        });
    }


    function submitAttributeBasketForm() {

        let matchRequirements = true;
        $('#AttributeBasketForm select').each(function () {
            if ($(this).data('required') === true && parseInt($(this).val()) === 0) {
                matchRequirements = false;
            }
        });

        $('#AttributeBasketForm input').each(function () {
            if ($(this).data('required') === true && $.trim($(this).val()) === '') {
                matchRequirements = false;
            }
        });

        if (matchRequirements) {
            $("#AttributeBasketDialog").dialog('close');

			if ($('#AttributeBasketForm input[name="Action"]').val() === 'QuotationPage') {
				xajax_AddProductAttributes(xajax.getFormValues('AttributeBasketForm'));
			} else {
				xajax_AddProductToCart(xajax.getFormValues('AttributeBasketForm'));
			}
        } else {
            $('#AttributeDialogError').show();
        }
    }


</script>




<script>
    function InitAttributeCompoundDialog() {
		$("#AttributeCompoundDialog").dialog({
			autoOpen: false,
			width: 600,
			bgiframe: true,
			modal: true,
			resizable: false,
			closeOnEscape: false,
			dialogClass: 'GenericDialogStyling product_attribute_dialog',
			title: "Attributen",
			buttons: [
				{
					class: "btn-default",
					html: "Annuleren",
					click: function () {
						$(this).dialog('close');
					}
				}, {
					class: "ProductOrderButton btn-primary",
					html: "Toepassen",
					click: function () {
						submitAttributeForm();
					}
				}
			],
		});
	}

    function submitAttributeForm() {
		    } 


</script>





<script>
    function InitAttributeProductBundleDialog() {
        $('#AttributeProductBundleDialog').dialog({
            autoOpen: false,
            width: 600,
            height: 560,
            bgiframe: true,
            resizable: false,
            closeOnEscape: false,
            dialogClass: 'GenericDialogStyling product_bundle_attribute_dialog',
            title: "Attributen",
            buttons: [
                {
                    class: "btn-default",
                    html: "Annuleren",
                    click: function () {
                        $(this).dialog('close');
                    }
                }, {
                    class: "ProductOrderButton btn-primary",
                    html: "Bestellen",
                    click: function () {
                        SubmitAttributeProductBundleDialog();
                    }
                }
            ]
        });
    }

    let bAttributeProductBundleDialogSent = false;

    function SubmitAttributeProductBundleDialog() {

        if (bAttributeProductBundleDialogSent) {
            return;
        }

        bAttributeProductBundleDialogSent = true;
        $('#frmAttribute').submit();
    }

</script>



<script>
    function InitQuotationDialog() {
        $('#QuotationDialog').dialog({
            autoOpen: false,
            width: 550,
            modal: true,
            resizable: false,
            dialogClass: 'GenericDialogStyling quotation_dialog',
            buttons: {
                'Verder winkelen': function () {
                    $(this).dialog('close');
                },
                'Naar offerteaanvraag': function () {
                    location.href = 'https://www.lakopmaat.nl/nl/website/index.php?Show=Quotation';
                }
            }
        });
    }

    function OpenQuotationDialog() {
        $('#QuotationDialog').dialog('open');
    }

    // Wordt vanuit xajax gecalled.
    function redirectQuotation() {
                location.href = 'https://www.lakopmaat.nl/nl/website/index.php?Show=Quotation';
            }
</script>



<script>
	function InitWebshopBasketDialog() {
        $("#WebshopBasketDialog").dialog({
            autoOpen: false,
            position: {
                my: "center top",
                at: "center top+50"
            },
            width: 600,
            bgiframe: true,
            modal: true,
            resizable: false,
            closeOnEscape: false,
            dialogClass: 'GenericDialogStyling webshop_basket_dialog',
            title: "Winkelwagen",
            buttons: [
                {
                    class: "btn-default",
                    html: "Verder winkelen",
                    click: function () { $(this).dialog('close'); }
                }, {
                    class: "ProductOrderButton btn-primary",
                    html: "Ga naar de winkelwagen",
                    click: function () { window.location = '/nl/website/index.php?Show=WebShopBasket'; }
                }],
            open: function (event, ui) {
                // Bepaal de hoogte, zorg dat je bovenaan (bij de informatie van het toegevoegde product) begint.
                setTimeout(function () {
                    $(this).height($(this).height() + 25);
                }, 0); // Force defer execution with a timeout of 0 to the next event loop cycle, so the dialog is fully rendered before this runs.
                $(this).parent().animate({
                    scrollTop: 0
                });
            }
        });
    }

</script>

<script>
    $(function () {
        InitDialogs();
    });

    function InitDialogs() {
        InitAttributeBasketDialog();
		InitAttributeCompoundDialog();
        InitAttributeProductBundleDialog();
        InitQuotationDialog();
        InitWebshopBasketDialog();

    }
</script>



<script type="text/javascript">
    //<![CDATA[
	/** wordt gebruik in NewHomePage.sub.tpl **/
	let width = $(window).width();
    $(function() {
        $('[data-type="staffel"]').change(function() {
            var iNewStaffelPrice = $(this).find(":selected").attr('data-staffelprice');
            var iUnitNumber = $(this).val();

            var iProductId = $(this).attr('data-productid');
            var ePriceElement = $('[data-type="price"][data-productid="' + iProductId + '"]');
            var eUnitElement = $('[data-type="number"][data-productid="' + iProductId + '"]');

            var hNewPrice = '<div class="text-left pull-left">&euro;</div>' + iNewStaffelPrice;
            ePriceElement.find('.Price').html(hNewPrice);
            eUnitElement.html(iUnitNumber);
        });
    });

	let rma_requestDialog = null;

	function OpenRmaRequestDialog() {
		if (rma_requestDialog === null) {
			rma_requestDialog = $('#RmaRequestDialog').CleanPopup({
				title: 'Producten retourneren',
				content: $('#RmaRequestDialogHtml').html(),
				dialogClass: 'RMARequestDialog',
				width: 800,
				height: 570,
				buttons: {
					ok: {
						text: 'Verzenden',
						click: function (event) {
							// Error message resetten.
							$("#rmaDialogErrorMessage").addClass("hidden");
							xajax_CreateRmaRequest(xajax.getFormValues('RmaRequest'));
						}
					},
					close: {
						text: 'Annuleren',
						click: function (event) {
							closeRmaDialog();
						}
					}
				},
			});
			rma_requestDialog.open();
		} else {
			rma_requestDialog.open();
		}
	}

	function closeRmaDialog() {
		rma_requestDialog.close()
	}
	$(document).ready(function () {
        xajax_GetModularElements(8524112, 1, 0, 0, 1);
    });
    //]]>
</script>


<div class="pageElementContainer" id="pageElementContainer">
                
        
        
	    
	<div class="PageElement PageElement-categories" id="ModularPageElement_17014514">
        
						
			            				                            
                        
            

	<h1 class="Modulair">
		Ons assortiment voor...
	</h1>





        
        
        
                                                      <div class="subcats subcats__list">
                <div class="subcat subcat__two">
        <a href="https://www.lakopmaat.nl/nl/Spuitbussen" class="subcat__button">
          <p class="subcat__title text--small text--strong">Spuitbussen</p>
        </a>
      </div>
                <div class="subcat subcat__two">
        <a href="https://www.lakopmaat.nl/nl/Lakstiften" class="subcat__button">
          <p class="subcat__title text--small text--strong">Lakstiften</p>
        </a>
      </div>
                <div class="subcat subcat__two">
        <a href="https://www.lakopmaat.nl/nl/Schuurmiddelen" class="subcat__button">
          <p class="subcat__title text--small text--strong">Schuurmiddelen</p>
        </a>
      </div>
                <div class="subcat subcat__two">
        <a href="https://www.lakopmaat.nl/nl/Spuitbussen-Blanke-Lak" class="subcat__button">
          <p class="subcat__title text--small text--strong">Spuitbussen Blanke Lak</p>
        </a>
      </div>
      </div>
                    
                                
                                                                                        	</div>
                                  <div class="PageElement PageElement-text" id="ModularPageElement_17022137">                                                                                                                   <!-- Tekst Item --> <div class="container-content page">            <div class="content-page-text">             <style>  /* CONTAINER (normale page width) */  .lom-split{ max-width:1200px; margin:60px auto; font-family:inherit; position:relative; }  /* GRID 45 / 55 */  .lom-split-grid{ display:grid; grid-template-columns:45% 55%; align-items:center; position:relative; min-height:560px; }  /* TEKST */  .lom-text{ background:#ffffff; padding:90px 80px; }  .lom-text h2{ font-size:16px; font-weight:700; margin-bottom:14px; }  .lom-text p{ font-size:14px; line-height:1.6; margin-bottom:18px; }  .lom-list div{ font-size:14px; margin-bottom:6px; }  /* FOTO */  .lom-image{ height:560px; overflow:hidden; }  .lom-image img{ width:100%; height:100%; object-fit:cover; display:block; }  /* PRODUCTKAART */  .lom-card{ position:absolute; left:50%; top:50%; transform:translate(-50%,-50%); width:260px; background:white; box-shadow:0 25px 50px rgba(0,0,0,0.18); padding:24px; text-align:center; z-index:5; }  .lom-card img{ width:90px; margin-bottom:12px; }  .lom-card-title{ font-size:14px; margin-bottom:10px; }  .lom-card ul{ text-align:left; font-size:14px; list-style:none; padding:0; margin:10px 0; }  .lom-card ul li{ margin-bottom:6px; }  .lom-btn{ display:block; background:black; color:white; padding:12px; text-decoration:none; font-size:14px; font-weight:700; margin-top:14px; }  /* MOBILE */  @media (max-width:900px){  .lom-split-grid{ grid-template-columns:1fr; min-height:auto; }  .lom-text{ padding:40px 20px; }  .lom-image{ height:320px; }  .lom-card{ position:relative; left:auto; top:auto; transform:none; margin:-60px auto 30px auto; }  }  </style>   <section class="lom-split">  <div class="lom-split-grid">  <!-- TEKST -->  <div class="lom-text">  <h2>Bumper bijspuiten met spuitbus autolak</h2>  <p> Kies eenvoudig de kleurcode van je auto en wij mengen de autolak exact op kleur. Ideaal voor krassen, steenslag en bumperreparaties. </p>  <div class="lom-list"> <div><b>✓ Exacte kleurmatch</b></div> <div><b>✓ Professionele kwaliteit</b></div> <div><b>✓ Snelle levering</b></div> </div>  </div>   <!-- FOTO -->  <div class="lom-image">  <img src="https://images.unsplash.com/photo-1552519507-da3b142c6e3d?auto=format&amp;fit=crop&amp;w=2000&amp;q=80">  </div>  </div>   <!-- PRODUCTKAART -->  <div class="lom-card">  <img src="https://images.unsplash.com/photo-1615486364527-3a3b9b6c11b9?auto=format&amp;fit=crop&amp;w=400&amp;q=80">  <div class="lom-card-title"> <b>Spuitbus Autolak</b><br> Op kleurcode gemengd </div>  <ul> <li>+ Hoge dekking</li> <li>+ Strakke afwerking</li> <li>+ Professionele kwaliteit</li> </ul>  <a class="lom-btn" href="/nl/Spuitbussen-Primer"> Bekijk product </a>  </div>  </section>   </div>          </div> <div class="clearfix"></div>                                                                                                                                    </div>                                   <div class="PageElement PageElement-new-products" id="ModularPageElement_17014511">                                                                         <h2 class="Modulair">   Een selectie van onze producten  </h2>                                                                                                                                                 <form id="form-category" method="post" autocomplete="off">  <div style="display: flex;">             <div class="cs-category ">    <div class="page__title">  </div>                <div class="page__topdescription">     </div>    <div class="page__subcategories">     </div>                 <div class="filter_bar--inactive"></div>       <div class="page__small-pagination">     </div>    <div class="page__products">       <div class="cs-products cs-products--block block--two">                 <div class="cs-product">                            <a class="cs-product__image" href="https://www.lakopmaat.nl/nl/Finixa-Spray-anti-steenslag-400-ml">        <picture class="cs-product__picture">         <source type="image/webp" media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359098101.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359098101.png.webp">         <source type="image/webp" media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359098101.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359098101.png.webp">         <source type="image/webp" media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359098101.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359098101.png.webp">         <source type="image/webp" media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359098101.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359098101.png.webp">         <source type="image/webp" media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359098101.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359098101.png.webp">         <source type="image/webp" media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359098101.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359098101.png.webp">         <source type="image/webp" media="(min-width: 1281px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359098101.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359098101.png.webp">          <source media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359098101.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359098101.png">         <source media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359098101.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359098101.png">         <source media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359098101.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359098101.png">         <source media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359098101.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359098101.png">         <source media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359098101.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359098101.png">         <source media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359098101.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359098101.png">         <img class="cs-product__img lazyloaded" data-src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359098101.png" alt="Finixa Spray anti-steenslag - 400 ml" title="Finixa Spray anti-steenslag - 400 ml" src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359098101.png">        </picture>       </a>                           <a class="cs-product__title" href="https://www.lakopmaat.nl/nl/Finixa-Spray-anti-steenslag-400-ml">Finixa Spray anti-steenslag - 400 ml</a>       <div class="cs-product__labels">                          <div class="label__new"><span>Nieuw!</span></div>                              </div>       <div class="cs-product__data-below">               <div class="cs-product__short">              </div>                <div class="cs-product__prices">                           <div class="cs-product__price">                      <span class="cs-product__price-value">€&nbsp;10,99</span>                              </div>                           <p class="text--small text--light">Prijs per stuk</p>                </div>                            <p class="product-stock text--small text--green">         Op voorraad        </p>                         </div>      <div class="cs-product__action">              <div class="cs-product__wishlist">                  <div class="cs-button--wishlist wishlist-button">           <svg width="24px" height="24px" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 24 24" version="1.1" fill="">            <title>Op verlanglijst</title>            <g id="icons/icon-favourite" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">             <g id="icon-favourite" stroke="#132A32" stroke-width="2">              <g id="favourite" transform="translate(5.000000, 6.000000)">               <path d="M6.66666667,12 L5.7,11.1367847 C2.26666667,8.0828338 0,6.06866487 0,3.59673025 C0,1.58256131 1.61333333,0 3.66666667,0 C4.82666667,0 5.94,0.529700273 6.66666667,1.36675749 C7.39333333,0.529700273 8.50666667,0 9.66666667,0 C11.72,0 13.3333333,1.58256131 13.3333333,3.59673025 C13.3333333,6.06866487 11.0666667,8.0828338 7.63333333,11.1433243 L6.66666667,12 Z" id="Path"></path>              </g>             </g>            </g>           </svg>          </div>                 <div class="wishlist__popup wishlist-dropdown" style="display: none;">          <div class="wishlist-dropdown-items">                      <div class="wishlist-dropdown-item " data-wishlist-id="" data-product-id="900676778">             Je dient eerst in te loggen            </div>                    </div>          <div class="wishlist-dropdown-new hook__page-wishlist__login" data-product-id="900676778">           <i class="fa fa-plus icon-s"></i>           <span>Nieuw</span>          </div>         </div>        </div>                                       <div class="product__quantity">                                          <div class="stepper stepper--minus minus disabled">           <i class="material-icons">remove</i>          </div>          <input type="number" class="product__quantity-input" data-decimals="0" min="1" value="1">          <div class="stepper stepper--plus plus">           <i class="material-icons">add</i>          </div>                                        </div>                                                         <div class="cs-button cs-button--primary hook_AddProductToCart" data-product-id="900676778" data-quantity="1">         <svg width="24px" height="24px" viewBox="0 0 24 24" title=" Bestellen" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" fill="">          <title>icons/icon-basket</title>          <g id="icons/icon-basket" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">           <g id="icon-basket" stroke="#132A32" stroke-width="2">            <g id="basket" transform="translate(6.000000, 6.000000)">             <polyline id="Path" points="8 0 12.8 4.8 11.7024 12 1.0976 12 0 4.8 4.8 0"></polyline>             <line x1="0" y1="4.8" x2="12.8" y2="4.8" id="Path"></line>            </g>           </g>          </g>         </svg>        </div>                              </div>      </div>                 <div class="cs-product">                            <a class="cs-product__image" href="https://www.lakopmaat.nl/nl/Spuitbus-Sillicone-ontvetter">        <picture class="cs-product__picture">         <source type="image/webp" media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359096736.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359096736.png.webp">         <source type="image/webp" media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359096736.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359096736.png.webp">         <source type="image/webp" media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359096736.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359096736.png.webp">         <source type="image/webp" media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359096736.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359096736.png.webp">         <source type="image/webp" media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359096736.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359096736.png.webp">         <source type="image/webp" media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359096736.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359096736.png.webp">         <source type="image/webp" media="(min-width: 1281px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359096736.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359096736.png.webp">          <source media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359096736.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359096736.png">         <source media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359096736.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359096736.png">         <source media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359096736.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359096736.png">         <source media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359096736.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359096736.png">         <source media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359096736.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359096736.png">         <source media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359096736.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359096736.png">         <img class="cs-product__img lazyloaded" data-src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359096736.png" alt="Spuitbus Sillicone ontvetter" title="Spuitbus Sillicone ontvetter" src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359096736.png">        </picture>       </a>                           <a class="cs-product__title" href="https://www.lakopmaat.nl/nl/Spuitbus-Sillicone-ontvetter">Spuitbus Sillicone ontvetter</a>       <div class="cs-product__labels">                          <div class="label__new"><span>Nieuw!</span></div>                              </div>       <div class="cs-product__data-below">               <div class="cs-product__short">              </div>                <div class="cs-product__prices">                           <div class="cs-product__price">                      <span class="cs-product__price-value">€&nbsp;9,99</span>                              </div>                           <p class="text--small text--light">Prijs per stuk</p>                </div>                            <p class="product-stock text--small text--green">         Op voorraad        </p>                         </div>      <div class="cs-product__action">              <div class="cs-product__wishlist">                  <div class="cs-button--wishlist wishlist-button">           <svg width="24px" height="24px" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 24 24" version="1.1" fill="">            <title>Op verlanglijst</title>            <g id="icons/icon-favourite" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">             <g id="icon-favourite" stroke="#132A32" stroke-width="2">              <g id="favourite" transform="translate(5.000000, 6.000000)">               <path d="M6.66666667,12 L5.7,11.1367847 C2.26666667,8.0828338 0,6.06866487 0,3.59673025 C0,1.58256131 1.61333333,0 3.66666667,0 C4.82666667,0 5.94,0.529700273 6.66666667,1.36675749 C7.39333333,0.529700273 8.50666667,0 9.66666667,0 C11.72,0 13.3333333,1.58256131 13.3333333,3.59673025 C13.3333333,6.06866487 11.0666667,8.0828338 7.63333333,11.1433243 L6.66666667,12 Z" id="Path"></path>              </g>             </g>            </g>           </svg>          </div>                 <div class="wishlist__popup wishlist-dropdown" style="display: none;">          <div class="wishlist-dropdown-items">                      <div class="wishlist-dropdown-item " data-wishlist-id="" data-product-id="900676517">             Je dient eerst in te loggen            </div>                    </div>          <div class="wishlist-dropdown-new hook__page-wishlist__login" data-product-id="900676517">           <i class="fa fa-plus icon-s"></i>           <span>Nieuw</span>          </div>         </div>        </div>                                       <div class="product__quantity">                                          <div class="stepper stepper--minus minus disabled">           <i class="material-icons">remove</i>          </div>          <input type="number" class="product__quantity-input" data-decimals="0" min="1" value="1">          <div class="stepper stepper--plus plus">           <i class="material-icons">add</i>          </div>                                        </div>                                                         <div class="cs-button cs-button--primary hook_AddProductToCart" data-product-id="900676517" data-quantity="1">         <svg width="24px" height="24px" viewBox="0 0 24 24" title=" Bestellen" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" fill="">          <title>icons/icon-basket</title>          <g id="icons/icon-basket" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">           <g id="icon-basket" stroke="#132A32" stroke-width="2">            <g id="basket" transform="translate(6.000000, 6.000000)">             <polyline id="Path" points="8 0 12.8 4.8 11.7024 12 1.0976 12 0 4.8 4.8 0"></polyline>             <line x1="0" y1="4.8" x2="12.8" y2="4.8" id="Path"></line>            </g>           </g>          </g>         </svg>        </div>                              </div>      </div>                 <div class="cs-product">                            <a class="cs-product__image" href="https://www.lakopmaat.nl/nl/CS-1K-Hoog-vullende-primer-zwart">        <picture class="cs-product__picture">         <source type="image/webp" media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359091720.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359091720.png.webp">         <source type="image/webp" media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359091720.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359091720.png.webp">         <source type="image/webp" media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359091720.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359091720.png.webp">         <source type="image/webp" media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359091720.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359091720.png.webp">         <source type="image/webp" media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359091720.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359091720.png.webp">         <source type="image/webp" media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359091720.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359091720.png.webp">         <source type="image/webp" media="(min-width: 1281px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359091720.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359091720.png.webp">          <source media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359091720.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359091720.png">         <source media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359091720.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359091720.png">         <source media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359091720.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359091720.png">         <source media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359091720.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359091720.png">         <source media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359091720.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359091720.png">         <source media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359091720.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359091720.png">         <img class="cs-product__img lazyloaded" data-src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359091720.png" alt="CS 1K Hoog vullende primer - Zwart" title="CS 1K Hoog vullende primer - Zwart" src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359091720.png">        </picture>       </a>                           <a class="cs-product__title" href="https://www.lakopmaat.nl/nl/CS-1K-Hoog-vullende-primer-zwart">CS 1K Hoog vullende primer - Zwart</a>       <div class="cs-product__labels">                          <div class="label__new"><span>Nieuw!</span></div>                              </div>       <div class="cs-product__data-below">               <div class="cs-product__short">                De Carsystem 1K Easy Filler is een vuller uit de spuitbus met zeer hoge vulkracht voor spotreparaties en deellakwerk.              </div>                <div class="cs-product__prices">                           <div class="cs-product__price">                      <span class="cs-product__price-value">€&nbsp;21,49</span>                              </div>                           <p class="text--small text--light">Prijs per stuk</p>                </div>                            <p class="product-stock text--small text--green">         Op voorraad        </p>                         </div>      <div class="cs-product__action">              <div class="cs-product__wishlist">                  <div class="cs-button--wishlist wishlist-button">           <svg width="24px" height="24px" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 24 24" version="1.1" fill="">            <title>Op verlanglijst</title>            <g id="icons/icon-favourite" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">             <g id="icon-favourite" stroke="#132A32" stroke-width="2">              <g id="favourite" transform="translate(5.000000, 6.000000)">               <path d="M6.66666667,12 L5.7,11.1367847 C2.26666667,8.0828338 0,6.06866487 0,3.59673025 C0,1.58256131 1.61333333,0 3.66666667,0 C4.82666667,0 5.94,0.529700273 6.66666667,1.36675749 C7.39333333,0.529700273 8.50666667,0 9.66666667,0 C11.72,0 13.3333333,1.58256131 13.3333333,3.59673025 C13.3333333,6.06866487 11.0666667,8.0828338 7.63333333,11.1433243 L6.66666667,12 Z" id="Path"></path>              </g>             </g>            </g>           </svg>          </div>                 <div class="wishlist__popup wishlist-dropdown" style="display: none;">          <div class="wishlist-dropdown-items">                      <div class="wishlist-dropdown-item " data-wishlist-id="" data-product-id="900674681">             Je dient eerst in te loggen            </div>                    </div>          <div class="wishlist-dropdown-new hook__page-wishlist__login" data-product-id="900674681">           <i class="fa fa-plus icon-s"></i>           <span>Nieuw</span>          </div>         </div>        </div>                                       <div class="product__quantity">                                          <div class="stepper stepper--minus minus disabled">           <i class="material-icons">remove</i>          </div>          <input type="number" class="product__quantity-input" data-decimals="0" min="1" value="1">          <div class="stepper stepper--plus plus">           <i class="material-icons">add</i>          </div>                                        </div>                                                         <div class="cs-button cs-button--primary hook_AddProductToCart" data-product-id="900674681" data-quantity="1">         <svg width="24px" height="24px" viewBox="0 0 24 24" title=" Bestellen" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" fill="">          <title>icons/icon-basket</title>          <g id="icons/icon-basket" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">           <g id="icon-basket" stroke="#132A32" stroke-width="2">            <g id="basket" transform="translate(6.000000, 6.000000)">             <polyline id="Path" points="8 0 12.8 4.8 11.7024 12 1.0976 12 0 4.8 4.8 0"></polyline>             <line x1="0" y1="4.8" x2="12.8" y2="4.8" id="Path"></line>            </g>           </g>          </g>         </svg>        </div>                              </div>      </div>                 <div class="cs-product">                            <a class="cs-product__image" href="https://www.lakopmaat.nl/nl/CS-1K-Hoog-vullende-primer-wit">        <picture class="cs-product__picture">         <source type="image/webp" media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359091705.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359091705.png.webp">         <source type="image/webp" media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359091705.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359091705.png.webp">         <source type="image/webp" media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359091705.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359091705.png.webp">         <source type="image/webp" media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359091705.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359091705.png.webp">         <source type="image/webp" media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359091705.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359091705.png.webp">         <source type="image/webp" media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359091705.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359091705.png.webp">         <source type="image/webp" media="(min-width: 1281px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359091705.png.webp" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359091705.png.webp">          <source media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359091705.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359091705.png">         <source media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359091705.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359091705.png">         <source media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359091705.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359091705.png">         <source media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359091705.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359091705.png">         <source media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359091705.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359091705.png">         <source media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359091705.png" srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359091705.png">         <img class="cs-product__img lazyloaded" data-src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359091705.png" alt="CS 1K Hoog vullende primer - Wit" title="CS 1K Hoog vullende primer - Wit" src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359091705.png">        </picture>       </a>                           <a class="cs-product__title" href="https://www.lakopmaat.nl/nl/CS-1K-Hoog-vullende-primer-wit">CS 1K Hoog vullende primer - Wit</a>       <div class="cs-product__labels">                          <div class="label__new"><span>Nieuw!</span></div>                              </div>       <div class="cs-product__data-below">               <div class="cs-product__short">                De Carsystem 1K Easy Filler is een vuller uit de spuitbus met zeer hoge vulkracht voor spotreparaties en deellakwerk.              </div>                <div class="cs-product__prices">                           <div class="cs-product__price">                      <span class="cs-product__price-value">€&nbsp;21,49</span>                              </div>                           <p class="text--small text--light">Prijs per stuk</p>                </div>                            <p class="product-stock text--small text--green">         Op voorraad        </p>                         </div>      <div class="cs-product__action">              <div class="cs-product__wishlist">                  <div class="cs-button--wishlist wishlist-button">           <svg width="24px" height="24px" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 24 24" version="1.1" fill="">            <title>Op verlanglijst</title>            <g id="icons/icon-favourite" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">             <g id="icon-favourite" stroke="#132A32" stroke-width="2">              <g id="favourite" transform="translate(5.000000, 6.000000)">               <path d="M6.66666667,12 L5.7,11.1367847 C2.26666667,8.0828338 0,6.06866487 0,3.59673025 C0,1.58256131 1.61333333,0 3.66666667,0 C4.82666667,0 5.94,0.529700273 6.66666667,1.36675749 C7.39333333,0.529700273 8.50666667,0 9.66666667,0 C11.72,0 13.3333333,1.58256131 13.3333333,3.59673025 C13.3333333,6.06866487 11.0666667,8.0828338 7.63333333,11.1433243 L6.66666667,12 Z" id="Path"></path>              </g>             </g>            </g>           </svg>          </div>                 <div class="wishlist__popup wishlist-dropdown" style="display: none;">          <div class="wishlist-dropdown-items">                      <div class="wishlist-dropdown-item " data-wishlist-id="" data-product-id="900674678">             Je dient eerst in te loggen            </div>                    </div>          <div class="wishlist-dropdown-new hook__page-wishlist__login" data-product-id="900674678">           <i class="fa fa-plus icon-s"></i>           <span>Nieuw</span>          </div>         </div>        </div>                                       <div class="product__quantity">                                          <div class="stepper stepper--minus minus disabled">           <i class="material-icons">remove</i>          </div>          <input type="number" class="product__quantity-input" data-decimals="0" min="1" value="1">          <div class="stepper stepper--plus plus">           <i class="material-icons">add</i>          </div>                                        </div>                                                         <div class="cs-button cs-button--primary hook_AddProductToCart" data-product-id="900674678" data-quantity="1">         <svg width="24px" height="24px" viewBox="0 0 24 24" title=" Bestellen" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" fill="">          <title>icons/icon-basket</title>          <g id="icons/icon-basket" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">           <g id="icon-basket" stroke="#132A32" stroke-width="2">            <g id="basket" transform="translate(6.000000, 6.000000)">             <polyline id="Path" points="8 0 12.8 4.8 11.7024 12 1.0976 12 0 4.8 4.8 0"></polyline>             <line x1="0" y1="4.8" x2="12.8" y2="4.8" id="Path"></line>            </g>           </g>          </g>         </svg>        </div>                              </div>      </div>                 <div class="cs-product">                            <a class="cs-product__image" href="https://www.lakopmaat.nl/nl/CS-1K-Hoog-vullende-primer">        <picture class="cs-product__picture">         <source type="image/webp" media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359091702.png.webp">         <source type="image/webp" media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359091702.png.webp">         <source type="image/webp" media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359091702.png.webp">         <source type="image/webp" media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359091702.png.webp">         <source type="image/webp" media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359091702.png.webp">         <source type="image/webp" media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359091702.png.webp">         <source type="image/webp" media="(min-width: 1281px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359091702.png.webp">          <source media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2359091702.png">         <source media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2359091702.png">         <source media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2359091702.png">         <source media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2359091702.png">         <source media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2359091702.png">         <source media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2359091702.png">         <img class="lazyload cs-product__img" data-src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2359091702.png" alt="CS 1K Hoog vullende primer - Grijs" title="CS 1K Hoog vullende primer - Grijs">        </picture>       </a>                           <a class="cs-product__title" href="https://www.lakopmaat.nl/nl/CS-1K-Hoog-vullende-primer">CS 1K Hoog vullende primer - Grijs</a>       <div class="cs-product__labels">                          <div class="label__new"><span>Nieuw!</span></div>                              </div>       <div class="cs-product__data-below">               <div class="cs-product__short">                De Carsystem 1K Easy Filler is een vuller uit de spuitbus met zeer hoge vulkracht voor spotreparaties en deellakwerk.              </div>                <div class="cs-product__prices">                           <div class="cs-product__price">                      <span class="cs-product__price-value">€&nbsp;21,49</span>                              </div>                           <p class="text--small text--light">Prijs per stuk</p>                </div>                            <p class="product-stock text--small text--green">         Op voorraad        </p>                         </div>      <div class="cs-product__action">              <div class="cs-product__wishlist">                  <div class="cs-button--wishlist wishlist-button">           <svg width="24px" height="24px" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 24 24" version="1.1" fill="">            <title>Op verlanglijst</title>            <g id="icons/icon-favourite" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">             <g id="icon-favourite" stroke="#132A32" stroke-width="2">              <g id="favourite" transform="translate(5.000000, 6.000000)">               <path d="M6.66666667,12 L5.7,11.1367847 C2.26666667,8.0828338 0,6.06866487 0,3.59673025 C0,1.58256131 1.61333333,0 3.66666667,0 C4.82666667,0 5.94,0.529700273 6.66666667,1.36675749 C7.39333333,0.529700273 8.50666667,0 9.66666667,0 C11.72,0 13.3333333,1.58256131 13.3333333,3.59673025 C13.3333333,6.06866487 11.0666667,8.0828338 7.63333333,11.1433243 L6.66666667,12 Z" id="Path"></path>              </g>             </g>            </g>           </svg>          </div>                 <div class="wishlist__popup wishlist-dropdown" style="display: none;">          <div class="wishlist-dropdown-items">                      <div class="wishlist-dropdown-item " data-wishlist-id="" data-product-id="900611573">             Je dient eerst in te loggen            </div>                    </div>          <div class="wishlist-dropdown-new hook__page-wishlist__login" data-product-id="900611573">           <i class="fa fa-plus icon-s"></i>           <span>Nieuw</span>          </div>         </div>        </div>                                       <div class="product__quantity">                                          <div class="stepper stepper--minus minus disabled">           <i class="material-icons">remove</i>          </div>          <input type="number" class="product__quantity-input" data-decimals="0" min="1" value="1">          <div class="stepper stepper--plus plus">           <i class="material-icons">add</i>          </div>                                        </div>                                                         <div class="cs-button cs-button--primary hook_AddProductToCart" data-product-id="900611573" data-quantity="1">         <svg width="24px" height="24px" viewBox="0 0 24 24" title=" Bestellen" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" fill="">          <title>icons/icon-basket</title>          <g id="icons/icon-basket" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">           <g id="icon-basket" stroke="#132A32" stroke-width="2">            <g id="basket" transform="translate(6.000000, 6.000000)">             <polyline id="Path" points="8 0 12.8 4.8 11.7024 12 1.0976 12 0 4.8 4.8 0"></polyline>             <line x1="0" y1="4.8" x2="12.8" y2="4.8" id="Path"></line>            </g>           </g>          </g>         </svg>        </div>                              </div>      </div>                 <div class="cs-product">                            <a class="cs-product__image" href="https://www.lakopmaat.nl/nl/CS-Plastic-Primer-Transparant-400ml">        <picture class="cs-product__picture">         <source type="image/webp" media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2358537821.png.webp">         <source type="image/webp" media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2358537821.png.webp">         <source type="image/webp" media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2358537821.png.webp">         <source type="image/webp" media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2358537821.png.webp">         <source type="image/webp" media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2358537821.png.webp">         <source type="image/webp" media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2358537821.png.webp">         <source type="image/webp" media="(min-width: 1281px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2358537821.png.webp">          <source media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2358537821.png">         <source media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2358537821.png">         <source media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2358537821.png">         <source media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2358537821.png">         <source media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2358537821.png">         <source media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2358537821.png">         <img class="lazyload cs-product__img" data-src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2358537821.png" alt="CS Plastic Primer Transparant - 400ml" title="CS Plastic Primer Transparant - 400ml">        </picture>       </a>                           <a class="cs-product__title" href="https://www.lakopmaat.nl/nl/CS-Plastic-Primer-Transparant-400ml">CS Plastic Primer Transparant - 400ml</a>       <div class="cs-product__labels">                          <div class="label__new"><span>Nieuw!</span></div>                              </div>       <div class="cs-product__data-below">               <div class="cs-product__short">                Carsystem Plastic Primer is een plastic hechtingsbevorderende spray voor spotreparaties van alle gangbare kunststof auto- / vrachtwagenonderdelen binnen en buiten.              </div>                <div class="cs-product__prices">                           <div class="cs-product__price">                      <span class="cs-product__price-value">€&nbsp;12,17</span>                              </div>                           <p class="text--small text--light">Prijs per stuk</p>                </div>                            <p class="product-stock text--small text--green">         Op voorraad        </p>                         </div>      <div class="cs-product__action">              <div class="cs-product__wishlist">                  <div class="cs-button--wishlist wishlist-button">           <svg width="24px" height="24px" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 24 24" version="1.1" fill="">            <title>Op verlanglijst</title>            <g id="icons/icon-favourite" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">             <g id="icon-favourite" stroke="#132A32" stroke-width="2">              <g id="favourite" transform="translate(5.000000, 6.000000)">               <path d="M6.66666667,12 L5.7,11.1367847 C2.26666667,8.0828338 0,6.06866487 0,3.59673025 C0,1.58256131 1.61333333,0 3.66666667,0 C4.82666667,0 5.94,0.529700273 6.66666667,1.36675749 C7.39333333,0.529700273 8.50666667,0 9.66666667,0 C11.72,0 13.3333333,1.58256131 13.3333333,3.59673025 C13.3333333,6.06866487 11.0666667,8.0828338 7.63333333,11.1433243 L6.66666667,12 Z" id="Path"></path>              </g>             </g>            </g>           </svg>          </div>                 <div class="wishlist__popup wishlist-dropdown" style="display: none;">          <div class="wishlist-dropdown-items">                      <div class="wishlist-dropdown-item " data-wishlist-id="" data-product-id="900611528">             Je dient eerst in te loggen            </div>                    </div>          <div class="wishlist-dropdown-new hook__page-wishlist__login" data-product-id="900611528">           <i class="fa fa-plus icon-s"></i>           <span>Nieuw</span>          </div>         </div>        </div>                                       <div class="product__quantity">                                          <div class="stepper stepper--minus minus disabled">           <i class="material-icons">remove</i>          </div>          <input type="number" class="product__quantity-input" data-decimals="0" min="1" value="1">          <div class="stepper stepper--plus plus">           <i class="material-icons">add</i>          </div>                                        </div>                                                         <div class="cs-button cs-button--primary hook_AddProductToCart" data-product-id="900611528" data-quantity="1">         <svg width="24px" height="24px" viewBox="0 0 24 24" title=" Bestellen" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" fill="">          <title>icons/icon-basket</title>          <g id="icons/icon-basket" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">           <g id="icon-basket" stroke="#132A32" stroke-width="2">            <g id="basket" transform="translate(6.000000, 6.000000)">             <polyline id="Path" points="8 0 12.8 4.8 11.7024 12 1.0976 12 0 4.8 4.8 0"></polyline>             <line x1="0" y1="4.8" x2="12.8" y2="4.8" id="Path"></line>            </g>           </g>          </g>         </svg>        </div>                              </div>      </div>                 <div class="cs-product">                            <a class="cs-product__image" href="https://www.lakopmaat.nl/nl/CS-2k-Epoxy-Fill-Primer">        <picture class="cs-product__picture">         <source type="image/webp" media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2358537773.png.webp">         <source type="image/webp" media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2358537773.png.webp">         <source type="image/webp" media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2358537773.png.webp">         <source type="image/webp" media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2358537773.png.webp">         <source type="image/webp" media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2358537773.png.webp">         <source type="image/webp" media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2358537773.png.webp">         <source type="image/webp" media="(min-width: 1281px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2358537773.png.webp">          <source media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2358537773.png">         <source media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2358537773.png">         <source media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2358537773.png">         <source media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2358537773.png">         <source media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2358537773.png">         <source media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2358537773.png">         <img class="lazyload cs-product__img" data-src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2358537773.png" alt="CS 2k Epoxy Fill Primer" title="CS 2k Epoxy Fill Primer">        </picture>       </a>                           <a class="cs-product__title" href="https://www.lakopmaat.nl/nl/CS-2k-Epoxy-Fill-Primer">CS 2k Epoxy Fill Primer</a>       <div class="cs-product__labels">                          <div class="label__new"><span>Nieuw!</span></div>                              </div>       <div class="cs-product__data-below">               <div class="cs-product__short">                De Carsystem 2K EP High-Speed &ZeroWidthSpace;&ZeroWidthSpace;Primer Filler Spray is geschikt voor het primen van kleine onderdelen en vooral voor spotreparaties              </div>                <div class="cs-product__prices">                           <div class="cs-product__price">                      <span class="cs-product__price-value">€&nbsp;32,50</span>                              </div>                           <p class="text--small text--light">Prijs per stuk</p>                </div>                            <p class="product-stock text--small text--green">         Op voorraad        </p>                         </div>      <div class="cs-product__action">              <div class="cs-product__wishlist">                  <div class="cs-button--wishlist wishlist-button">           <svg width="24px" height="24px" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 24 24" version="1.1" fill="">            <title>Op verlanglijst</title>            <g id="icons/icon-favourite" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">             <g id="icon-favourite" stroke="#132A32" stroke-width="2">              <g id="favourite" transform="translate(5.000000, 6.000000)">               <path d="M6.66666667,12 L5.7,11.1367847 C2.26666667,8.0828338 0,6.06866487 0,3.59673025 C0,1.58256131 1.61333333,0 3.66666667,0 C4.82666667,0 5.94,0.529700273 6.66666667,1.36675749 C7.39333333,0.529700273 8.50666667,0 9.66666667,0 C11.72,0 13.3333333,1.58256131 13.3333333,3.59673025 C13.3333333,6.06866487 11.0666667,8.0828338 7.63333333,11.1433243 L6.66666667,12 Z" id="Path"></path>              </g>             </g>            </g>           </svg>          </div>                 <div class="wishlist__popup wishlist-dropdown" style="display: none;">          <div class="wishlist-dropdown-items">                      <div class="wishlist-dropdown-item " data-wishlist-id="" data-product-id="900611519">             Je dient eerst in te loggen            </div>                    </div>          <div class="wishlist-dropdown-new hook__page-wishlist__login" data-product-id="900611519">           <i class="fa fa-plus icon-s"></i>           <span>Nieuw</span>          </div>         </div>        </div>                                       <div class="product__quantity">                                          <div class="stepper stepper--minus minus disabled">           <i class="material-icons">remove</i>          </div>          <input type="number" class="product__quantity-input" data-decimals="0" min="1" value="1">          <div class="stepper stepper--plus plus">           <i class="material-icons">add</i>          </div>                                        </div>                                                         <div class="cs-button cs-button--primary hook_AddProductToCart" data-product-id="900611519" data-quantity="1">         <svg width="24px" height="24px" viewBox="0 0 24 24" title=" Bestellen" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" fill="">          <title>icons/icon-basket</title>          <g id="icons/icon-basket" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">           <g id="icon-basket" stroke="#132A32" stroke-width="2">            <g id="basket" transform="translate(6.000000, 6.000000)">             <polyline id="Path" points="8 0 12.8 4.8 11.7024 12 1.0976 12 0 4.8 4.8 0"></polyline>             <line x1="0" y1="4.8" x2="12.8" y2="4.8" id="Path"></line>            </g>           </g>          </g>         </svg>        </div>                              </div>      </div>                 <div class="cs-product">                            <a class="cs-product__image" href="https://www.lakopmaat.nl/nl/CS-1K-Epoxy-Primer-400ml">        <picture class="cs-product__picture">         <source type="image/webp" media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2358537689.png.webp">         <source type="image/webp" media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2358537689.png.webp">         <source type="image/webp" media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2358537689.png.webp">         <source type="image/webp" media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2358537689.png.webp">         <source type="image/webp" media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2358537689.png.webp">         <source type="image/webp" media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2358537689.png.webp">         <source type="image/webp" media="(min-width: 1281px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2358537689.png.webp">          <source media="(max-width: 549px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/465x349/2358537689.png">         <source media="(max-width: 767px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/329x247/2358537689.png">         <source media="(max-width: 992px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/336x252/2358537689.png">         <source media="(max-width: 1199px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x217/2358537689.png">         <source media="(max-width: 1270px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/356x267/2358537689.png">         <source media="(max-width: 1280px)" data-srcset="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/393x294/2358537689.png">         <img class="lazyload cs-product__img" data-src="https://www.lakopmaat.nl//Files/10/399000/399149/ProductPhotos/289x216/2358537689.png" alt="CS 1K Epoxy Primer - 400ml" title="CS 1K Epoxy Primer - 400ml">        </picture>       </a>                           <a class="cs-product__title" href="https://www.lakopmaat.nl/nl/CS-1K-Epoxy-Primer-400ml">CS 1K Epoxy Primer - 400ml</a>       <div class="cs-product__labels">                          <div class="label__new"><span>Nieuw!</span></div>                              </div>       <div class="cs-product__data-below">               <div class="cs-product__short">                optimale corrosiebescherming voor het isoleren van doorgeschuurde plekken en het primen van kleine onderdelen.              </div>                <div class="cs-product__prices">                           <div class="cs-product__price">                      <span class="cs-product__price-value">€&nbsp;15,20</span>                              </div>                           <p class="text--small text--light">Prijs per stuk</p>                </div>                            <p class="product-stock text--small text--green">         Op voorraad        </p>                         </div>      <div class="cs-product__action">              <div class="cs-product__wishlist">                  <div class="cs-button--wishlist wishlist-button">           <svg width="24px" height="24px" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 24 24" version="1.1" fill="">            <title>Op verlanglijst</title>            <g id="icons/icon-favourite" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">             <g id="icon-favourite" stroke="#132A32" stroke-width="2">              <g id="favourite" transform="translate(5.000000, 6.000000)">               <path d="M6.66666667,12 L5.7,11.1367847 C2.26666667,8.0828338 0,6.06866487 0,3.59673025 C0,1.58256131 1.61333333,0 3.66666667,0 C4.82666667,0 5.94,0.529700273 6.66666667,1.36675749 C7.39333333,0.529700273 8.50666667,0 9.66666667,0 C11.72,0 13.3333333,1.58256131 13.3333333,3.59673025 C13.3333333,6.06866487 11.0666667,8.0828338 7.63333333,11.1433243 L6.66666667,12 Z" id="Path"></path>              </g>             </g>            </g>           </svg>          </div>                 <div class="wishlist__popup wishlist-dropdown" style="display: none;">          <div class="wishlist-dropdown-items">                      <div class="wishlist-dropdown-item " data-wishlist-id="" data-product-id="900611507">             Je dient eerst in te loggen            </div>                    </div>          <div class="wishlist-dropdown-new hook__page-wishlist__login" data-product-id="900611507">           <i class="fa fa-plus icon-s"></i>           <span>Nieuw</span>          </div>         </div>        </div>                                       <div class="product__quantity">                                          <div class="stepper stepper--minus minus disabled">           <i class="material-icons">remove</i>          </div>          <input type="number" class="product__quantity-input" data-decimals="0" min="1" value="1">          <div class="stepper stepper--plus plus">           <i class="material-icons">add</i>          </div>                                        </div>                                                         <div class="cs-button cs-button--primary hook_AddProductToCart" data-product-id="900611507" data-quantity="1">         <svg width="24px" height="24px" viewBox="0 0 24 24" title=" Bestellen" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" fill="">          <title>icons/icon-basket</title>          <g id="icons/icon-basket" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd" stroke-linecap="round" stroke-linejoin="round">           <g id="icon-basket" stroke="#132A32" stroke-width="2">            <g id="basket" transform="translate(6.000000, 6.000000)">             <polyline id="Path" points="8 0 12.8 4.8 11.7024 12 1.0976 12 0 4.8 4.8 0"></polyline>             <line x1="0" y1="4.8" x2="12.8" y2="4.8" id="Path"></line>            </g>           </g>          </g>         </svg>        </div>                              </div>      </div>               </div>     </div>    <div class="page__pagination">     </div>    <div class="page__bottomdescription">     </div>    <div class="page__viewed-recently"></div>    <div class="page__most-viewed"></div>   </div>  </div>  </form>  <script>     // Init javascript binds and callback listeners.     $(function () {         // Ajax calls to trigger onLoad         ajaxRequest.load({             functions: ['ViewedRecently', 'MostViewed'],             onSuccess: function () {                 InitViewedRecently();                 InitMostViewed();             }, onError: function(data) {                 console.error(data);             },         });          $('.page__filters .rangeslider').each(function () {             InitFilterRangeSlider($(this));         });     });   </script>                                                                                                                                                                                                                    </div>                                   <div class="PageElement PageElement-text" id="ModularPageElement_17022131">                                                                                                                   <!-- Tekst Item --> <div class="container-content page">            <div class="content-page-text">             <style> .lom-process-full{   width: 100vw;   margin-left: calc(50% - 50vw);   margin-right: calc(50% - 50vw);   padding: 56px 20px;   background: #fff;   font-family: inherit; } .lom-process-container{ max-width:1400px; margin:0 auto; text-align:center; } .lom-steps{ display:grid; grid-template-columns:repeat(5,minmax(0,1fr)); gap:40px; position:relative; } .lom-steps::before{   content:""; position:absolute; top:32px; left:5%; width:90%; height:2px;   background:#e5e5e5; z-index:0; } .lom-step{ position:relative; z-index:1; padding:10px; transition:transform .25s ease; } .lom-step:hover{ transform:translateY(-6px); }  .lom-icon{   width:64px; height:64px; margin:0 auto; border-radius:50%;   background:#f3f3f3; display:flex; align-items:center; justify-content:center;   font-size:28px; line-height:1;   transition:background .25s ease, box-shadow .25s ease, transform .25s ease, color .25s ease; } .lom-step:hover .lom-icon{   background:#000; color:#fff; box-shadow:0 10px 20px rgba(0,0,0,.15);   transform:translateY(-1px); } .lom-step h3{ margin:18px 0 8px; font-size:16px; font-weight:600; font-family:inherit; } .lom-step p{ margin:0; font-size:14px; line-height:1.5; color:#666; font-family:inherit; }  .lom-process-trust{   margin-top:34px; display:flex; justify-content:center; gap:40px;   font-weight:500; color:#444; flex-wrap:wrap; font-family:inherit; }  @media (max-width:1000px){   .lom-steps{ grid-template-columns:repeat(3,minmax(0,1fr)); gap:28px; }   .lom-steps::before{ display:none; } } @media (max-width:600px){   .lom-process-full{ padding:44px 12px; }   .lom-steps{ grid-template-columns:1fr; gap:22px; } } </style>  <section class="lom-process-full">   <div class="lom-process-container">     <div class="lom-steps">        <div class="lom-step">         <div class="lom-icon">🔍</div>         <h3>Kies je kleurcode</h3>         <p>Voer de kleurcode van je auto in bij het product.</p>       </div>        <div class="lom-step">         <div class="lom-icon">🛒</div>         <h3>Plaats je bestelling</h3>         <p>Bestel eenvoudig je spuitbus of lakstift online.</p>       </div>        <div class="lom-step">         <div class="lom-icon">🎨</div>         <h3>Wij mengen de lak</h3>         <p>Wij maken jouw lak nauwkeurig op kleur.</p>       </div>        <div class="lom-step">         <div class="lom-icon">📦</div>         <h3>Wij pakken het in</h3>         <p>Je bestelling wordt zorgvuldig verpakt.</p>       </div>        <div class="lom-step">         <div class="lom-icon">🚚</div>         <h3>Snel geleverd</h3>         <p>Vaak heb je je bestelling morgen al in huis.</p>       </div>      </div>      <div class="lom-process-trust">       <span>✔ Exacte kleurmatch</span>       <span>✔ Voor elke auto</span>       <span>✔ Snelle levering</span>     </div>   </div> </section>   </div>          </div> <div class="clearfix"></div>                                                                                                                                    </div> </div>


								</div>
</main>


<footer class="container-footer footer-bg">
	<!-- USP's -->
			<div class="footer-bg__top">
			<div class="container">
				<div class="nav__top slick slick-initialized slick-slider" data-cy="footer-bg__top" style="display: block; visibility: visible; opacity: 1;">
											<div class="slick-list"><div class="slick-track" style="opacity: 1; width: 2820px;"><div class="nav__notification nav__usp slick-slide" data-slick-index="0" aria-hidden="true" style="width: 940px; position: relative; left: 0px; top: 0px; z-index: 998; opacity: 0; transition: opacity 500ms;" tabindex="-1">
														<span class="nav__usp-text text--extra-small text--strong">
								USP&nbsp;1
							</span>
						</div><div class="nav__notification nav__usp slick-slide slick-current slick-active" data-slick-index="1" aria-hidden="false" style="width: 940px; position: relative; left: -940px; top: 0px; z-index: 999; opacity: 1;" tabindex="0">
														<span class="nav__usp-text text--extra-small text--strong">
								USP&nbsp;2
							</span>
						</div><div class="nav__notification nav__usp slick-slide" data-slick-index="2" aria-hidden="true" style="width: 940px; position: relative; left: -1880px; top: 0px; z-index: 998; opacity: 0;" tabindex="-1">
														<span class="nav__usp-text text--extra-small text--strong">
								USP&nbsp;3
							</span>
						</div></div></div>
																
																
									</div>
			</div>
		</div>
	
			
		<!-- Footer container -->
	<div class="container">
		<!-- Footer boven -->
		<div class="footer__top">
			<!-- Logo -->
			<a href="/" class="footer__logo"> <img alt="logo" src="https://www.lakopmaat.nl/Files/10/399000/399149//Oliver/Media/280x160/logo.png"></a>
			<!-- Nieuwsbrief -->
									<!-- Data container -->
			<div class="footer__block">
				<div class="footer__data">
																				<!-- Social media -->
					<div class="footer__social">
						<h6 class="">Volg ons</h6>
						<div class="footer__social-icons">
														<a href="http://www.facebook.com" target="_blank" rel="noopener" class="footer__social-icon">
																	<i class="fa fa-facebook"></i>
															</a>
														<a href="http://www.linkedin.nl" target="_blank" rel="noopener" class="footer__social-icon">
																	<i class="fa fa-linkedin"></i>
															</a>
														<a href="https://www.x.com/www.twitter.com" target="_blank" rel="noopener" class="footer__social-icon">
																	<i class="center_icon"><svg xmlns="http://www.w3.org/2000/svg" height="1em" viewBox="0 0 512 512" fill="CurrentColor"><path d="M389.2 48h70.6L305.6 224.2 487 464H345L233.7 318.6 106.5 464H35.8L200.7 275.5 26.8 48H172.4L272.9 180.9 389.2 48zM364.4 421.8h39.1L151.1 88h-42L364.4 421.8z"></path></svg></i>
															</a>
													</div>
					</div>
									</div>
			</div>
					</div>
		<!-- Footer onder -->
		<div class="footer__bottom">
			<div class="footer__columns">
				<div class="footer__column">
												<div>
		<h6 class="">Categorieën</h6>
		<ul class="footer__items">
												<li><a href="https://www.lakopmaat.nl/nl/Spuitbussen" class="footer__item text--small">Spuitbussen</a></li>
									<li><a href="https://www.lakopmaat.nl/nl/Lakstiften" class="footer__item text--small">Lakstiften</a></li>
									<li><a href="https://www.lakopmaat.nl/nl/Schuurmiddelen" class="footer__item text--small">Schuurmiddelen</a></li>
									<li><a href="https://www.lakopmaat.nl/nl/Autoparfum" class="footer__item text--small">Autoparfum</a></li>
									<li><a href="https://www.lakopmaat.nl/nl/Persoonlijke-Bescherming" class="footer__item text--small">Persoonlijke Bescherming</a></li>
									</ul>
	</div>

									</div>
				<div class="footer__column">
												<div>
		<h6 class="">Pagina's</h6>
		<ul class="footer__items">
												<li><a href="/nl/" class="footer__item text--small">Home</a></li>
									<li><a href="https://www.lakopmaat.nl/nl/algemene-voorwaarden" class="footer__item text--small">Algemene voorwaarden</a></li>
									<li><a href="https://www.lakopmaat.nl/nl/contact" class="footer__item text--small">Contact</a></li>
									<li><a href="https://www.lakopmaat.nl/nl/Account" class="footer__item text--small">Account gegevens</a></li>
									<li><a href="https://www.lakopmaat.nl/nl/Privacy-Policy" class="footer__item text--small">Privacy Policy</a></li>
									</ul>
	</div>

									</div>
				<div class="footer__column">
												<div>
		<h6 class="">Contactinformatie</h6>
		<ul class="footer__items">
																	</ul>
	</div>

									</div>
				<div class="footer__column">
												<div>
		<h6 class="">Social media</h6>
		<ul class="footer__items">
							<li>
					<a href="http://www.facebook.com" target="_blank" rel="noopener" class="Facebook">
													<i class="fa fa-facebook"></i>
																			Facebook
											</a>
				</li>
							<li>
					<a href="http://www.linkedin.nl" target="_blank" rel="noopener" class="LinkedIn">
													<i class="fa fa-linkedin"></i>
																			LinkedIn
											</a>
				</li>
							<li>
					<a href="https://www.x.com/www.twitter.com" target="_blank" rel="noopener" class="X">
													<i class="center_icon"><svg xmlns="http://www.w3.org/2000/svg" height="1em" viewBox="0 0 512 512" fill="CurrentColor"><path d="M389.2 48h70.6L305.6 224.2 487 464H345L233.7 318.6 106.5 464H35.8L200.7 275.5 26.8 48H172.4L272.9 180.9 389.2 48zM364.4 421.8h39.1L151.1 88h-42L364.4 421.8z"></path></svg></i>
																			www.twitter.com
											</a>
				</li>
					</ul>
	</div>

									</div>
			</div>
		</div>
	</div>
	<!-- Powered by -->
	<div class="container">
		<div class="footer__legal">
            															<p class="footer__astrix-text text--extra-small">Alle bedragen zijn inclusief btw&nbsp;-&nbsp;</p>
																							<p class="footer__powered-text text--extra-small">            Powered by
        	        																	
											
												
            CCV Shop <a href="https://www.ccvshop.nl/webwinkel-software" target="_blank" rel="external noopener" title="software webshop">software webshop</a>
        
		</p>		</div>
	</div>
</footer>

<!-- Logo's betaalproviders -->
<div>
	</div>
	<script>
		ajaxRequest.loadTakeoutChecker({
			onSuccess: function(obj) {
				// Initialiseer de slick slider en verberg de static afbeelding
				slickifyHeader();
				// Laat de bezorgcheck zien wanneer van toepassing
				let bShouldShowDelivery = $('.header__block-left').data('type') === 'SLIDER_DELIVERY';
				if(obj.is_visible && bShouldShowDelivery) {
					$('.header__block-left').removeClass('header__block-full');
					// 300ms timeout omdat de animatie bij het verwijderen van de class er zo lang over doet
					setTimeout(() => {
						$('.header__block-left').slick('setPosition');
					}, 300);
				} else {
					$('.header__block-right1').remove();
				}
			}
		});

		function callbackTakeout() {
							window.location.href = "/#page-content";
					}

		var globalTimeout = null;

		$(document).on('click', '.button__takeout-checker', function() {
			xajax_DoTakeoutCheckerAction(xajax.getFormValues('form__takeout-checker'), 'callbackTakeout');
		});

		$(document).on('change', '#form__takeout-checker', function() {
			if (globalTimeout != null) {
				clearTimeout(globalTimeout);
			}
			globalTimeout = setTimeout(function() {
				globalTimeout = null;

				xajax_ApplyTakeoutCheckerForm(xajax.getFormValues('form__takeout-checker'));

			}, 200);
		});

		$(document).ready(function() {
			xajax_LoadTakeoutChecker();
		});

		function ignoreReturnInput(e) {
			// Only return should have "special" behaviour
			if (e.which == 13) {
				// Trigger the change event on the input, but don't don't submit the form.
				$(e.currentTarget).trigger('change');
				e.preventDefault();
				return false;
			}
		}
	</script>

		<button class="scroll-to-top" data-scroll-to-top-hook="" style="display: none;" onclick="scrollToTop();">
		<span>Scroll naar producten</span>

		<svg class="arrow-icon" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="#e5e5e5">
			<path d="M20,9l-8-8L4,9h5v12c0,0.552,0.448,1,1,1h4c0.552,0,1-0.448,1-1V9H20L20,9z"></path>
		</svg>
	</button>

    <script type="text/javascript">
	!function(t){"use strict";t.loadCSS||(t.loadCSS=function(){});var e=loadCSS.relpreload={};if(e.support=function(){var e;try{e=t.document.createElement("link").relList.supports("preload")}catch(t){e=!1}return function(){return e}}(),e.bindMediaToggle=function(t){var e=t.media||"all";function a(){t.media=e}t.addEventListener?t.addEventListener("load",a):t.attachEvent&&t.attachEvent("onload",a),setTimeout(function(){t.rel="stylesheet",t.media="only x"}),setTimeout(a,3e3)},e.poly=function(){if(!e.support())for(var a=t.document.getElementsByTagName("link"),n=0;n<a.length;n++){var o=a[n];"preload"!==o.rel||"style"!==o.getAttribute("as")||o.getAttribute("data-loadcss")||(o.setAttribute("data-loadcss",!0),e.bindMediaToggle(o))}},!e.support()){e.poly();var a=t.setInterval(e.poly,500);t.addEventListener?t.addEventListener("load",function(){e.poly(),t.clearInterval(a)}):t.attachEvent&&t.attachEvent("onload",function(){e.poly(),t.clearInterval(a)})}"undefined"!=typeof exports?exports.loadCSS=loadCSS:t.loadCSS=loadCSS}("undefined"!=typeof global?global:this);
	(function(w){"use strict";var loadCSS=function(href,before,media,attributes){var doc=w.document;var ss=doc.createElement("link");var ref;if(before){ref=before}else{var refs=(doc.body||doc.getElementsByTagName("head")[0]).childNodes;ref=refs[refs.length-1]}var sheets=doc.styleSheets;if(attributes){for(var attributeName in attributes){if(attributes.hasOwnProperty(attributeName)){ss.setAttribute(attributeName,attributes[attributeName])}}}ss.rel="stylesheet";ss.href=href;ss.media="only x";function ready(cb){if(doc.body){return cb()}setTimeout(function(){ready(cb)})}ready(function(){ref.parentNode.insertBefore(ss,(before?ref:ref.nextSibling))});var onloadcssdefined=function(cb){var resolvedHref=ss.href;var i=sheets.length;while(i--){if(sheets[i].href===resolvedHref){return cb()}}setTimeout(function(){onloadcssdefined(cb)})};function loadCB(){if(ss.addEventListener){ss.removeEventListener("load",loadCB)}ss.media=media||"all"}if(ss.addEventListener){ss.addEventListener("load",loadCB)}ss.onloadcssdefined=onloadcssdefined;onloadcssdefined(loadCB);return ss};if(typeof exports!=="undefined"){exports.loadCSS=loadCSS}else{w.loadCSS=loadCSS}}(typeof global!=="undefined"?global:this));
    
	/* lazysizes - v5.2.0 https://github.com/aFarkas/lazysizes */
	!function(a,b){var c=b(a,a.document,Date);a.lazySizes=c,"object"==typeof module&&module.exports&&(module.exports=c)}("undefined"!=typeof window?window:{},function(a,b,c){"use strict";var d,e;if(function(){var b,c={lazyClass:"lazyload",loadedClass:"lazyloaded",loadingClass:"lazyloading",preloadClass:"lazypreload",errorClass:"lazyerror",autosizesClass:"lazyautosizes",srcAttr:"data-src",srcsetAttr:"data-srcset",sizesAttr:"data-sizes",minSize:40,customMedia:{},init:!0,expFactor:1.5,hFac:.8,loadMode:2,loadHidden:!0,ricTimeout:0,throttleDelay:125};e=a.lazySizesConfig||a.lazysizesConfig||{};for(b in c)b in e||(e[b]=c[b])}(),!b||!b.getElementsByClassName)return{init:function(){},cfg:e,noSupport:!0};var f=b.documentElement,g=a.HTMLPictureElement,h="addEventListener",i="getAttribute",j=a[h].bind(a),k=a.setTimeout,l=a.requestAnimationFrame||k,m=a.requestIdleCallback,n=/^picture$/i,o=["load","error","lazyincluded","_lazyloaded"],p={},q=Array.prototype.forEach,r=function(a,b){return p[b]||(p[b]=new RegExp("(\\s|^)"+b+"(\\s|$)")),p[b].test(a[i]("class")||"")&&p[b]},s=function(a,b){r(a,b)||a.setAttribute("class",(a[i]("class")||"").trim()+" "+b)},t=function(a,b){var c;(c=r(a,b))&&a.setAttribute("class",(a[i]("class")||"").replace(c," "))},u=function(a,b,c){var d=c?h:"removeEventListener";c&&u(a,b),o.forEach(function(c){a[d](c,b)})},v=function(a,c,e,f,g){var h=b.createEvent("Event");return e||(e={}),e.instance=d,h.initEvent(c,!f,!g),h.detail=e,a.dispatchEvent(h),h},w=function(b,c){var d;!g&&(d=a.picturefill||e.pf)?(c&&c.src&&!b[i]("srcset")&&b.setAttribute("srcset",c.src),d({reevaluate:!0,elements:[b]})):c&&c.src&&(b.src=c.src)},x=function(a,b){return(getComputedStyle(a,null)||{})[b]},y=function(a,b,c){for(c=c||a.offsetWidth;c<e.minSize&&b&&!a._lazysizesWidth;)c=b.offsetWidth,b=b.parentNode;return c},z=function(){var a,c,d=[],e=[],f=d,g=function(){var b=f;for(f=d.length?e:d,a=!0,c=!1;b.length;)b.shift()();a=!1},h=function(d,e){a&&!e?d.apply(this,arguments):(f.push(d),c||(c=!0,(b.hidden?k:l)(g)))};return h._lsFlush=g,h}(),A=function(a,b){return b?function(){z(a)}:function(){var b=this,c=arguments;z(function(){a.apply(b,c)})}},B=function(a){var b,d=0,f=e.throttleDelay,g=e.ricTimeout,h=function(){b=!1,d=c.now(),a()},i=m&&g>49?function(){m(h,{timeout:g}),g!==e.ricTimeout&&(g=e.ricTimeout)}:A(function(){k(h)},!0);return function(a){var e;(a=!0===a)&&(g=33),b||(b=!0,e=f-(c.now()-d),e<0&&(e=0),a||e<9?i():k(i,e))}},C=function(a){var b,d,e=99,f=function(){b=null,a()},g=function(){var a=c.now()-d;a<e?k(g,e-a):(m||f)(f)};return function(){d=c.now(),b||(b=k(g,e))}},D=function(){var g,m,o,p,y,D,F,G,H,I,J,K,L=/^img$/i,M=/^iframe$/i,N="onscroll"in a&&!/(gle|ing)bot/.test(navigator.userAgent),O=0,P=0,Q=0,R=-1,S=function(a){Q--,(!a||Q<0||!a.target)&&(Q=0)},T=function(a){return null==K&&(K="hidden"==x(b.body,"visibility")),K||!("hidden"==x(a.parentNode,"visibility")&&"hidden"==x(a,"visibility"))},U=function(a,c){var d,e=a,g=T(a);for(G-=c,J+=c,H-=c,I+=c;g&&(e=e.offsetParent)&&e!=b.body&&e!=f;)(g=(x(e,"opacity")||1)>0)&&"visible"!=x(e,"overflow")&&(d=e.getBoundingClientRect(),g=I>d.left&&H<d.right&&J>d.top-1&&G<d.bottom+1);return g},V=function(){var a,c,h,j,k,l,n,o,q,r,s,t,u=d.elements;if((p=e.loadMode)&&Q<8&&(a=u.length)){for(c=0,R++;c<a;c++)if(u[c]&&!u[c]._lazyRace)if(!N||d.prematureUnveil&&d.prematureUnveil(u[c]))ba(u[c]);else if((o=u[c][i]("data-expand"))&&(l=1*o)||(l=P),r||(r=!e.expand||e.expand<1?f.clientHeight>500&&f.clientWidth>500?500:370:e.expand,d._defEx=r,s=r*e.expFactor,t=e.hFac,K=null,P<s&&Q<1&&R>2&&p>2&&!b.hidden?(P=s,R=0):P=p>1&&R>1&&Q<6?r:O),q!==l&&(D=innerWidth+l*t,F=innerHeight+l,n=-1*l,q=l),h=u[c].getBoundingClientRect(),(J=h.bottom)>=n&&(G=h.top)<=F&&(I=h.right)>=n*t&&(H=h.left)<=D&&(J||I||H||G)&&(e.loadHidden||T(u[c]))&&(m&&Q<3&&!o&&(p<3||R<4)||U(u[c],l))){if(ba(u[c]),k=!0,Q>9)break}else!k&&m&&!j&&Q<4&&R<4&&p>2&&(g[0]||e.preloadAfterLoad)&&(g[0]||!o&&(J||I||H||G||"auto"!=u[c][i](e.sizesAttr)))&&(j=g[0]||u[c]);j&&!k&&ba(j)}},W=B(V),X=function(a){var b=a.target;if(b._lazyCache)return void delete b._lazyCache;S(a),s(b,e.loadedClass),t(b,e.loadingClass),u(b,Z),v(b,"lazyloaded")},Y=A(X),Z=function(a){Y({target:a.target})},$=function(a,b){try{a.contentWindow.location.replace(b)}catch(c){a.src=b}},_=function(a){var b,c=a[i](e.srcsetAttr);(b=e.customMedia[a[i]("data-media")||a[i]("media")])&&a.setAttribute("media",b),c&&a.setAttribute("srcset",c)},aa=A(function(a,b,c,d,f){var g,h,j,l,m,p;(m=v(a,"lazybeforeunveil",b)).defaultPrevented||(d&&(c?s(a,e.autosizesClass):a.setAttribute("sizes",d)),h=a[i](e.srcsetAttr),g=a[i](e.srcAttr),f&&(j=a.parentNode,l=j&&n.test(j.nodeName||"")),p=b.firesLoad||"src"in a&&(h||g||l),m={target:a},s(a,e.loadingClass),p&&(clearTimeout(o),o=k(S,2500),u(a,Z,!0)),l&&q.call(j.getElementsByTagName("source"),_),h?a.setAttribute("srcset",h):g&&!l&&(M.test(a.nodeName)?$(a,g):a.src=g),f&&(h||l)&&w(a,{src:g})),a._lazyRace&&delete a._lazyRace,t(a,e.lazyClass),z(function(){var b=a.complete&&a.naturalWidth>1;p&&!b||(b&&s(a,"ls-is-cached"),X(m),a._lazyCache=!0,k(function(){"_lazyCache"in a&&delete a._lazyCache},9)),"lazy"==a.loading&&Q--},!0)}),ba=function(a){if(!a._lazyRace){var b,c=L.test(a.nodeName),d=c&&(a[i](e.sizesAttr)||a[i]("sizes")),f="auto"==d;(!f&&m||!c||!a[i]("src")&&!a.srcset||a.complete||r(a,e.errorClass)||!r(a,e.lazyClass))&&(b=v(a,"lazyunveilread").detail,f&&E.updateElem(a,!0,a.offsetWidth),a._lazyRace=!0,Q++,aa(a,b,f,d,c))}},ca=C(function(){e.loadMode=3,W()}),da=function(){3==e.loadMode&&(e.loadMode=2),ca()},ea=function(){if(!m){if(c.now()-y<999)return void k(ea,999);m=!0,e.loadMode=3,W(),j("scroll",da,!0)}};return{_:function(){y=c.now(),d.elements=b.getElementsByClassName(e.lazyClass),g=b.getElementsByClassName(e.lazyClass+" "+e.preloadClass),j("scroll",W,!0),j("resize",W,!0),j("pageshow",function(a){if(a.persisted){var c=b.querySelectorAll("."+e.loadingClass);c.length&&c.forEach&&l(function(){c.forEach(function(a){a.complete&&ba(a)})})}}),a.MutationObserver?new MutationObserver(W).observe(f,{childList:!0,subtree:!0,attributes:!0}):(f[h]("DOMNodeInserted",W,!0),f[h]("DOMAttrModified",W,!0),setInterval(W,999)),j("hashchange",W,!0),["focus","mouseover","click","load","transitionend","animationend"].forEach(function(a){b[h](a,W,!0)}),/d$|^c/.test(b.readyState)?ea():(j("load",ea),b[h]("DOMContentLoaded",W),k(ea,2e4)),d.elements.length?(V(),z._lsFlush()):W()},checkElems:W,unveil:ba,_aLSL:da}}(),E=function(){var a,c=A(function(a,b,c,d){var e,f,g;if(a._lazysizesWidth=d,d+="px",a.setAttribute("sizes",d),n.test(b.nodeName||""))for(e=b.getElementsByTagName("source"),f=0,g=e.length;f<g;f++)e[f].setAttribute("sizes",d);c.detail.dataAttr||w(a,c.detail)}),d=function(a,b,d){var e,f=a.parentNode;f&&(d=y(a,f,d),e=v(a,"lazybeforesizes",{width:d,dataAttr:!!b}),e.defaultPrevented||(d=e.detail.width)&&d!==a._lazysizesWidth&&c(a,f,e,d))},f=function(){var b,c=a.length;if(c)for(b=0;b<c;b++)d(a[b])},g=C(f);return{_:function(){a=b.getElementsByClassName(e.autosizesClass),j("resize",g)},checkElems:g,updateElem:d}}(),F=function(){!F.i&&b.getElementsByClassName&&(F.i=!0,E._(),D._())};return k(function(){e.init&&F()}),d={cfg:e,autoSizer:E,loader:D,init:F,uP:w,aC:s,rC:t,hC:r,fire:v,gW:y,rAF:z}});
	/* support for data-bg as background css images */
	document.addEventListener("lazybeforeunveil",function(t){var e=t.target.getAttribute("data-bg");e&&(t.target.style.backgroundImage="url("+e+")")});

	</script>
	<span id="PopupBasket">
		        	</span>

<!-- Framework js and css -->
    <!-- LoadJS: /website/JavaScript/modernizr-custom.webp-detection.min.js -->
<script src="https://www.lakopmaat.nl/website/JavaScript/modernizr-custom.webp-detection.min.js"></script>
    <!-- LoadJS: /Plugins/jQuery/js/jquery-ui-1.12.1.custom.min.js -->
<script src="https://www.lakopmaat.nl/Plugins/jQuery/js/jquery-ui-1.12.1.custom.min.js"></script>
    <!-- LoadJS: /Plugins/slick/slick.min.js -->
<script src="https://www.lakopmaat.nl/Plugins/slick/slick.min.js"></script>
    <!-- LoadJS: /Plugins/jquery-matchheight/jquery.matchHeight.js -->
<script src="https://www.lakopmaat.nl/Global/Files/Temp/TemplateMinified/95908155fc1f71d64d7b74bab0c81548_jquery.matchHeight.js"></script>
    <!-- LoadJS: /Plugins/StarRating/jquery.rating.js -->
<script src="https://www.lakopmaat.nl/Global/Files/Temp/TemplateMinified/276135faf4c5764ce481425611c3b199_jquery.rating.js"></script>
    <!-- LoadJS: /Plugins/Lightgallery-v1.7.2/dist/js/lightgallery.min.js -->
<script src="https://www.lakopmaat.nl/Plugins/Lightgallery-v1.7.2/dist/js/lightgallery.min.js"></script>
    <!-- LoadJS: /Plugins/Lightgallery-v1.7.2/modules/lg-thumbnail.min.js -->
<script src="https://www.lakopmaat.nl/Plugins/Lightgallery-v1.7.2/modules/lg-thumbnail.min.js"></script>
    <!-- LoadJS: /Plugins/Lightgallery-v1.7.2/modules/lg-video.min.js -->
<script src="https://www.lakopmaat.nl/Plugins/Lightgallery-v1.7.2/modules/lg-video.min.js"></script>
    <!-- LoadJS: /Plugins/Lightgallery-v1.7.2/modules/lg-fullscreen.min.js -->
<script src="https://www.lakopmaat.nl/Plugins/Lightgallery-v1.7.2/modules/lg-fullscreen.min.js"></script>
    <!-- LoadJS: website/JavaScript/Generic.js -->
<script src="https://www.lakopmaat.nl/Global/Files/Temp/TemplateMinified/846cc5960049cc7ae4bfe896ecbb3c11_Generic.js"></script>

<script src="/website/Templates/Global/JS/protector.min.js"></script>












	<script type="text/javascript">

        $(document).ready(function() {

            var data = { };
            data.cookie = true,
                data.Visit = "true",
                data.treeitem = "8524112",
                data.res = screen.width + 'x' + screen.height;
            data.col = screen.colorDepth;
            data.ref = encodeURI("");

            var url = '/website/stats.php';
            $.post(url, data);
        });
	</script>






<div id="LayoutFooterHTML">
    
</div>


    	<script>
		function CreateNewWishlist() {
			event.stopPropagation();
			$('#NewWishlistDialog').dialog({
				title: 'Nieuw verlanglijstje',
				autoOpen: true,
				dialogClass: 'new_wishlist_dialog',
				width: 560,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Annuleren',
						class: 'btn btn-default',
						click: function () {
							$(this).dialog('close');
						}
					},
					"Submit": {
						text: 'Opslaan',
						class: 'btn btn-primary',
						click: function () {
							if ($('#NewWishlistName').val().trim() != '') {
								CallCreateNewWishlist($('#NewWishlistName').val());
							} else {
								$('#NewWishlistName').parents('.form-group').addClass('has-error')
							}
						}

					}
				},
				open: function () {
					$('.wishlist-dropdown').hide();
				}
			});
		}

		function AddToNewWishlist(aData) {
			$('#NewWishlistDialog').dialog({
				title: 'Nieuw verlanglijstje',
				autoOpen: true,
				dialogClass: 'addto_wishlist_dialog',
				width: 560,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Annuleren',
						class: 'btn btn-default',
						click: function () {
							$(this).dialog('close');
						}
					},
					"Submit": {
						text: 'Opslaan',
						class: 'btn btn-primary',
						click: function () {
							if ($('#NewWishlistName').val().trim() != '') {
								$('#NewWishlistName').parents('.form-group').removeClass('has-error');
								var aWishlistData = xajax.getFormValues('NewWishlistForm');
								var aProductData = xajax.getFormValues('Product', true);
								CallAddToNewWishlist(aWishlistData, aProductData);

							} else {
								$('#NewWishlistName').parents('.form-group').addClass('has-error');
							}
						}
					}
				},
				open: function () {
					$('.wishlist-dropdown').hide();
				}
			});
		}

		function AddCartProductToNewWishlist(iOrderRowId, iProductId, sAttributeCombinationIds) {
			$('#NewWishlistDialog').dialog({
				title: 'Nieuw verlanglijstje',
				autoOpen: true,
				dialogClass: 'addto_wishlist_dialog',
				width: 560,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Annuleren',
						class: 'btn btn-default',
						click: function () {
							$(this).dialog('close');
						}
					},
					"Submit": {
						text: 'Opslaan',
						class: 'btn btn-primary',
						click: function () {
							if ($('#NewWishlistName').val().trim() != '') {
								$('#NewWishlistName').parents('.form-group').removeClass('has-error');
								var aWishlistData = xajax.getFormValues('NewWishlistForm');
								CallAddCartProductToNewWishlist(aWishlistData, iOrderRowId, iProductId, sAttributeCombinationIds);
							} else {
								$('#NewWishlistName').parents('.form-group').addClass('has-error');
							}
						}

					}
				},
				open: function () {
					$('.wishlist-dropdown').hide();
				}
			});
		}

		function fEditWishlist(event, iWishlistId) {
			event.stopPropagation();
			$('#EditWishlistDialog').dialog({
				title: 'Naam wijzigen',
				autoOpen: true,
				dialogClass: 'edit_wishlist_dialog',
				width: 560,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Annuleren',
						class: 'btn btn-default',
						click: function () {
							$(this).dialog('close');
						}
					},
					"Submit": {
						text: 'Opslaan',
						class: 'btn btn-primary',
						click: function () {
							aWishlistProperties = {
								Name: $('#EditWishlistName').val()
							};

							CallEditWishlist(iWishlistId, aWishlistProperties, 'EditWishlistDialog');
						}
					}
				}
			});
		}

		function EditWishlistNotificationDialog(event, iWishlistId) {
			event.stopPropagation();

			$('#EditWishlistNotificationDialog').dialog({
				title: 'Notificaties ontvangen',
				autoOpen: true,
				dialogClass: 'notification_wishlist_dialog',
				width: 600,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Annuleren',
						class: 'btn btn-default',
						click: function () {
							$(this).dialog('close');
						}
					},
					"Submit": {
						text: 'Opslaan',
						class: 'btn btn-primary',
						click: function () {
							var aData = xajax.getFormValues('EditWishlistNotificationForm', true);
							aWishlistProperties = {
								Name: $('#EditWishlistNotification').val()
							};
														CallEditWishlist(iWishlistId, aData, 'EditWishlistNotificationDialog');
						}
					}
				},
				open: function (event, ui) {
					xajax_LoadWishlist(iWishlistId);
				},
				beforeClose: function (event, ui) {
										$('#EditWishlistNotificationDialog').html('<div class="loader"><i class="fa fa-spin fa-spinner fa-5x"></i></div>');
				}
			});
		}

		function AddProductByIdToWishlist(iWishlistId, iProductId, bFromCart) {
			if (typeof bFromCart == 'undefined') {
				bFromCart = false;
			}

			var aProductData = {
				'ProductId': iProductId
			}

			AddToWishlist(iWishlistId, aProductData, bFromCart);
		}

		function AddedToWishlist(iWishlistId, bFromCart) {
			if (typeof bFromCart == 'undefined') {
				bFromCart = false;
			}

			var aProductData = xajax.getFormValues('Product', true);

			AddToWishlist(iWishlistId, aProductData, bFromCart);
		}

		function AddToWishlist(iWishlistId, aProductData, bFromCart) {
			var sSubmitText = 'Verder winkelen';
			$('#AddedToWishlistDialog').dialog({
				title: 'Het artikel is toegevoegd aan je verlanglijstje!',
				autoOpen: false,
				dialogClass: 'added-wishlist-dialog',
				width: 560,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Bekijk verlanglijstje',
						class: 'btn btn-default',
						click: function () {
							window.location.href = '/nl/website/index.php?Show=CustomerWishlistLogin-wishlist_' + iWishlistId;
						}
					},
					"Submit": {
						text: sSubmitText,
						class: 'btn btn-primary',
						click: function() {
							$(this).dialog('close');
						}
					}
				},
				open: function (event, ui) {
					xajax_LoadAddedToWishlist(iWishlistId, aProductData, bFromCart);
				}
			});
			$('#AddedToWishlistDialog').dialog('open');
		}

		function CartProductToWishlist(iWishlistId, iOrderrowId, iProductId, sAttributeCombination) {
			$('#AddedToWishlistDialog').dialog({
				title: 'Het artikel is toegevoegd aan je verlanglijstje!',
				autoOpen: false,
				dialogClass: 'added-wishlist-dialog',
				width: 560,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Bekijk verlanglijstje',
						class: 'btn btn-default',
						click: function () {
							if ($('#removefromcart').is(':checked')) {
								xajax_RemoveOrderRow(iOrderrowId, iWishlistId);
							}
							window.location.href = '/nl/website/index.php?Show=CustomerWishlistLogin-wishlist_' + iWishlistId;
						}
					},
					"Submit": {
						text: 'Verder winkelen',
						class: 'btn btn-primary',
						click: function(){
							if( $('#removefromcart').is(':checked') ) {
								xajax_RemoveOrderRow(iOrderrowId);
							}else {
								/*call function to reload */
							}
							/*IF removefromcart input is set */
							/*call removefromcart */
							/*refresh page */
							$(this).dialog('close');
						}
					}
				},
				open: function (event, ui) {
					var nCount = $('input[name="Count'+iOrderrowId+'"]').val();

					if(nCount == undefined) {
						nCount = 1;
					}

					xajax_LoadCartProductToWishlist(iWishlistId, iProductId, nCount, sAttributeCombination);
				}
			});
			$('#AddedToWishlistDialog').dialog('open');
		}

		/**
		 * @param row
		 * @param orderId
		 * @param wishlistUri
		 * @constructor
		 */
		function OpenWishlist(row, orderId, wishlistUri) {
			$('#AddedToWishlistDialog').dialog({
				title: 'Het artikel is toegevoegd aan je verlanglijstje!',
				autoOpen: false,
				dialogClass: 'added-wishlist-dialog',
				width: 560,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Bekijk verlanglijstje',
						class: 'btn btn-default',
						click: function () {
							if ($('#removefromcart').is(':checked')) {
								xajax_DoBasketRemoveRow(row, orderId);
							}
							window.location.href = wishlistUri;
						}
					},
					"Submit": {
						text: 'Verder winkelen',
						class: 'btn btn-primary',
						click: function(){
							if ( $('#removefromcart').is(':checked') ) {
								xajax_DoBasketRemoveRow(row, orderId);
							}
							$(this).dialog('close');
						}
					}
				},
			});
			$('#AddedToWishlistDialog').dialog('open');
		}

		function AddCartProtomProductToNewWishlist(Wishlist) {
			$('#NewWishlistDialog').dialog({
				title: 'Nieuw verlanglijstje',
				autoOpen: true,
				dialogClass: 'addto_wishlist_dialog',
				width: 560,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Annuleren',
						class: 'btn btn-default',
						click: function () {
							$(this).dialog('close');
						}
					},
					"Submit": {
						text: 'Opslaan',
						class: 'btn btn-primary',
						click: function () {
							if ($('#NewWishlistName').val().trim() != '') {
								$('#NewWishlistName').parents('.form-group').removeClass('has-error');
								Wishlist['NewWishlistName'] = $('input[name="NewWishlistName"]').val();
								xajax_DoAddToWishlist(Wishlist);
								$(this).dialog('close');
							} else {
								$('#NewWishlistName').parents('.form-group').addClass('has-error');
							}
						}

					}
				},
				open: function () {
					$('.wishlist-dropdown').hide();
				}
			});
		}

		function RemoveWishlist(element, event, iWishlistId, sWishlistName) {
			event.stopPropagation();
			$('#RemoveWishlistDialog').dialog({
				title: 'Verlanglijstje verwijderen',
				autoOpen: true,
				dialogClass: 'remove_wishlist_dialog',
				width: 500,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Annuleren',
						class: 'btn btn-default',
						click: function () {
							$(this).dialog('close');
						}
					},
					"Submit": {
						text: 'Ja',
						class: 'btn btn-primary',
						click: function() {
							RemoveWishlistCall(iWishlistId, 'RemoveWishlistDialog');
						}
					}
				},
				open: function (event, ui) {
					var RemoveContent = 'Weet je zeker dat je verlanglijstje %s wenst te verwijderen?'.replace('%s', sWishlistName);
					$("#RemoveWishlistDialog").html(RemoveContent);
				}
			});
		}

		function RemoveWishProduct(element, event, iProductId, sProductName, iWishlist) {
			event.stopPropagation();
			$('#RemoveWishlistProductDialog').dialog({
				title: 'Product uit verlanglijstje verwijderen',
				autoOpen: true,
				dialogClass: 'removeproduct_wishlist_dialog',
				width: 500,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Annuleren',
						class: 'btn btn-default',
						click: function () {
							$(this).dialog('close');
						}
					},
					"Submit": {
						text: 'Ja',
						class: 'btn btn-primary',
						click: function () {
							RemoveWishProductCall(iProductId, iWishlist, 'RemoveWishlistProductDialog');
						}
					}
				},
				open: function (event, ui) {
					var RemoveContent = 'Weet je zeker dat je product %s wenst te verwijderen uit jouw verlanglijstje?'.replace('%s', sProductName);
					$("#RemoveWishlistProductDialog").html(RemoveContent);
				}
			});
		}

		function BuyWishlist(event, wishlistId) {
			event.stopPropagation();

			if (wishlistId == '' || wishlistId == 0) {
				return false;
			}

			xajax_BuyWishlist(wishlistId);
		}

		function BuyWishlistWithAttributes(event, wishlistId) {
			event.stopPropagation();

			if (wishlistId == '' || wishlistId == 0) {
				return false;
			}
			$('#BuyWishlistDialog').dialog({
				title: 'Bestel dit verlanglijstje',
				autoOpen: false,
				draggable: true,
				dialogClass: 'buy_wishlist_dialog',
				width: 680,
				height: 'auto',
				modal: true,
				resizable: false,

				open: function (event, ui) {
					xajax_LoadBuyWishlist(wishlistId, 'BuyWishlistDialog');
				},
				beforeClose: function (event, ui) {
										$('#BuyWishlistDialog').html('<div class="loader"><i class="fa fa-spin fa-spinner fa-5x"></i></div>');
				}
			});

			$('#BuyWishlistDialog').dialog('open');

		}

		function SubmitBuyWishlistForm(ele) {
			if (!RequiredFieldsNotFilled('#' + ele.attr('id'))) {
				$(ele).submit();
			}

		}

		function ShareWishlist(event, wishlistId) {
			event.stopPropagation();

			if (!wishlistId) {
				return false;
			}
			$('#ShareWishlistDialog').dialog({
				title: 'Deel dit verlanglijstje',
				autoOpen: false,
				draggable: false,
				dialogClass: 'share_wishlist_dialog',
				width: 560,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Annuleren',
						class: 'btn btn-default',
						click: function () {
							$(this).dialog('close');
						}
					},
					"Submit": {
						text: 'Verzenden',
						class: 'btn btn-primary',
						click: function () {
							var aData = xajax.getFormValues('ShareWishlist-' + wishlistId);
							xajax_ShareWishlist(wishlistId, aData);
						}
					}
				},
				open: function (event, ui) {
					xajax_LoadShareWishlist(wishlistId);
				},
				beforeClose: function (event, ui) {
										$('#ShareWishlistDialog').html('<div class="loader"><i class="fa fa-spin fa-spinner fa-5x"></i></div>');
				}
			});

			$('#ShareWishlistDialog').dialog('open');
		}

		function OpenWishlistAttributeSelect(iWishlistProductId) {
			if (!iWishlistProductId) {
				return false;
			}
			$('#WishlistAttributeSelect').dialog({
				title: 'Selecteer attributen',
				autoOpen: false,
				draggable: false,
				dialogClass: 'select_wishlist_attributes',
				width: 614,
				height: 'auto',
				modal: true,
				resizable: false,
				buttons: {
					"Cancel": {
						text: 'Annuleren',
						class: 'btn btn-default',
						click: function () {
							$(this).dialog('close');
						}
					},
					"Submit": {
						text: 'Verzenden',
						class: 'btn btn-primary',
						click: function () {
							AddWishlistProductToOrder('Product-' + iWishlistProductId)
						}
					}
				},
				open: function (event, ui) {
					xajax_LoadWishlistProductAttributeSelect(iWishlistProductId);
				},
				beforeClose: function (event, ui) {
										$('#WishlistAttributeSelect').html('<div class="loader"><i class="fa fa-spin fa-spinner fa-5x"></i></div>');
				}
			});

			$('#WishlistAttributeSelect').dialog('open');
		}

		function CallEditWishlist(iWishlistId, aWishlistProperties, sDialogId) {
			var bShow = $('#Wishlist-container-' + iWishlistId + ' .ContentContainer').is(":visible");
			xajax_EditWishlist(iWishlistId, aWishlistProperties, sDialogId, bShow);
		}

		function CallAddToNewWishlist(aWishlistData, aProductData) {
			xajax_AddToNewWishlist(aWishlistData, aProductData);
		}

		function CallAddCartProductToNewWishlist(aWishlistData, iOrderRowId, iProductId, sAttributeCombinationIds) {
			xajax_AddCartProductToNewWishlist(aWishlistData, iOrderRowId, iProductId, sAttributeCombinationIds);
		}

		function CallCreateNewWishlist(wishlistname) {
			xajax_CreateWishlist(wishlistname);
			$('#NewWishlistName').val('');
		}

		function RemoveWishlistCall(wishlistid, sDialog) {
			xajax_RemoveWishlist(wishlistid, sDialog);
		}

		function RemoveWishProductCall(productid, iWishlist, sDialog) {
			xajax_RemoveWishProduct(productid, iWishlist, sDialog);
		}

		function BuyWishlistProduct(iWishlistProductId) {
			xajax_BuyWishlistProduct(iWishlistProductId);
		}

		function AddWishlistProductToOrder(sFormName) {
			if (!RequiredFieldsNotFilled('#' + sFormName)) {
				xajax_AddProductToCart(xajax.getFormValues(sFormName));
								$('#WishlistAttributeSelect').dialog('close');
			}
		}

        		$(document).off('focusout', '.tags input').on('focusout', '.tags input', function () {
			var ContainerId = '#' + $(this).parent().closest('div').attr('id');
			var txt = this.value.trim();&ensp;&ensp;&ensp;&ensp;//Trim spaces
			
				var regex = /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/;
			

			if (txt && txt.match(regex)) {
				$(this).parents('.form-group').removeClass('has-error');
				$("<span/>", { text: txt.toLowerCase(), insertBefore: this }).addClass('tag-content');

				FillTags(ContainerId);

				this.value = '';
			} else {
				$(this).parents('.form-group').addClass('has-error');
			}
		});

		$(document).on('focusout', '#EmailSubject', function () {
			if ($(this).is(':empty')) {
				$(this).parents('.form-group').addClass('has-error');
			} else {
				$(this).parents('.form-group').removeClass('has-error');
			}
		}).on('focusout', '#EmailMessage', function () {
			
			var regex = /\{Wishlist\}/g;
			

			if ($(this).is(':empty') || !$(this).val().match(regex)) {
				$(this).parents('.form-group').addClass('has-error');
			} else {
				$(this).parents('.form-group').removeClass('has-error');
			}
		});

		$(document).on('change', '#WishlistAttributeSelect select', function () {
			$(this).parents('.form-group').removeClass('has-error');
		}).on('change', '#WishlistAttributeSelect input', function () {
			$(this).parents('.form-group').removeClass('has-error');
		}).on('change', '#BuyWishlistDialog select', function () {
			$(this).parents('.form-group').removeClass('has-error');
		}).on('change', '#BuyWishlistDialog input', function () {
			$(this).parents('.form-group').removeClass('has-error');
		});

		$(document).on('click', '#BuyWishlistDialog .nextStepButton', function () {
			var currentStep = $('#BuyWishlistDialog .steps:visible').data('step');

			if (currentStep !== $('#BuyWishlistDialog #MaxProducts').val() && !RequiredFieldsNotFilled('#BuyWishlistDialog .step-' + currentStep)) {
				HideStep(currentStep);
				ShowStep(currentStep + 1);
			}
		}).on('click', '#BuyWishlistDialog .previousStepButton', function () {
			var currentStep = $('#BuyWishlistDialog .steps:visible').data('step');

			if (currentStep !== 1) {
				HideStep(currentStep);
				ShowStep(currentStep - 1);
			}
		});

		function ShowStep(iStep) {
			if (iStep == $('#BuyWishlistDialog #MaxProducts').val()) {

				if (iStep == 1) {
					$('#BuyWishlistDialog .previousStepButton').hide();
				} else {
					$('#BuyWishlistDialog .previousStepButton').show();
				}
				$('#BuyWishlistDialog .nextStepButton').hide();
				$('#BuyWishlistDialog .buyButton').show();
			} else if (iStep == 1) {
				$('#BuyWishlistDialog .previousStepButton').hide();
				$('#BuyWishlistDialog .buyButton').hide();
				$('#BuyWishlistDialog .nextStepButton').show();
			} else {
				$('#BuyWishlistDialog .buyButton').hide();
				$('#BuyWishlistDialog .previousStepButton').show();
				$('#BuyWishlistDialog .nextStepButton').show();
			}

			$('.step-count .current-count').text(iStep);
			$('#BuyWishlistDialog .step-' + iStep).show();
		}

		function HideStep(iStep) {
			$('#BuyWishlistDialog .step-' + iStep).hide();
		}

		function RequiredFieldsNotFilled(sClass) {
			var error = false;
			var Inputs = $(sClass + ' input');
			var Selects = $(sClass + ' select');

			for (var i = 0; i < Inputs.length; i++) {
				var input = $(Inputs[i]);
				if (input.data('required') == true) {
					if (!input.val() || input.val() == '') {
						input.parents('.form-group').addClass('has-error');
						error = true;
					}
				}
			}

			for (var i = 0; i < Selects.length; i++) {
				var Select = $(Selects[i]);
				if (Select.data('required') == true) {
					if (!Select.val() || Select.val() == 0) {
						Select.parents('.form-group').addClass('has-error');
						error = true;
					}
				}
			}

			return error;
		}

		function GetCombinationByAttributes(element) {
			var productId = $(element).data('productid');
			var selects = $(element).parents('.steps').find('select');
			var currentStep = $(element).parents('.steps').data('step');
			var selectedAttributes = [];

			for (var i = 0; i < selects.length; i++) {
				var Selectbox = $(selects[i]);
				if (Selectbox.val() && Selectbox.val() !== '0' && Selectbox.val() !== '') {
					selectedAttributes[i] = Selectbox.val();
				}
			}
			xajax_GetActiveAttributeForStep(currentStep, productId, selectedAttributes);
		}

		function AddAmountToIcon(iAmount) {
			var current = $('.wishlist-icon-count').text();

			var total = parseInt(current) + iAmount;

			$('.wishlist-icon-count').text(total);
		}
	</script>

	<div id="EditWishlistDialog" style="display: none;">
		<form id="EditWishlistForm" name="EditWishlist" method="post">
			<p class="col-xs-12">Vul hieronder je gewenste naam in.</p>
			<div class="form-group">
				<label class="col-sm-12 control-label" for="EditWishlistName">Naam:</label>
				<div class="col-sm-12">
					<input type="text" class="form-control" name="EditWishlistName" id="EditWishlistName" required="" value="" placeholder="Naam van het verlanglijstje">
				</div>
				<div class="clearfix"></div>
			</div>

		</form>
	</div>

	<div id="EditWishlistNotificationDialog" style="display: none;">
		<div class="loader">
			<i class="fa fa-spinner fa-spin fa-5x"></i>
		</div>
	</div>

	<div id="NewWishlistDialog" style="display: none;">
		<form id="NewWishlistForm" name="NewWishlist" onsubmit="return false;">
			<p class="col-xs-12">Geef je nieuwe verlanglijst hieronder een naam.</p>
			<div class="form-group">
				<label class="col-sm-12 control-label" for="NewWishlistName">Naam*:</label>
				<div class="col-sm-12">
					<input type="text" class="form-control" name="NewWishlistName" id="NewWishlistName" value="" placeholder="Naam van het verlanglijstje">
				</div>
				<div class="clearfix"></div>
			</div>

		</form>
	</div>

	<div id="AddedToWishlistDialog" style="display: none">
	</div>

	<div id="ShareWishlistDialog" style="display: none;">
		<div class="loader">
			<i class="fa fa-spinner fa-spin fa-5x"></i>
		</div>
	</div>

	<div id="BuyWishlistDialog" style="display: none;">
		<div class="loader">
			<i class="fa fa-spinner fa-spin fa-5x"></i>
		</div>
	</div>

	<div id="WishlistAttributeSelect" style="display: none;">
		<div class="loader">
			<i class="fa fa-spinner fa-spin fa-5x"></i>
		</div>
	</div>

	<div id="RemoveWishlistDialog" style="display: none">
	</div>

	<div id="RemoveWishlistProductDialog" style="display: none">
	</div>

<!-- Google Tag Manager -->
    	<!-- End Google Tag Manager -->

	<div id="comparison-shortlist" class="hidden-xs hidden-sm hidden-md"><div class="comparison-shortlist__header">
	Geselecteerde producten
</div>
<div class="comparison-shortlist__products">
    
</div>
<div class="comparison-shortlist__button">
	<a href="/nl/website/index.php?Show=ProductComparison">
		<span class="StandardButtonLeft ImportantButtonLeft ProductOrderButtonLeft "></span>
		<span class="StandardButton ImportantButton ProductOrderButton btn btn-primary">
			<b>Vergelijk</b>
		</span>
		<span class="StandardButtonRight ImportantButtonRight ProductOrderButtonRight"></span>
	</a>
</div>


</div>

<!-- Vertoshop.js -->
<script>

    const ORDER_JSON = null;const CATEGORY_JSON = null;const USER_JSON = null;const WEBSHOP_JSON = '{"api_root":"https:\/\/www.lakopmaat.nl\/api\/rest\/","prices_include_vat":true,"shippingcosts_include_vat":true,"currency":"EUR","languages":["nl"],"current_language":"nl","currentTheme":{"name":"Oliver"},"cookieBar":{"is_enabled":false,"is_accepted":true,"preferences":["functional","statistic","marketing"]},"creditPoints":{"is_enabled":false,"value":1,"name":"Spaarpunten"},"discountCoupons":{"is_enabled":true,"is_filled_in":false}}';let ATTRIBUTE_COMBINATION_JSON = null;let ATTRIBUTES_JSON = 'null';
</script>
<script src="/website/JavaScript/Vertoshop.js"></script>
<script>
	// Function returned het Vertoshop object tbv geautomatiseerde tests zodat het Vertoshop object bschikbaar wordt in het window object van Javascript
	function getVertoshop()
	{
		return Vertoshop;
	}
</script>



	<script type="text/javascript">
var xajaxRequestUri="/website/Includes/AjaxFunctions/WebsiteAjaxHandler.php?Show=WebPage";
var xajaxDebug=false;
var xajaxStatusMessages=false;
var xajaxWaitCursor=true;
var xajaxDefinedGet=0;
var xajaxDefinedPost=1;
var xajaxLoaded=false;
function xajax_CheckPrerequisites(){
		return xajax.call("CheckPrerequisites", arguments, 1);}
function xajax_CheckRequiredFields(){
		return xajax.call("CheckRequiredFields", arguments, 1);}
function xajax_GetUserLogin(){
		return xajax.call("GetUserLogin", arguments, 1);}
function xajax_ForgotUser(){
		return xajax.call("ForgotUser", arguments, 1);}
function xajax_GetCustomerDetails(){
		return xajax.call("GetCustomerDetails", arguments, 1);}
function xajax_CheckCustomerDetails(){
		return xajax.call("CheckCustomerDetails", arguments, 1);}
function xajax_UpdateCustomerDetails(){
		return xajax.call("UpdateCustomerDetails", arguments, 1);}
function xajax_UnlockCheckoutActions(){
		return xajax.call("UnlockCheckoutActions", arguments, 1);}
function xajax_GetDeliveryMethods(){
		return xajax.call("GetDeliveryMethods", arguments, 1);}
function xajax_CheckDeliveryMethods(){
		return xajax.call("CheckDeliveryMethods", arguments, 1);}
function xajax_UpdateDeliveryMethods(){
		return xajax.call("UpdateDeliveryMethods", arguments, 1);}
function xajax_GetPayMethods(){
		return xajax.call("GetPayMethods", arguments, 1);}
function xajax_UpdatePayMethods(){
		return xajax.call("UpdatePayMethods", arguments, 1);}
function xajax_CheckPayMethods(){
		return xajax.call("CheckPayMethods", arguments, 1);}
function xajax_UpdateVerification(){
		return xajax.call("UpdateVerification", arguments, 1);}
function xajax_GetVerification(){
		return xajax.call("GetVerification", arguments, 1);}
function xajax_CheckOrder(){
		return xajax.call("CheckOrder", arguments, 1);}
function xajax_UpdateOrderField(){
		return xajax.call("UpdateOrderField", arguments, 1);}
function xajax_UpdateOrderFields(){
		return xajax.call("UpdateOrderFields", arguments, 1);}
function xajax_GetAddressByZipcodeAndNr(){
		return xajax.call("GetAddressByZipcodeAndNr", arguments, 1);}
function xajax_GetOrderRowDescription(){
		return xajax.call("GetOrderRowDescription", arguments, 1);}
function xajax_SetErrorModal(){
		return xajax.call("SetErrorModal", arguments, 1);}
function xajax_SetRequiredFields(){
		return xajax.call("SetRequiredFields", arguments, 1);}
function xajax_GetNearestDropPoints(){
		return xajax.call("GetNearestDropPoints", arguments, 1);}
function xajax_GetPostNLDeliveryMethods(){
		return xajax.call("GetPostNLDeliveryMethods", arguments, 1);}
function xajax_GetPostNLGoogleMaps(){
		return xajax.call("GetPostNLGoogleMaps", arguments, 1);}
function xajax_SavePostNL(){
		return xajax.call("SavePostNL", arguments, 1);}
function xajax_GetDHLGoogleMaps(){
		return xajax.call("GetDHLGoogleMaps", arguments, 1);}
function xajax_SaveDHL(){
		return xajax.call("SaveDHL", arguments, 1);}
function xajax_RemoveDHL(){
		return xajax.call("RemoveDHL", arguments, 1);}
function xajax_LoadDhlDe(){
		return xajax.call("LoadDhlDe", arguments, 1);}
function xajax_GetDHLAddress(){
		return xajax.call("GetDHLAddress", arguments, 1);}
function xajax_UpdateMyParcelDeliveryMethods(){
		return xajax.call("UpdateMyParcelDeliveryMethods", arguments, 1);}
function xajax_InsertMyParcelWidget(){
		return xajax.call("InsertMyParcelWidget", arguments, 1);}
function xajax_SelectCheckoutType_Verification(){
		return xajax.call("SelectCheckoutType_Verification", arguments, 1);}
function xajax_SelectSlot_Date(){
		return xajax.call("SelectSlot_Date", arguments, 1);}
function xajax_GeoLocationToOrderProperty(){
		return xajax.call("GeoLocationToOrderProperty", arguments, 1);}
function xajax_GetAddressCoordinates(){
		return xajax.call("GetAddressCoordinates", arguments, 1);}
function xajax_GetBpostDeliveryMethodContent(){
		return xajax.call("GetBpostDeliveryMethodContent", arguments, 1);}
function xajax_AddProductToCart(){
		return xajax.call("AddProductToCart", arguments, 1);}
function xajax_OrderBasket(){
		return xajax.call("OrderBasket", arguments, 1);}
function xajax_OpenAttributeDialog(){
		return xajax.call("OpenAttributeDialog", arguments, 1);}
function xajax_CategoryFilter(){
		return xajax.call("CategoryFilter", arguments, 1);}
function xajax_FilterProducts(){
		return xajax.call("FilterProducts", arguments, 1);}
function xajax_DisplayCategoryProductsViewed(){
		return xajax.call("DisplayCategoryProductsViewed", arguments, 1);}
function xajax_ToggleProductToComparison(){
		return xajax.call("ToggleProductToComparison", arguments, 1);}
function xajax_ApplyComparedProductCheckboxes(){
		return xajax.call("ApplyComparedProductCheckboxes", arguments, 1);}
function xajax_RemoveProductFromComparison(){
		return xajax.call("RemoveProductFromComparison", arguments, 1);}
function xajax_RemoveProductFromFullComparison(){
		return xajax.call("RemoveProductFromFullComparison", arguments, 1);}
function xajax_LoadProductComparison(){
		return xajax.call("LoadProductComparison", arguments, 1);}
function xajax_LoadFullProductComparison(){
		return xajax.call("LoadFullProductComparison", arguments, 1);}
function xajax_UpdatePriceDetail(){
		return xajax.call("UpdatePriceDetail", arguments, 1);}
function xajax_updateShippingCosts(){
		return xajax.call("updateShippingCosts", arguments, 1);}
function xajax_ValidateReviewFields(){
		return xajax.call("ValidateReviewFields", arguments, 1);}
function xajax_UpdateAttributeFields(){
		return xajax.call("UpdateAttributeFields", arguments, 1);}
function xajax_UpdateAttributeFieldsFloatingBasket(){
		return xajax.call("UpdateAttributeFieldsFloatingBasket", arguments, 1);}
function xajax_LoadAddedToWishlist(){
		return xajax.call("LoadAddedToWishlist", arguments, 1);}
function xajax_LoadCartProductToWishlist(){
		return xajax.call("LoadCartProductToWishlist", arguments, 1);}
function xajax_DisplayProductViewed(){
		return xajax.call("DisplayProductViewed", arguments, 1);}
function xajax_SetQuotationFormValues(){
		return xajax.call("SetQuotationFormValues", arguments, 1);}
function xajax_InitQuotation(){
		return xajax.call("InitQuotation", arguments, 1);}
function xajax_SearchProducts(){
		return xajax.call("SearchProducts", arguments, 1);}
function xajax_AddProduct(){
		return xajax.call("AddProduct", arguments, 1);}
function xajax_AddProductFromMobile(){
		return xajax.call("AddProductFromMobile", arguments, 1);}
function xajax_AddProductToQuotation(){
		return xajax.call("AddProductToQuotation", arguments, 1);}
function xajax_AddProductAttributes(){
		return xajax.call("AddProductAttributes", arguments, 1);}
function xajax_AddProductAttributesFromMobile(){
		return xajax.call("AddProductAttributesFromMobile", arguments, 1);}
function xajax_openQuotationPopupBasket(){
		return xajax.call("openQuotationPopupBasket", arguments, 1);}
function xajax_OpenQuotationAttributeDialog(){
		return xajax.call("OpenQuotationAttributeDialog", arguments, 1);}
function xajax_OpenQuotationAttributesMobile(){
		return xajax.call("OpenQuotationAttributesMobile", arguments, 1);}
function xajax_AddProductFromProductPage(){
		return xajax.call("AddProductFromProductPage", arguments, 1);}
function xajax_UpdateRowQuantity(){
		return xajax.call("UpdateRowQuantity", arguments, 1);}
function xajax_DeleteQuotationRow(){
		return xajax.call("DeleteQuotationRow", arguments, 1);}
function xajax_GetQuotationFormValues(){
		return xajax.call("GetQuotationFormValues", arguments, 1);}
function xajax_CheckQuotation(){
		return xajax.call("CheckQuotation", arguments, 1);}
function xajax_MailQuotationRequest(){
		return xajax.call("MailQuotationRequest", arguments, 1);}
function xajax_getQuotationCount(){
		return xajax.call("getQuotationCount", arguments, 1);}
function xajax_FormatQuotationAddressBlock(){
		return xajax.call("FormatQuotationAddressBlock", arguments, 1);}
function xajax_unsetQuotationProcess(){
		return xajax.call("unsetQuotationProcess", arguments, 1);}
function xajax_GetQuotationAddressByZipcode(){
		return xajax.call("GetQuotationAddressByZipcode", arguments, 1);}
function xajax_GetNumberOfSearchResults(){
		return xajax.call("GetNumberOfSearchResults", arguments, 1);}
function xajax_ShowProducts(){
		return xajax.call("ShowProducts", arguments, 1);}
function xajax_ProductFilter(){
		return xajax.call("ProductFilter", arguments, 1);}
function xajax_InitProductFilter(){
		return xajax.call("InitProductFilter", arguments, 1);}
function xajax_QuickProductFilter(){
		return xajax.call("QuickProductFilter", arguments, 1);}
function xajax_LoadPagination(){
		return xajax.call("LoadPagination", arguments, 1);}
function xajax_ResetCustomMenus(){
		return xajax.call("ResetCustomMenus", arguments, 1);}
function xajax_LiveProductSearch(){
		return xajax.call("LiveProductSearch", arguments, 1);}
function xajax_HasSelectableAttributes(){
		return xajax.call("HasSelectableAttributes", arguments, 1);}
function xajax_GetAttributeDialog(){
		return xajax.call("GetAttributeDialog", arguments, 1);}
function xajax_UpdateBundleStockWarnings(){
		return xajax.call("UpdateBundleStockWarnings", arguments, 1);}
function xajax_CheckPassword(){
		return xajax.call("CheckPassword", arguments, 1);}
function xajax_SelectSlot_Verification(){
		return xajax.call("SelectSlot_Verification", arguments, 1);}
function xajax_CreateBasket(){
		return xajax.call("CreateBasket", arguments, 1);}
function xajax_RemoveOrderRow(){
		return xajax.call("RemoveOrderRow", arguments, 1);}
function xajax_RemoveProductBundleRow(){
		return xajax.call("RemoveProductBundleRow", arguments, 1);}
function xajax_ExchangeCreditPoints(){
		return xajax.call("ExchangeCreditPoints", arguments, 1);}
function xajax_AddDiscountCoupon(){
		return xajax.call("AddDiscountCoupon", arguments, 1);}
function xajax_RemoveDiscountCoupon(){
		return xajax.call("RemoveDiscountCoupon", arguments, 1);}
function xajax_ChangeOrderRows(){
		return xajax.call("ChangeOrderRows", arguments, 1);}
function xajax_PostNLCheckout(){
		return xajax.call("PostNLCheckout", arguments, 1);}
function xajax_PayPalExpressCheckout(){
		return xajax.call("PayPalExpressCheckout", arguments, 1);}
function xajax_RedirectToVerification(){
		return xajax.call("RedirectToVerification", arguments, 1);}
function xajax_Login(){
		return xajax.call("Login", arguments, 1);}
function xajax_SelectCheckoutType_Basket(){
		return xajax.call("SelectCheckoutType_Basket", arguments, 1);}
function xajax_OpenSelectCheckoutPopup(){
		return xajax.call("OpenSelectCheckoutPopup", arguments, 1);}
function xajax_UpdatePullDown(){
		return xajax.call("UpdatePullDown", arguments, 1);}
function xajax_RegisterNewsMail(){
		return xajax.call("RegisterNewsMail", arguments, 1);}
function xajax_SetCookiePermission(){
		return xajax.call("SetCookiePermission", arguments, 1);}
function xajax_SetCookiePreference(){
		return xajax.call("SetCookiePreference", arguments, 1);}
function xajax_FormatAddressBlock(){
		return xajax.call("FormatAddressBlock", arguments, 1);}
function xajax_GetAddressByZipcode(){
		return xajax.call("GetAddressByZipcode", arguments, 1);}
function xajax_ResetMobileRedirect(){
		return xajax.call("ResetMobileRedirect", arguments, 1);}
function xajax_OneTimePopupSetSession(){
		return xajax.call("OneTimePopupSetSession", arguments, 1);}
function xajax_GetProductAttributeDialog(){
		return xajax.call("GetProductAttributeDialog", arguments, 1);}
function xajax_StopMobileRedirect(){
		return xajax.call("StopMobileRedirect", arguments, 1);}
function xajax_DoOrderFromFactory(){
		return xajax.call("DoOrderFromFactory", arguments, 1);}
function xajax_DoMultipleOrderFromFactory(){
		return xajax.call("DoMultipleOrderFromFactory", arguments, 1);}
function xajax_AddMultipleProductsToOrder(){
		return xajax.call("AddMultipleProductsToOrder", arguments, 1);}
function xajax_AddProductToOrder(){
		return xajax.call("AddProductToOrder", arguments, 1);}
function xajax_NotifyJavascriptCookieErrors(){
		return xajax.call("NotifyJavascriptCookieErrors", arguments, 1);}
function xajax_DoOrder(){
		return xajax.call("DoOrder", arguments, 1);}
function xajax_DoOrderCompoundProduct(){
		return xajax.call("DoOrderCompoundProduct", arguments, 1);}
function xajax_RegisterViewCart(){
		return xajax.call("RegisterViewCart", arguments, 1);}
function xajax_CreateUser(){
		return xajax.call("CreateUser", arguments, 1);}
function xajax_UpdateUser(){
		return xajax.call("UpdateUser", arguments, 1);}
function xajax_ClaimKey(){
		return xajax.call("ClaimKey", arguments, 1);}
function xajax_ShowOrderRow(){
		return xajax.call("ShowOrderRow", arguments, 1);}
function xajax_ShowInvoiceRow(){
		return xajax.call("ShowInvoiceRow", arguments, 1);}
function xajax_OrderAgain(){
		return xajax.call("OrderAgain", arguments, 1);}
function xajax_ConfirmOrderAgain(){
		return xajax.call("ConfirmOrderAgain", arguments, 1);}
function xajax_AddToNewWishlist(){
		return xajax.call("AddToNewWishlist", arguments, 1);}
function xajax_AddCartProductToNewWishlist(){
		return xajax.call("AddCartProductToNewWishlist", arguments, 1);}
function xajax_CreateWishlist(){
		return xajax.call("CreateWishlist", arguments, 1);}
function xajax_EditWishlist(){
		return xajax.call("EditWishlist", arguments, 1);}
function xajax_LoadWishlist(){
		return xajax.call("LoadWishlist", arguments, 1);}
function xajax_RemoveWishlist(){
		return xajax.call("RemoveWishlist", arguments, 1);}
function xajax_LoadShareWishlist(){
		return xajax.call("LoadShareWishlist", arguments, 1);}
function xajax_ShareWishlist(){
		return xajax.call("ShareWishlist", arguments, 1);}
function xajax_RemoveWishProduct(){
		return xajax.call("RemoveWishProduct", arguments, 1);}
function xajax_LoadBuyWishlist(){
		return xajax.call("LoadBuyWishlist", arguments, 1);}
function xajax_BuyWishlist(){
		return xajax.call("BuyWishlist", arguments, 1);}
function xajax_BuyWishlistProduct(){
		return xajax.call("BuyWishlistProduct", arguments, 1);}
function xajax_LoadWishlistProductAttributeSelect(){
		return xajax.call("LoadWishlistProductAttributeSelect", arguments, 1);}
function xajax_GetActiveAttributeForStep(){
		return xajax.call("GetActiveAttributeForStep", arguments, 1);}
function xajax_GoToProduct(){
		return xajax.call("GoToProduct", arguments, 1);}
function xajax_WishlistBuyAllMobile(){
		return xajax.call("WishlistBuyAllMobile", arguments, 1);}
function xajax_OrderRMARequest(){
		return xajax.call("OrderRMARequest", arguments, 1);}
function xajax_UpdateRMAQuantity(){
		return xajax.call("UpdateRMAQuantity", arguments, 1);}
function xajax_CreateRmaRequest(){
		return xajax.call("CreateRmaRequest", arguments, 1);}
function xajax_ShowQuotationFieldsDialog(){
		return xajax.call("ShowQuotationFieldsDialog", arguments, 1);}
function xajax_DownloadInvoicePDF(){
		return xajax.call("DownloadInvoicePDF", arguments, 1);}
function xajax_RedirectToSecondChance(){
		return xajax.call("RedirectToSecondChance", arguments, 1);}
function xajax_GetUserAccountContent(){
		return xajax.call("GetUserAccountContent", arguments, 1);}
function xajax_GetUserAccountContentMobile(){
		return xajax.call("GetUserAccountContentMobile", arguments, 1);}
function xajax_ChangeRmaAction(){
		return xajax.call("ChangeRmaAction", arguments, 1);}
function xajax_CancelRmaRequest(){
		return xajax.call("CancelRmaRequest", arguments, 1);}
function xajax_GetRmaRows(){
		return xajax.call("GetRmaRows", arguments, 1);}
function xajax_UpdateRmaRequest(){
		return xajax.call("UpdateRmaRequest", arguments, 1);}
function xajax_SendRmaRequest(){
		return xajax.call("SendRmaRequest", arguments, 1);}
function xajax_PreviousPageRmaMobile(){
		return xajax.call("PreviousPageRmaMobile", arguments, 1);}
function xajax_FormatRmaAddressFields(){
		return xajax.call("FormatRmaAddressFields", arguments, 1);}
function xajax_PrintRmaLable(){
		return xajax.call("PrintRmaLable", arguments, 1);}
function xajax_MailingListOptIn(){
		return xajax.call("MailingListOptIn", arguments, 1);}
function xajax_PlacePollVote(){
		return xajax.call("PlacePollVote", arguments, 1);}
function xajax_PostGuestbook(){
		return xajax.call("PostGuestbook", arguments, 1);}
function xajax_GetModularElements(){
		return xajax.call("GetModularElements", arguments, 1);}
function xajax_PostNewsBlogComment(){
		return xajax.call("PostNewsBlogComment", arguments, 1);}
function xajax_SearchOrderForRmaRequest(){
		return xajax.call("SearchOrderForRmaRequest", arguments, 1);}
function xajax_LoadTakeoutChecker(){
		return xajax.call("LoadTakeoutChecker", arguments, 1);}
function xajax_ApplyTakeoutCheckerForm(){
		return xajax.call("ApplyTakeoutCheckerForm", arguments, 1);}
function xajax_DoTakeoutCheckerAction(){
		return xajax.call("DoTakeoutCheckerAction", arguments, 1);}
function xajax_DoRefresh(){
		return xajax.call("DoRefresh", arguments, 1);}
function xajax_DoAmountChange(){
		return xajax.call("DoAmountChange", arguments, 1);}
function xajax_DoAttributeChange(){
		return xajax.call("DoAttributeChange", arguments, 1);}
function xajax_DoQuotation(){
		return xajax.call("DoQuotation", arguments, 1);}
function xajax_DoAddReview(){
		return xajax.call("DoAddReview", arguments, 1);}
function xajax_DoAskAQuestion(){
		return xajax.call("DoAskAQuestion", arguments, 1);}
function xajax_DoCalculatorChange(){
		return xajax.call("DoCalculatorChange", arguments, 1);}
function xajax_DoProductUpload(){
		return xajax.call("DoProductUpload", arguments, 1);}
function xajax_Load(){
		return xajax.call("Load", arguments, 1);}
function xajax_DoSelectedCompoundItemChange(){
		return xajax.call("DoSelectedCompoundItemChange", arguments, 1);}
function xajax_DoAttributeDialogApply(){
		return xajax.call("DoAttributeDialogApply", arguments, 1);}
function xajax_DoOpenAttributeDialog(){
		return xajax.call("DoOpenAttributeDialog", arguments, 1);}
function xajax_DoBasketAmountChange(){
		return xajax.call("DoBasketAmountChange", arguments, 1);}
function xajax_DoBasketRemoveRow(){
		return xajax.call("DoBasketRemoveRow", arguments, 1);}
function xajax_DoBasketOrder(){
		return xajax.call("DoBasketOrder", arguments, 1);}
function xajax_DoPayPalOrder(){
		return xajax.call("DoPayPalOrder", arguments, 1);}
function xajax_DoRemoveDiscountCoupon(){
		return xajax.call("DoRemoveDiscountCoupon", arguments, 1);}
function xajax_DoChangeShippingMethod(){
		return xajax.call("DoChangeShippingMethod", arguments, 1);}
function xajax_DoAddDiscountCoupon(){
		return xajax.call("DoAddDiscountCoupon", arguments, 1);}
function xajax_DoRemoveCreditPoint(){
		return xajax.call("DoRemoveCreditPoint", arguments, 1);}
function xajax_DoAddCreditPoint(){
		return xajax.call("DoAddCreditPoint", arguments, 1);}
function xajax_DoReloadBasket(){
		return xajax.call("DoReloadBasket", arguments, 1);}
function xajax_BasketLoad(){
		return xajax.call("BasketLoad", arguments, 1);}
function xajax_DoPriceCalculatorChange(){
		return xajax.call("DoPriceCalculatorChange", arguments, 1);}
function xajax_DoPayPalExpressChange(){
		return xajax.call("DoPayPalExpressChange", arguments, 1);}
function xajax_LoadCategory(){
		return xajax.call("LoadCategory", arguments, 1);}
function xajax_DoCategoryFilter(){
		return xajax.call("DoCategoryFilter", arguments, 1);}
function xajax_DoResetCategoryFilter(){
		return xajax.call("DoResetCategoryFilter", arguments, 1);}
function xajax_DoDisplayTypeChange(){
		return xajax.call("DoDisplayTypeChange", arguments, 1);}
function xajax_DoAppendProductsInCategory(){
		return xajax.call("DoAppendProductsInCategory", arguments, 1);}
function xajax_DoPageSwitchCategory(){
		return xajax.call("DoPageSwitchCategory", arguments, 1);}
function xajax_LoadSearch(){
		return xajax.call("LoadSearch", arguments, 1);}
function xajax_DoSearchDisplayTypeChange(){
		return xajax.call("DoSearchDisplayTypeChange", arguments, 1);}
function xajax_DoSearchFilter(){
		return xajax.call("DoSearchFilter", arguments, 1);}
function xajax_DoResetSearchFilter(){
		return xajax.call("DoResetSearchFilter", arguments, 1);}
function xajax_DoSearchAppendProducts(){
		return xajax.call("DoSearchAppendProducts", arguments, 1);}
function xajax_DoLoadProductsInPage(){
		return xajax.call("DoLoadProductsInPage", arguments, 1);}
function xajax_LoadKeyWordCloud(){
		return xajax.call("LoadKeyWordCloud", arguments, 1);}
function xajax_DoKeyWordCloudPageSwitch(){
		return xajax.call("DoKeyWordCloudPageSwitch", arguments, 1);}
function xajax_DoKeyWordCloudLoadProductsInPage(){
		return xajax.call("DoKeyWordCloudLoadProductsInPage", arguments, 1);}
function xajax_DoAddToWishlist(){
		return xajax.call("DoAddToWishlist", arguments, 1);}
function xajax_DoWishlistRedirect(){
		return xajax.call("DoWishlistRedirect", arguments, 1);}
	</script>
	<script type="text/javascript" src="/Global/Includes/xAjax/xajax_js/xajax.js?version=7dc815dd56159dca836a5b9bb46b50c9f53d80c1"></script>
	<script type="text/javascript">
window.setTimeout(function () { if (!xajaxLoaded) { alert('Error: the xajax Javascript file could not be included. Perhaps the URL is incorrect?\nURL: /Global/Includes/xAjax/xajax_js/xajax.js'); } }, 6000);
	</script>


<script>

        $(document).on('click', '.hook__product-ask-a-question', function(event) {
        let productId = $(event.currentTarget).data('product-id');

        if (Number.isInteger(productId) === false) {
            console.error('Product Id is not an integer: ' + productId);
            return;
        }

        xajax_DoAskAQuestion(productId, xajax.getFormValues('form-ask-a-question'));
    });


</script>


<!-- Theme: Oliver -->
<script type="text/theme-info">Oliver</script>
<!-- Node: web26 -->
<script type="text/node-info">web26</script>
<script src="https://www.lakopmaat.nl/Files/10/399000/399149/Oliver/Scripts.parsed_1.js" type="text/javascript"></script>


<div tabindex="-1" role="dialog" class="ui-dialog ui-corner-all ui-widget ui-widget-content ui-front GenericDialogStyling product_attribute_dialog ui-dialog-buttons ui-draggable" aria-describedby="AttributeBasketDialog" aria-labelledby="ui-id-1" style="display: none;"><div class="ui-dialog-titlebar ui-corner-all ui-widget-header ui-helper-clearfix ui-draggable-handle"><span id="ui-id-1" class="ui-dialog-title">Attributen</span><button type="button" class="ui-button ui-corner-all ui-widget ui-button-icon-only ui-dialog-titlebar-close" title="Close"><span class="ui-button-icon ui-icon ui-icon-closethick"></span><span class="ui-button-icon-space"> </span>Close</button></div><div id="AttributeBasketDialog" style="margin: 20px 20px 10px; text-align: left; overflow: hidden;" class="ui-dialog-content ui-widget-content"></div><div class="ui-dialog-buttonpane ui-widget-content ui-helper-clearfix"><div class="ui-dialog-buttonset"><button type="button" class="btn-default ui-button ui-corner-all ui-widget">Annuleren</button><button type="button" class="ProductOrderButton btn-primary ui-button ui-corner-all ui-widget">Bestellen</button></div></div></div><div tabindex="-1" role="dialog" class="ui-dialog ui-corner-all ui-widget ui-widget-content ui-front GenericDialogStyling product_attribute_dialog ui-dialog-buttons ui-draggable" aria-describedby="AttributeCompoundDialog" aria-labelledby="ui-id-2" style="display: none;"><div class="ui-dialog-titlebar ui-corner-all ui-widget-header ui-helper-clearfix ui-draggable-handle"><span id="ui-id-2" class="ui-dialog-title">Attributen</span><button type="button" class="ui-button ui-corner-all ui-widget ui-button-icon-only ui-dialog-titlebar-close" title="Close"><span class="ui-button-icon ui-icon ui-icon-closethick"></span><span class="ui-button-icon-space"> </span>Close</button></div><div id="AttributeCompoundDialog" style="margin: 20px 20px 10px; text-align: left; overflow: hidden;" class="ui-dialog-content ui-widget-content">

</div><div class="ui-dialog-buttonpane ui-widget-content ui-helper-clearfix"><div class="ui-dialog-buttonset"><button type="button" class="btn-default ui-button ui-corner-all ui-widget">Annuleren</button><button type="button" class="ProductOrderButton btn-primary ui-button ui-corner-all ui-widget">Toepassen</button></div></div></div><div tabindex="-1" role="dialog" class="ui-dialog ui-corner-all ui-widget ui-widget-content ui-front GenericDialogStyling product_bundle_attribute_dialog ui-dialog-buttons ui-draggable" aria-describedby="AttributeProductBundleDialog" aria-labelledby="ui-id-3" style="display: none;"><div class="ui-dialog-titlebar ui-corner-all ui-widget-header ui-helper-clearfix ui-draggable-handle"><span id="ui-id-3" class="ui-dialog-title">Attributen</span><button type="button" class="ui-button ui-corner-all ui-widget ui-button-icon-only ui-dialog-titlebar-close" title="Close"><span class="ui-button-icon ui-icon ui-icon-closethick"></span><span class="ui-button-icon-space"> </span>Close</button></div><div id="AttributeProductBundleDialog" style="width: 400px; height: 500px; text-align: left;" class="ui-dialog-content ui-widget-content">
	<form id="frmAttribute" class="bundle-attribute-form" action="/website/index.php" method="post">
		<input type="hidden" id="AttributeProductBundleId" name="ProductBundleId" value="">
		<input type="hidden" name="Option" value="Add">
		<input type="hidden" name="Show" value="WebShopProductBundle">
		<input type="hidden" name="Count" value="" id="AttributeProductAmount">
		<div id="AttributeDialogHtml"></div>
	</form>
</div><div class="ui-dialog-buttonpane ui-widget-content ui-helper-clearfix"><div class="ui-dialog-buttonset"><button type="button" class="btn-default ui-button ui-corner-all ui-widget">Annuleren</button><button type="button" class="ProductOrderButton btn-primary ui-button ui-corner-all ui-widget">Bestellen</button></div></div></div><div tabindex="-1" role="dialog" class="ui-dialog ui-corner-all ui-widget ui-widget-content ui-front GenericDialogStyling quotation_dialog ui-dialog-buttons ui-draggable" aria-describedby="QuotationDialog" aria-labelledby="ui-id-4" style="display: none;"><div class="ui-dialog-titlebar ui-corner-all ui-widget-header ui-helper-clearfix ui-draggable-handle"><span id="ui-id-4" class="ui-dialog-title">Vraag offerte aan</span><button type="button" class="ui-button ui-corner-all ui-widget ui-button-icon-only ui-dialog-titlebar-close" title="Close"><span class="ui-button-icon ui-icon ui-icon-closethick"></span><span class="ui-button-icon-space"> </span>Close</button></div><div id="QuotationDialog" style="margin: 20px 20px 10px; text-align: left;" class="ui-dialog-content ui-widget-content">
	<div class="spacer-m-bottom">
		<p>Product toegevoegd aan jouw offerte. Ga naar de offertepagina om jouw offerte aan te vragen. Wij nemen dan zo spoedig mogelijk contact met je op.</p>
	</div>
	<div id="QuotationProduct"></div>
	<div id="QuotationError" class="ErrorText"></div>
	<br>
	<br><br>
</div><div class="ui-dialog-buttonpane ui-widget-content ui-helper-clearfix"><div class="ui-dialog-buttonset"><button type="button" class="ui-button ui-corner-all ui-widget">Verder winkelen</button><button type="button" class="ui-button ui-corner-all ui-widget">Naar offerteaanvraag</button></div></div></div><div tabindex="-1" role="dialog" class="ui-dialog ui-corner-all ui-widget ui-widget-content ui-front GenericDialogStyling webshop_basket_dialog ui-dialog-buttons ui-draggable" aria-describedby="WebshopBasketDialog" aria-labelledby="ui-id-5" style="display: none;"><div class="ui-dialog-titlebar ui-corner-all ui-widget-header ui-helper-clearfix ui-draggable-handle"><span id="ui-id-5" class="ui-dialog-title">Winkelwagen</span><button type="button" class="ui-button ui-corner-all ui-widget ui-button-icon-only ui-dialog-titlebar-close" title="Close"><span class="ui-button-icon ui-icon ui-icon-closethick"></span><span class="ui-button-icon-space"> </span>Close</button></div><div id="WebshopBasketDialog" style="margin: 20px 20px 10px; text-align: left; overflow: hidden;" class="ui-dialog-content ui-widget-content"></div><div class="ui-dialog-buttonpane ui-widget-content ui-helper-clearfix"><div class="ui-dialog-buttonset"><button type="button" class="btn-default ui-button ui-corner-all ui-widget">Verder winkelen</button><button type="button" class="ProductOrderButton btn-primary ui-button ui-corner-all ui-widget">Ga naar de winkelwagen</button></div></div></div><div id="xajaxWork1772801774802" style="display: none; visibility: hidden;"></div></body></html>
