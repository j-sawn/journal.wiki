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

## Style Guide

### Components

* **Capitalised**
* Can be used to store HTML code (good for reducing repetition)

* Call it outside the HTML part of the code
  * Similar to a Javascript function but with the same inside as the HTML part
```
function [NAME OF COMPONENT]() {
   return [INSERT HTML CODE]
}
```

* Call it in the HTML part as "`<[NAME OF COMPONENT] />`"

* When using a variable, call the following: "`function [NAME OF COMPONENT]({[NAME OF VARIABLE]}) {`"
  * And then `<[NAME OF COMPONENT] [NAME OF VARIABLE]=[VALUE] />`

### Basic-ish layout guide:

```
// insert any imports here

// establish any interfaces here

export default function [INSERT NAME OF PAGE HERE]() {
  // establish your javascript const variables

  // insert your javascript functions 

  // insert components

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