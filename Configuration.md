Below is the file structure you should have before you run `enthuse build`.  
```
|--main directory
|----enthuse-config.json
|----node_modules
```
The main configuration you need to do for `enthuse` goes in the `enthuse-config.json` file.  An example is below.

```javascript
{
  "platform-name": "name",                // this will serve as the title for your community
  "platform-description": "description",  // this description will show up in search results
  "maintainer": "author name",            // to set the author meta attribute
  "colors": {                             // these colors will define the scheme of your website
    "primary": "hexcode",                 // ensure that you use hex values
    "secondary": "hexcode",
    "tertiary": "hexcode"
  },
  "gradient": bool,                       // true or false, defines whether or not to apply gradients sitewide
  "logo": {                               // logos to be displayed sitewide
    "square": "path/to/image",            // PNG is preferred
    "rectangle": "path/to/image",         // SVG is preferred
    "favicon": "path/to/image"            // setting this to "default" will use the square image, PNG is preferred
  }, 
  "fonts": {                              // you must use Google Fonts (from fonts.google.com)
    "headings": "fontname",               // used in larger text and titles
    "paragraph": "fontname",              // used in smaller text and paragraphs
    "fallback": "fonttype"                // a value of serif, sans-serif, or monospace to use if the Google Font is not found
  },
  "firebase": {                           // configuration for Firebase backend
    "token": "your-token"                 // your Firebase project's token
  }
}
```