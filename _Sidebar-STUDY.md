


import React, { useEffect } from "react"


'''15:10 9/9/2021 - b1 - MyScript.js <=  ChartsScreen.js

URL	:	https://github.com/b05313fsldsp/web-for-kusapi/wiki/MyScript.js

import React, { useState, useEffect } from "react";


HINT	-	

useEffect(() => STUDY.a-hook- 


'''15:40 9/9/2021 - STUDY.a-hook-React Hook	:	https://github.com/b05313fsldsp/react-hook-tutorial/blob/master/01%20React%20Hook%20%E7%AE%80%E4%BB%8B.md

a.	阅读React官方中文文档
b.	1、React基础原理；
		2、函数组件(Functional components)和类组件(class components)，属性传参(props)，自定义内部数据(state)，生命周期函数等；
		3、使用谷歌浏览器且安装了“React Developer Tools”调试工具。

HELPER	-	[Day 01] 沒學過 React 可以從 Hooks 開始嗎？	:	https://ithelp.ithome.com.tw/m/articles/10216355

# React 的基礎 

把網頁透過 JSX 放入 JavaScript 中
函式型組件（functional component）
運用 Hooks 來完成各種不同的功能，在 React 各個組件中進行資料傳遞、製作具有互動效果的網頁、透過 AJAX 拉取資料、基本的表單處理

JSX、函式型組件（functional component） 、資料傳遞、狀態（state）和 props

「JS 關鍵字 + MDN」去做搜尋，例如，當你看到程式中出現 const { age } = data 解構賦值的用法而你不知道這是什麼意思時，請試著使用關鍵字

「解構賦值 MDN」

傳統上 React 使用的 class 組件、生命週期等概念

學習 React 時大多是從 ES6 中的 class 語法開始學起，透過一個又一個的 class 來建立不同的組件（component），然後學習 React 中不同組件是如何掛載到網頁上、重新渲染、最後到脫離網頁上的這一整個生命週期（life cycle）

但在學習 Hooks 的時候勢必會碰到一點阻礙，就是你會一直想要把 Hooks 的寫法或概念對應回傳統 class 的寫法，因為你認為這樣有助於你更釐清這個新東西，但實際上卻不一定如此。如同 Redux 的作者 Dan Abramov 所說，Hooks 是一個新的思維方式，因此有些時候，你必須忘掉原本學過的，這樣反而更能幫助你學習新的事物。

等到你對於 Hooks 的思維漸漸熟練後，再回過頭去對應傳通 React 的寫法，相信你更能夠統整這兩種不同語法。

[Day 02] React 中一定會用到的 JavaScript 語法	:	https://ithelp.ithome.com.tw/m/articles/10217085

# 使用 Codepen 來練習基本的 React 概念	-:	https://codepen.io/PJCHENder/pen/bGbMQQw

https://codepen.io/b05313fsldsp

# Function Expressions 和 Function Statements : https://pjchender.blogspot.com/2016/03/javascriptfunction-statements-and.html

在 JavaScript 中，Function 就是物件的一種，它可以透過 Expression 或 Statements 的方式加以操作。

// Function Statements
function greet() {
  console.log('Hi');
}

# [筆記] 談談Javascript 中的 Hoisting	:	https://pjchender.blogspot.com/2015/12/javascript-hoisting.html

if (a === 3) {
  console.log('Hello');
}
在這段程式中 a === 3 是一個表達式（expression），因為它可以直接回傳值（即，true 或 false）；而 if 這個指令，則是一個 statement，因為它不會直接回傳一個值，我們也不能將它指定為一個變數：

a. // Function Statements
function greet() {
  console.log('Hi');
}
這是一串 Function Statements，它不會直接回傳任何的值。Function Statements 的特色在於，它在程式執行的最開始，該函式就會透過 hoisting 先被儲存在記憶體中（如果不清楚 Hoisting 的概念，可以參考：筆記 - 談談Javascript 中的 Hoisting），也就是說我們可以在執行這段程式前，就去呼叫這個函式來使用而不會出現任何的錯誤，像是這樣：
/* Function Statements will be hoisted */
greet();   // 'Hi'

function greet() {
  console.log('Hi');
}
由於在 JavaScript 中 function 就像物件一樣，用物件的概念來理解函式的話，這個函式屬性 name 的值是 greeting，這個函式 code 屬性的值為 console.log('hi')。

b.	// Function Statements
const sayHello = function() {
  console.log('Hello');
};
這裡的 function(){ ... } 這段就是 Function Expression，現在我們則把這個函式表達式的值存在 sayHello 這個變數內。

這個函式的 name 屬性並沒有給它值（因為我們在括號前面並沒有給任何名稱），之所以可以這麼做是因為，我們在 function expression 前面已經把它指定到一個變數（sayHello）了，所以可以直接用這個變數名稱來指稱這個函式。對於這種 name 屬性沒有值的函式，我們可以稱作匿名函式（anonymous function 或 function literal）

和 Function Statements 不同的地方是，因為在一開始執行程式初期，只會先建立並儲存變數名稱到記憶體中，也就是只會儲存 sayHello 到記憶體中，但程式內容不會一併儲存進去（這時候 sayHello 的值會是 undefined），所以如果我在 function 定義前面就想要執行它的話，即會出現錯誤訊息：
// ❌ 錯誤寫法
// ReferenceError: Cannot access 'sayHello' before initialization

sayHello();   // 使用 Function Statements 的話不能在定義前呼叫它

