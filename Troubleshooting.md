##### Troubleshooting

###### Template - invisible page content

  This issue may be caused by css style for page elements visibility set to hidden. On page load Javascript changes styling slowly for achieve nice fade in effect. Since JS is disabled you cannot observe this in edit mode, thus your page becomes and stays invisible (hidden) shortly after css application.

  Suggested workaround: temporary change css to avoid hidden elements.


######Css or script not loaded

- Firefox: click shield (on the left of address bar) and disable protection for brix
- Chrome: click shield (on the right of address bar) and disable protection for brix﻿
- All (preferred method): Change absolute ﻿Src parameter from http://... to https://...
