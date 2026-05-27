Q1. What is HTML and what is the difference between HTML and HTML5?

HTML stands for HyperText Markup Language. It is used to create webpages and show content on browser like text, images and links.

HTML5 is the latest version of HTML. It provides new features like audio, video and semantic tags which make websites more modern and user friendly.

Example:

```html
<!DOCTYPE html>
<html>
<head>
<title>My Page</title>
</head>

<body>

<h1>Hello World</h1>

</body>
</html>
```

---

Q2. What are semantic HTML tags? Why are they important in web development?

Semantic tags are those tags which clearly tell the meaning of the content.

Some semantic tags are:
- `<header>`
- `<footer>`
- `<section>`
- `<article>`

These tags help developers understand the code easily and also improve SEO.

Example:

```html
<header>

<h1>Website Header</h1>

</header>
```

---
Q3. What is the difference between `<div>` and `<span>` tags?

`<div>` is a block-level element which starts from a new line and takes full width.

`<span>` is an inline element which only takes required space.

Example:

```html
<div>This is div tag</div>

<span>This is span tag</span>
```

---

Q4. Explain the difference between block-level elements and inline elements.

Block-level elements always start from a new line and take full width.

Inline elements stay in same line and only take needed space.

Examples of block elements:
- `<div>`
- `<p>`

Examples of inline elements:
- `<span>`
- `<a>`

---
 Q5. What is the purpose of the DOCTYPE declaration in HTML?

DOCTYPE declaration tells the browser that the document is written in HTML5. It helps browser display webpage correctly.

Example:

```html
<!DOCTYPE html>
```

---
Q6. What is the difference between id and class attributes?

`id` is used for one unique element.

`class` can be used for multiple elements.

Example:

```html
<p id="heading">Welcome</p>

<p class="text">Paragraph</p>
```

---

Q7. How do you create a form in HTML? Which input types are commonly used?

Forms are created by using `<form>` tag in HTML.

Some common input types are:
- text
- email
- password
- radio
- checkbox

Example:

```html
<form>

<input type="text" placeholder="Enter Name">

<input type="email" placeholder="Enter Email">

</form>
```

---

Q8. What are meta tags in HTML and why are they used?

Meta tags provide information about the webpage to browser and search engines.

They are mostly used for SEO and responsive design.

Example:

```html
<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

Q9. Explain the purpose of the alt attribute in the `<img>` tag.

The alt attribute is used to show alternative text if image cannot load properly.

It also helps screen readers understand the image.

Example:

```html
<img src="nature.jpg" alt="Nature Image">
```

---
Q10. How do you make an image clickable in HTML?

We can make image clickable by placing it inside anchor tag.

Example:

```html
<a href="https://google.com">

<img src="image.jpg" alt="Clickable Image">

</a>
```---

 Q11. What is the difference between JPG, PNG, SVG, and WebP image formats in web development?

JPG format is mostly used for photos because it has smaller file size.

PNG format gives better quality and also supports transparent background.

SVG is a vector format which means image quality does not decrease when resized.

WebP is a modern image format which gives good quality with smaller size.

---

 Q12. What are semantic tags introduced in HTML5 such as `<header>`, `<footer>`, `<section>`, and `<article>`?

Semantic tags are tags that describe the meaning of the content clearly.

Examples:
- `<header>` is used for top section
- `<footer>` is used for bottom section
- `<section>` is used for grouping content
- `<article>` is used for independent content

Example:

```html
<header>

<h1>My Website</h1>

</header>

<section>

<p>This is a section.</p>

</section>

<footer>

<p>Copyright 2026</p>

</footer>
```

---

 Q13. What is the difference between `<script>`, async, and defer in HTML?

Normal `<script>` stops HTML loading until script loads completely.

`async` loads script in background and runs immediately after loading.

`defer` also loads in background but runs after HTML is fully loaded.

Example:

```html
<script src="app.js" defer></script>
```

---

 Q14. How do you embed audio and video in HTML5?

HTML5 provides `<audio>` and `<video>` tags to add media files.

Example for audio:

```html
<audio controls>

<source src="song.mp3">

</audio>
```

Example for video:

```html
<video controls width="300">

<source src="video.mp4">

</video>
```

---

 Q15. What is the difference between relative paths and absolute paths in HTML?

Relative path points to files inside the same project folder.

Absolute path contains full website URL.

Relative path example:

```html
<img src="images/photo.jpg">
```

Absolute path example:

```html
<img src="https://example.com/photo.jpg">
```

---

 Q16. What are data attributes in HTML (data-*)? Where are they used?

Data attributes are used to store extra custom data inside HTML elements.

They are mostly used with JavaScript.

Example:

```html
<div data-id="101">

Product

</div>
```

---

 Q17. What is the purpose of the viewport meta tag in responsive web design?

Viewport meta tag helps webpages adjust properly on different screen sizes like mobile phones and tablets.

Example:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

 Q18. How can you improve SEO using HTML?

SEO can be improved by:
- using semantic tags
- adding meta tags
- using proper headings
- adding alt text in images

Example:

```html
<h1>Main Heading</h1>
```

---

 Q19. What are accessibility best practices in HTML?

Accessibility means making website easy for all users including disabled users.

Best practices are:
- using semantic HTML
- adding alt text to images
- using labels in forms
- keeping proper heading order

Example:

```html
<label>Email:</label>

<input type="email">
```

---

 Q20. What is the difference between `<strong>` vs `<b>` and `<em>` vs `<i>` tags?

`<strong>` gives importance to text while `<b>` only makes text bold.

`<em>` gives emphasis to text while `<i>` only makes text italic.

Example:

```html
<strong>Important Text</strong>

<b>Bold Text</b>

<em>Emphasized Text</em>

<i>Italic Text</i>
```