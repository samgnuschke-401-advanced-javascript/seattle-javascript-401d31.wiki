## Static Rendering API

* Use enzyme's render function to generate HTML from React
* Render returns a wrapper very similar to the other renderers (mount and shallow)
* Render uses a third party HTML parsing and traversal library Cheerio
* Cheerio's constructor is labeled CheerioWrapper
* Similar to ReactWrapper and ShallowWrapper
* .render() returns CheerioWrapper
