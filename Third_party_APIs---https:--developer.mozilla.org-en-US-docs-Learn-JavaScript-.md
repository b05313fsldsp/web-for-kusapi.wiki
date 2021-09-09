# Third_party_APIs

```

*****  
   
HINT	=	MERN with 3rd party api integration react-google-chart	:	


https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Third_party_APIs

*****

# Requesting data from the API
Now we've constructed our URL, let's make a request to it. We'll do this using the Fetch API.

Add the following code block inside the fetchResults() function, just above the closing curly brace:

// Use fetch() to make the request to the API
fetch(url).then(function(result) {
  return result.json();
}).then(function(json) {
  displayResults(json);
});

Here we run the request by passing our url variable to fetch(), convert the response body to JSON using the json() function, then pass the resulting JSON to the displayResults() function so the data can be displayed in our UI.

'
HINT	-	React Google Charts	-	Fetch data from an API	:	https://react-google-charts.com/data-sources/from-api

const response = await fetch(
      'https://api.exchangeratesapi.io/latest?symbols=USD,GBP,CAD',
    )

HINT	-	const response = await fetch() react	-	Fetch Data from an API	:		https://designcode.io/react-hooks-handbook-fetch-data-from-an-api


??
KEY

 // 相似於 componentDidMount 和 componentDidUpdate:
  useEffect(() => {
    // 使用瀏覽器 API 更新文件標題
    document.title = `You clicked ${count} times`;
  });

'''14:01 8/9/2021	-	a1 - study react basic	:	https://zh-hant.reactjs.org/tutorial/tutorial.html

'''11:01 8/9/2021	-	a2 - Fetch - KEY Fetching data from API : https://github.com/b05313fsldsp/web-for-kusapi/wiki/KEY---Fetching-data-from-API