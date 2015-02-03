You can add css to a brick just by editing css properties. What happens then? Brix.io adds additional parameter _data-brix_class_ to the brick and saves all css properties into _/style-auto.css_. We are not using class attribute. If you would like to style elements inside a brick (tag), click Open Style and add new selector below the main brick rule.
Example:
````css
[...] {...}
[...] div {...}  <-new for div inside a brick
````
######Copy
You can copy a brick with css across project. All copies are connected with the same style. To set another style for a copy, click Unbind Style and set new values.

######Add to Sections
Brix.io checks for connected css and saves css rules for all bricks inside. Brix.io also saves all rules for element inside saved brick - example above. What's important, brix.io changes all _data-brix_class_﻿ parameters to unique values so you can change the brick and save with new parameters as a new section.

######What can I do with auto par in html code view
In a code view: 
- remove _data-brix_class_ ﻿parameter: brix.io unbinds style from the element
- copy _data-brix_class﻿_ parameter from another brick: binds other brick style

_Info:_
_﻿Data-brix_class_ parameters are 100% valid and can be used as css selector (same as class parameter). If you prefer, you can change auto link position before your own css style and use your own class attribute for additional styling.

#####Reset style
You can manually add _style-auto-reset.css_ before _auto.css_ link with a list of brick selectors:
````css
[...],
[...]
{Reset properties}﻿
````