// Function Statements
const sayHello = function() {
  console.log('Hello');
};


'''16:40 9/9/2021 - STUDY.a-hook-React Hook	:	https://github.com/b05313fsldsp/web-for-kusapi/wiki/_Sidebar-STUDY/_edit

# 再來看一點特別的吧 - 函式中的函式	:	https://pjchender.blogspot.com/2016/03/javascriptfunction-statements-and.html

看一下這段程式。先建立一個函式，name 屬性的值是 log，code 的內容是 console.log(a)，其中 a 是這個函式的參數。
接著，我分別去執行 log(...)，會分別得到如下註解的結果：
function log(a) {
  console.log(a);
}

log(3); // 3
log('Hello'); // 'Hello'
log({ Country: 'Taiwan' });   // { Country: 'Taiwan' }

把這些值指定成一個變數，然後再丟到函式當中，會得到一樣的結果：
function log(a) {
  console.log(a);
}

const number = 3;
log(number); // 3

const hello = 'Hello';
log(hello); // 'Hello'

const country = { Country: 'Taiwan' };
log(country); // { Country: 'Taiwan' }

# 如果這時候我的值是函式的話呢

假設我們在 log() 裡面，放入一個 function expressions，而且是一個匿名函式（anonymous function），這時候我們等於是直接創造了一個函式來使用（create the function on the fly）：
log(function() {
  console.log('Hello');
});
如果看不太懂的話，可以想成這樣會比較容易理解：
const anonymousFunction = function() {
  console.log('Hello');
};

log(anonymousFunction);

RUN	:	https://codepen.io/pen/

1
const anonymousFunction = function() {
2
  console.log('Hello');
3
};
4
​
5
log(anonymousFunction);
Uncaught ReferenceError: log is not defined

HINT	-	將 log( ) 做一下簡單的修改就可以了：
function log(a) {
  a();
}

const anonymousFunction = function() {
  console.log('Hello');
};

log(anonymousFunction);   // Hello
這樣，就可以在不用建立函式的情況下，直接去執行一個匿名函式。

由於 JavaScript 非同步的特性，若想要確保程式執行的順序，常常會使用到回呼函式（callback function）這種方式，它內部的做法其實也就是把函式傳入另一個函式中去呼叫。
這種傳入一個函式到另一個函式中去呼叫的方式在 JavaScript 中經常會使用到，特別是回呼函式（callback function）。

# 程式範例
// Function Statements
function greet() {
  console.log('Hi');
}

// Function Expressions
var sayHello = function() {
  console.log('Hello');
};

function log(a) {
  a();
}

log(function() {
  console.log('Hello');
});

'''19:40 9/9/2021 - STUDY.a-hook-React Hook	:	https://github.com/b05313fsldsp/web-for-kusapi/wiki/_Sidebar-STUDY/_edit

# 樣板字面值（Template literals／Template strings）
「樣板字面值」方便我們可以直接在字串中帶入 JavaScript 表達式（expression），使用上只需要將原本字串的內容用反引號（鍵盤 1 左邊那個）包起來，需要帶入表達式的地方在使用 ${} 帶入即可。

實際的應用像是這樣：

// 帶入變數
const favoritePhone = 'iPhone';

console.log(`I want to buy the ${favoritePhone}`); // I want to buy the iPhone
也可以帶入其他表達式：

// 帶入加減數值運算
const favoritePhone = 'Galaxy Note';
const currentPrice = 31900;

console.log(`The ${favoritePhone} is ${currentPrice} now.`);
// The Galaxy Note is 31900 now.


console.log(`The ${favoritePhone} is ${currentPrice * 0.7} now.`);
// The Galaxy Note is 22330 now.
「表達式」簡單來說就是當你給它一段程式碼去執行後，它會直接回傳一個值給你。若還不太清楚 statements 和 expressions 的差異，可以參考 [筆記] 進一步談JavaScript中函式的建立─function statements and function expressions。

# 箭頭函式（arrow functions）
箭頭函式是在 ES6 中另一種更簡便來定義函式的語法。傳統上我們會這樣定義 JavaScript 的函式：

function showIphonePrice(currentPrice) {
  return `The iPhone is ${currentPrice} now.`;
}

console.log(showIphonePrice(26900));
// The iPhone is 26900 now.
在 ES6 中則可以用箭頭函式讓它變得更精簡。箭頭函式的使用會把函式的參數放在前面的小括號 () 中，中間搭配 =>，原本函式執行的內容則放在最後的大括號 {} 中：

const showIphonePrice = (currentPrice) => {
  return `The iPhone is ${currentPrice} now.`;
};

console.log(showIphonePrice(26900));
// The iPhone is 26900 now.
如果在箭頭函式中只會回傳一個值而不需要做其他的操作的話，甚至可以精簡成這樣：

const showIphonePrice = currentPrice => `The iPhone is ${currentPrice} now.`;

console.log(showIphonePrice(26900));
// The iPhone is 26900 now.

HINT	-	ES6 - 箭頭函式（arrow functions）

useEffect(() => STUDY.a-hook- 

  useEffect( () => { history.push("/");}, [history, userInfo]);

function log(a) {
  a();
}

log(function() {  console.log('Hello'); } );

const showIphonePrice = (currentPrice) => {  return `The iPhone is ${currentPrice} now.`; };
  
  											useEffect( () => { history.push("/");}, [history, userInfo]);
  											
  											
function showIphonePrice(currentPrice) {  return `The iPhone is ${currentPrice} now.`; }