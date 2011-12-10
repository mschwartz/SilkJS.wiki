# Templating Engines

SilkJS currently comes with two template engines, Markdown (lib/Showdown.js) and Jst (lib/Jst.js).  It should be noted that you can use either or both of these template engines, or any existing JavaScript template engine of your choice, or you can roll your own.

If you update your SilkJS to the current version (as of 10/12/2011 7:00AM PST), the HTTP server will process .md files in the docroot as Markdown and .jst files in the docroot as Jst.  

## Markdown

I copied the markdown source from http://www.showdown.im/ into a file in httpd/docroot/markdown.md.

I point my browser at http://localhost:9090/markdown.md and I see the markdown rendered as HTML in my browser.

I added Showdown.js to the lib/ directory.  I obtained Showdown.js from https://github.com/coreyti/showdown.

## Jst

I ran across Jst at this URL a long time ago: http://blog.markturansky.com/BetterJavascriptTemplates.html

I modified it a bit to work server-side, but it remains true to Mark's implementation.

All of the example SilkJS WWW site is done in Jst.

Jst is quite simple:

1. Anything not within <% ... %> or <%= ... %> tags is simply emitted to the output string.

2. Anything within <% ... %> is pure JavaScript.  This JavaScript code has full access to all the library API you've included in your HTTP server.

3. Anything within <%= %> is a JavaScript expression.  The result of that expression is emitted to the output string.

It seems to me that JST is quite flexible and powerful.  You can even invoke the markdown template engine from within it.  The drawback is that it uses both the "with" JavaScript construct and eval().  It's on my list to optimize its performance using v8.compileScript() and v8.runScript() methods.

Example JST program, httpd/docroot/post.jst:

```javascript
<%
// JST program to test binary file upload, and standard form submit
	
if (req.data.testfile) {
	FileSystem.writefile64('/tmp/'+req.data.testfile.filename, req.data.testfile.content);
}
%>
<html>
	<head>
		<title>Post Test</title>
	</head>
	<body>
		<h1>req.data</h1>
		<pre><%= req.data.dump() %></pre>

		<h1>req.headers</h1>
		<pre><%= req.headers.dump() %></pre>

		<h1>postData</h1>
		<pre><%= req.postData.length %> Bytes</pre>
		<pre><%= req.postData %></pre>

		<h1>Mime Parts</h1>
		<pre><%= req.mimeParts.dump() %></pre>

		<h1>Standard Form</h1>
		<form action="/post.jst?foo=bar&baz=zaz" method="POST">
			<input type="text" name="testtext"><br/>
			<input type="submit" name="button" value="myButton"><br/>
		</form>

		<h1>Multi-Part</h1>
		<form enctype="multipart/form-data" action="/post.jst?foo=bar&baz=zaz" method="POST">
			<input type="text" name="testtext"><br/>
			<input type="file" name="testfile"><br/>
			<input type="submit" name="button" value="myButton"><br/>
		</form>
	</body>
</html>
```


