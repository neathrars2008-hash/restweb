# Ex.07 Restaurant Website

## Date:
21 December 2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

1. Requirement collection.
2. Creating the layout using HTML and CSS.
3. Updating the sample content.
4. Choosing the appropriate style and colour scheme.
5. Validating the layout in various browsers.
6. Validating the HTML code.
7. Publishing the website in the given URL.

## PROGRAM:
The complete source code is in `index.html` and `style.css`. The page uses semantic HTML5 sections and responsive CSS Grid and Flexbox layouts; no JavaScript or backend is required.

### Project structure

```text
restweb/
├── index.html
├── style.css
├── README.md
└── images/
    ├── restaurant.jpg
    ├── shared-table.jpg
    ├── market-salad.jpg
    ├── woodfired-pizza.jpg
    ├── roasted-vegetables.jpg
    └── chocolate-torte.jpg
```

### Technologies

- HTML5
- CSS3 (Grid, Flexbox, responsive media queries)
- Locally stored food and restaurant photography sourced from Unsplash
- Google Fonts (Playfair Display and DM Sans; system font fallbacks are provided)

### Run locally

Open `index.html` directly in a browser. Alternatively, if Python is installed, start a local static server from this folder:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## OUTPUT:
The completed page includes a restaurant introduction, story, seasonal menu with dish names and prices, services, address, opening hours, reservation contact, and footer.

### Screenshots

![alt text](<Screenshot 2026-12-21 020329.png>) ![alt text](final.png) ![alt text](<Screenshot 2026-12-21 020137.png>) ![alt text](<Screenshot 2026-12-21 020219.png>) ![alt text](<Screenshot 2026-12-21 020240.png>) ![alt text](<Screenshot 2026-12-21 020259.png>)



### Validation

- Rendered and checked in the integrated browser at 1440 px, 768 px, and 390 px viewport widths. All six local images loaded, navigation anchors resolved, and no horizontal page overflow was detected at those widths.
- HTML validation could not be completed: the W3C Nu validator returned HTTP 503 and its alternate endpoint returned HTTP 502.
- CSS validation could not be completed: the W3C CSS validator returned an internal error for the uploaded stylesheet.
- GitHub Pages is not enabled for the public repository. Enabling it requires repository settings access.

## RESULT:
The program for designing a static restaurant website using HTML and CSS is completed successfully.
