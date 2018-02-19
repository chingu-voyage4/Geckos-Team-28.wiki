## HTML standards
### Code

* We divide our code into big blocks/sections like Header, Featuring, Subscriptions etc. Every big category we’ll comment like this, in our HTML file:
`<!—HEADER BLOCK, BUILT BY DIANA -->` 
* With capslock, must include block name and the name of the developer so as to avoid any mess
* The class names must be simple and clear, if they contain more than one word, divide the words with `-`
 
`<div class=”an-example-class”></div>`
* JavaScript files are at the bottom of our HTML file, not in the `<head>` tag
* **Must not use IDs in HTML code for CSS styles, the only purpose of IDs in the code is for JavaScript and scrolling**
* **Must not use inline styles or `<style>` tag in HTML file. All styles must be in separate files.**
* **No scripts in the HTML file, all JavaScript must be in the JS files**

## SCSS standards

### Code
* write on multiple lines
* strings should almost always be wrapped with single quotes `’` (except specific CSS values such as  `initial` or `sans-serif` )
* numbers – zeros before decimals should always be present (`0.5`)
* units – a `0` value should never have a unit 
* colors – order of preference: HSL, RGB, HEX (lowercase and shortened)
* write lists and maps with each element on a different like

Example list
```
$font-stack: (
  'Helvetica',
  'Arial',
  sans-serif,
);
```
Example map
```
$breakpoints: (
  'small': 767px,
  'medium': 992px,
  'large': 1200px,
);
```
* declaration sorting - sort your declarations by type (color, font-size, top, bottom, height, width etc)
* naming classes - classes that begin with the same word can be nested more easily

example for `.foo-bar` and `.foo-two`
```
.foo {
  &-bar {
    color: red;
  }

  &-two {
    color: blue;
  }
}
```
* nesting - nest similarly named classes and pseudo-classes and elements
* naming conventions - write CONSTANT variables with caps lock
* commenting 
```
/*********************************************************** example big block
**Diana **/

//**example inner block**//
h1 {
  color: red;
}
```