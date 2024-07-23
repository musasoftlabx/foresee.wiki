FancyTable
1. Copy the /node_modules/fancygrid/client/modules/ folder to your website path 'http://yourwebsitepath/modules/'
2. Copy the /node_modules/fancygrid/client/images/load.gif file inside the modules folder in your website path as 'http://yourwebsitepath/modules/images/default/load.gif'
3. Go to fancy.min.js under /node_modules/fancygrid/client/fancy.min.js
4. Replace all "https://cdn.fancygrid.com/@"+Fancy.version+'/modules/' occurences with 'http://yourwebsitepath/modules/'
5. Go to 'http://yourwebsitepath/modules/grid.js'
6. Back up grid.min.js as grid.licensed.min.js first
7. Search for these lines
- licenceEl.update
- console.log
8. Remove them then minify the file as grid.min.js