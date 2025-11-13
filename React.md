## Project Set-Up

```
[NAME OF WORKSPACE]/

├─ [NODE.JS DOWNLOAD]/

├─ [NAME OF PROJECT]/

│  ├─ public/
│  │  ├─ [ANY PUBLIC GRAPHICS (usually .svg)]

│  ├─ src/
│  │  ├─ [APP FILE (.js)]
│  │  ├─ [STYLESHEET FILE (.css)]

│  ├─ package.json
```

***

### Basic-ish layout guide:

```
// insert any imports here

// establish any interfaces here

export default function [INSERT NAME OF PAGE HERE]() {
  // establish your javascript const variables

  // insert your javascript functions

  return (

    // insert your HTML and CSS here

    // HTML/CSS layout takes a slightly different approach, as seen below:
    
    /*
    <div className=[INSERT ANY NECESSARY CSS STYLING HERE (think of it like how you'd establish CSS styling via the "style=" attribute within a HTML tag]>
      // insert your content here
    </div>
    */
  );
}
```