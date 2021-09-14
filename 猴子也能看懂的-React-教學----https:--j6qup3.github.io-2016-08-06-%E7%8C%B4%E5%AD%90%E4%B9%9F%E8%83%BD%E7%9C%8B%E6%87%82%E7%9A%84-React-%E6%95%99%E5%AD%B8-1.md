### 猴子也能看懂的-React-教學-  
###### https://j6qup3.github.io/2016/08/06/%E7%8C%B4%E5%AD%90%E4%B9%9F%E8%83%BD%E7%9C%8B%E6%87%82%E7%9A%84-React-%E6%95%99%E5%AD%B8-1/

###### 什麼是 React？ React 是 facebook 開發的一個 JS 函式庫，負責產生與管理前端的 UI 。它並不是框架。 
React 特色 – 為什麼我要用它？
```
用純 JS 在前端產生 HTML （一般來說是在後端產生 HTML 送到前端）
使用 Virtual DOM，重繪時效率高
自定義 Component，方便開發
父子 Component 可透過 props 通訊
只負責 MVC 的 View 部份，所以不算框架，彈性高
因為完全是 JS 操作 UI 的關係，使得它可以跟後端分離，達到即時互動、自動更新的效果
只是一個 JS 函式庫，所以容量小易移植
```
### ## 使用範例
```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Hello React!</title>
    <script src="build/react.js"></script>
    <script src="build/react-dom.js"></script>
    <script src="https://npmcdn.com/babel-core@5.8.38/browser.min.js"></script>
  </head>
  <body>
    <div id="example"></div>
    <script type="text/babel">
      ReactDOM.render(
        <h1>Hello, world!</h1>,
        document.getElementById('example')
      );
    </script>
  </body>
</html>
```
###### 這是官網的例子，被我仁了 -我假設各位都知道 HTML 的語法，這裡不再贅述。首先，要用 React 的話，必須先引入 React 函式庫，你可以在你剛下載的 React 資料夾中找到。如第 6 行、第 7 行。第 8 行引入的是 babel 函式庫，用來編譯 JSX 成 JS，至於什麼是 JSX 稍後會解釋。12 行 ~ 17 行是重點，用 React 在 id 為 example 的元件內渲染出 h1 tag。

###### 關於 diff 演算法和 Virtual DOM 內部結構可以看看這裡。
###### https://github.com/livoras/blog/issues/13








