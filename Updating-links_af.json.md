1. Open a tab in Chrome or Edge
2. Open developer tools (F12) and select the Network tab and select the `Fetch/XHR` filter
3. Go to [Quick Links on the AF Portal Page](https://www.my.af.mil/gcss-af/USAF/ep/browse.do?categoryId=p7F11BC9F789430190178946F7E140005&channelPageId=sD22E5184744EFC540174558CFFA50008) <- is this a unique session link?
4. Look for a request that starts with `cached?categorized=true&id=`
5. Copy the contents of the `Response` window on the right into [`links_af.json`](https://github.com/dadatuputi/aflinks/blob/master/src/links/links_af.json)
6. Commit and push to Github, which will trigger the action to rebuild the page.