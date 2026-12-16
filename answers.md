# CSS Selectors

## 1. Element Selector

This selects an HTML tag/element in your document. It is used for broad, default styling across your whole site.

Example:

```css
p {
  color: black;
}
```

---

## 2. Class Selector (.)

A class selector starts with a dot (`.`) character. It will select everything in the document with that class applied to it. It targets any element that has a specific class attribute.

Example:

```css
.highlight {
  background-color: yellow;
}
```

---

## 3. ID Selector (#)

ID selector begins with a `#` rather than a dot character, but is used in the same way as a class selector. The difference is that an ID can be used only once per page, and elements can only have a single id value. An ID selector selects an element with a specific id, and you can precede the ID with a type selector to only target the element if both the element and ID match.

Example:

```css
#main-nav {
  display: flex;
}
```

---

## 4. Descendant Selector (Space)

Targets elements that are nested anywhere inside a specified parent element, regardless of how many levels deep they are.

Example:

```css
article p {
  line-height: 1.6;
}
```

---

## 5. Child Selector (>)

Targets elements that are direct children (only one level deep) of a specified parent element.

Example:

```css
ul > li {
  list-style: none;
}
```

---

## 6. Pseudo-class Selector (:)

Targets elements based on a temporary state (like a mouse hover) or a specific structural position without needing extra classes in your HTML.

Example:

```css
button:hover {
  background-color: blue;
}

li:first-child {
  font-weight: bold;
}
```
