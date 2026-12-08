# CampusConnect – Student Information Website

**Project title:** Design and Development of a Student Information Website Using HTML and CSS
**Technology:** HTML5 and CSS3 only (no JavaScript, no frameworks)

CampusConnect is a simple five-page website for a college. It lets students read about
the college, look at the courses on offer, fill in a registration form and contact the
college offices.

---

## 1. Project structure

```
CampusConnect/
├── index.html            Home page (welcome message, image, buttons)
├── about.html            About page (introduction, objectives, mission, vision)
├── courses.html          Courses page (four course cards)
├── registration.html     Registration page (student registration form)
├── contact.html          Contact page (address, email, phone, contact form)
├── style.css             ONE shared stylesheet used by all five pages
├── images/
│   ├── campus.svg        Illustration used on the home page
│   └── students.svg      Illustration used on the about page
└── README.md             This file
```

All five HTML files sit in the same folder, so the links between them are simple
relative links, for example `href="courses.html"`.

---

## 2. How to open and run the website

The website does not need a server, an internet connection or any installation.

**Method 1 – Double click (easiest)**

1. Open the `CampusConnect` folder.
2. Double-click `index.html`.
3. The home page opens in your default web browser. Use the navigation bar at the
   top to move between the pages.

**Method 2 – Open from inside the browser**

1. Open any web browser (Chrome, Edge or Firefox).
2. Press `Ctrl + O` (or `Cmd + O` on a Mac).
3. Choose `index.html` from the `CampusConnect` folder.

**Method 3 – Visual Studio Code (recommended while editing)**

1. Open the `CampusConnect` folder in Visual Studio Code.
2. Right-click `index.html` and choose **Open with Live Server**
   (this needs the free *Live Server* extension).
3. The page reloads automatically every time you save a file.

> Always start from `index.html`. Every other page is reached through the navigation
> bar, so all the links can be tested quickly.

---

## 3. How to edit the website

| What you want to change | Where to change it |
|---|---|
| The college name, address, email or phone | Search for `Riverside College` in the HTML files |
| The blue colour scheme | The `:root` colour variables at the top of `style.css` |
| Text on a page | The matching `.html` file |
| The look of cards, buttons or forms | The numbered sections in `style.css` |
| The pictures | Replace the files in the `images` folder, or change the `src` in the HTML |

The colours are all stored in one place at the top of `style.css`:

```css
:root {
  --blue-dark: #123a63;
  --blue:      #1d5fa8;
  --blue-soft: #e8f1fb;
  --grey-bg:   #f4f6f9;
  ...
}
```

Changing `--blue` to another colour, for example `#0b6e4f`, changes every button,
link and heading on all five pages at the same time.

---

## 4. HTML and CSS features demonstrated

**HTML5**

- The document type `<!DOCTYPE html>` and the `lang` attribute
- Semantic tags: `header`, `nav`, `main`, `section`, `article`, `figure`, `footer`
- A separate HTML file for each page, joined by relative links
- Images with descriptive `alt` text
- A form with `fieldset`, `legend`, `label`, `input`, `select`, `textarea` and `button`
- Input types such as `text`, `email`, `date` and `radio`, plus the `required` attribute
- Comments (`<!-- ... -->`) that explain each part of the page

**CSS3**

- One external stylesheet linked with `<link rel="stylesheet" href="style.css">`
- CSS variables for the colour scheme
- The box model: margin, padding, border, `box-sizing: border-box`
- Flexbox for the header, navigation bar and button rows
- CSS Grid for the card layouts and the two-column sections
- Hover and focus styles for links, buttons and form fields
- Media queries at 900px and 640px for tablets and mobile phones

---

## 5. Notes for the presentation

1. **Structure:** every page uses the same header, navigation bar and footer, which
   keeps the website consistent and easy to use.
2. **One stylesheet:** all five pages link to the same `style.css`, so the design can
   be changed in one file instead of five.
3. **Responsive design:** the media queries change the grids from three columns to two
   and then to one column, so the website works on a phone as well as on a computer.
4. **Semantic HTML:** tags such as `header`, `nav`, `main` and `footer` describe what
   each part of the page is, which helps both search engines and screen readers.
5. **Limitations:** the forms have no back-end, so the data is not stored. Adding a
   server and a database would be the next step in a future version.

---

## 6. Sample information

All names, addresses, phone numbers, statistics and notices are **sample information**
written for this academic project. They are marked with a small *Sample* label on the
website and should be replaced with the real details of the institution before the
website is used publicly.
