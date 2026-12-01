using iframe in markdown to see if renders
<iframe
    src="https://i24k3.github.io/xss-testing/test.html"
    width="500"
    height="300"
    title="HTML experiment">
</iframe>

using markdown verseio
<a href="https://i24k3.github.io/xss-testing/test.html" target="_blank">
  <img src="https://i24k3.github.io/xss-testing/test.html"
      onerror="console.log('err');"
       alt="Website Preview" 
       width="100%">
</a>
