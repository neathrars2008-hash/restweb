# Ex.07 Restaurant Website

## Date:21-12-2026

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
```
 
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Seasonal Italian-inspired cooking, thoughtfully sourced and made for sharing at Saffron & Stone in Portland, Oregon.">
    <meta name="theme-color" content="#f7f4ed">
    <title>Saffron &amp; Stone | Seasonal Kitchen</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <a class="skip-link" href="#main">Skip to content</a>
    <header class="site-header">
      <div class="header-inner">
        <a class="brand" href="#home" aria-label="Saffron and Stone home">
          <span class="brand-mark" aria-hidden="true">
            <svg viewBox="0 0 42 42" role="img">
              <path d="M21 4c2.6 7.6 9.4 13.2 17 14.8-7.6 1.8-14.4 7.6-17 19-2.6-11.4-9.4-17.2-17-19C11.6 17.2 18.4 11.6 21 4Z"/>
              <circle cx="21" cy="21" r="3.2"/>
            </svg>
          </span>
          <span class="brand-name">Saffron <span>&amp;</span> Stone</span>
        </a>
        <nav class="main-nav" aria-label="Main navigation">
          <a href="#about">Our story</a>
          <a href="#menu">Menu</a>
          <a href="#services">Gather with us</a>
          <a href="#contact">Visit</a>
        </nav>
        <a class="button button-small header-cta" href="#contact">Book a table <span aria-hidden="true">↗</span></a>
      </div>
    </header>

    <main id="main">
      <section class="hero" id="home" aria-labelledby="hero-title">
        <img class="hero-image" src="images/restaurant.jpg" alt="Warmly lit dining room set for an evening meal">
        <div class="hero-shade"></div>
        <div class="hero-content">
          <p class="eyebrow eyebrow-light"><span></span> Portland, Oregon · Est. 2018</p>
          <h1 id="hero-title">A little more<br>room at the table.</h1>
          <p class="hero-copy">Seasonal plates, slow evenings, and the kind of welcome that makes you stay for one more.</p>
          <div class="hero-actions">
            <a class="button button-light" href="#menu">Explore the menu <span aria-hidden="true">↗</span></a>
            <a class="text-link text-link-light" href="#about">Get to know us <span aria-hidden="true">↓</span></a>
          </div>
        </div>
        <div class="hero-note"><span>Good food.</span> Good company. No hurry.</div>
      </section>

      <section class="intro section-wrap" id="about" aria-labelledby="about-title">
        <div class="intro-copy">
          <p class="eyebrow"><span></span> A neighborhood kind of place</p>
          <h2 id="about-title">Made with care.<br><em>Best shared.</em></h2>
          <p class="body-copy">At Saffron &amp; Stone, we believe a great meal begins long before it reaches your table. We work with nearby farms, follow the seasons, and make the little things from scratch—so every visit feels both special and wonderfully familiar.</p>
          <a class="text-link" href="#contact">A little more about us <span aria-hidden="true">↗</span></a>
        </div>
        <figure class="intro-photo">
          <img src="images/shared-table.jpg" alt="A colorful, freshly prepared meal ready to share">
          <figcaption><span>From our kitchen, with love</span><span aria-hidden="true">✳</span></figcaption>
        </figure>
        <div class="intro-stamp" aria-hidden="true">LOCAL<br>BY NATURE</div>
      </section>

      <section class="menu-section" id="menu" aria-labelledby="menu-title">
        <div class="section-wrap">
          <div class="section-heading">
            <div>
              <p class="eyebrow"><span></span> A taste of the season</p>
              <h2 id="menu-title">From our table</h2>
            </div>
            <p class="heading-note">Thoughtful ingredients. Big-hearted cooking.<br>Our menu changes with the season.</p>
          </div>
          <div class="menu-grid">
            <article class="menu-card">
              <div class="menu-image-wrap">
                <img src="images/market-salad.jpg" alt="Fresh market greens with seasonal vegetables">
                <span class="dish-label">A guest favorite</span>
              </div>
              <div class="dish-details">
                <div><h3>Garden Market Salad</h3><p>Stone fruit, whipped ricotta, toasted hazelnut</p></div>
                <span class="price">$16</span>
              </div>
            </article>
            <article class="menu-card">
              <div class="menu-image-wrap">
                <img src="images/woodfired-pizza.jpg" alt="Wood-fired pizza with fresh toppings">
              </div>
              <div class="dish-details">
                <div><h3>Wood-Fired Margherita</h3><p>Heirloom tomato, basil, house mozzarella</p></div>
                <span class="price">$19</span>
              </div>
            </article>
            <article class="menu-card">
              <div class="menu-image-wrap">
                <img src="images/roasted-vegetables.jpg" alt="Seasonal vegetables roasted until golden">
              </div>
              <div class="dish-details">
                <div><h3>Sunday Roast Plate</h3><p>Market vegetables, crispy potatoes, herb jus</p></div>
                <span class="price">$27</span>
              </div>
            </article>
            <article class="menu-card">
              <div class="menu-image-wrap">
                <img src="images/chocolate-torte.jpg" alt="Rich chocolate layer cake served for dessert">
                <span class="dish-label">Save room</span>
              </div>
              <div class="dish-details">
                <div><h3>Dark Chocolate Torte</h3><p>Olive oil, flaky salt, vanilla bean cream</p></div>
                <span class="price">$12</span>
              </div>
            </article>
          </div>
          <p class="menu-footnote">Our menu is seasonal and may change. Please let us know about dietary needs when booking.</p>
        </div>
      </section>

      <section class="services section-wrap" id="services" aria-labelledby="services-title">
        <div class="services-heading">
          <p class="eyebrow"><span></span> Come as you are</p>
          <h2 id="services-title">Here for the<br><em>moments that matter.</em></h2>
          <p class="body-copy">A quick weeknight dinner or a long-overdue gathering—we'll make room for it.</p>
        </div>
        <div class="service-list">
          <article class="service-item">
            <span class="service-number">01</span>
            <div><h3>Everyday dining</h3><p>Drop in for a cozy meal, or reserve your favorite table ahead of time.</p></div>
            <span class="service-arrow" aria-hidden="true">↗</span>
          </article>
          <article class="service-item">
            <span class="service-number">02</span>
            <div><h3>Gatherings &amp; celebrations</h3><p>Our private room is ready for birthdays, toasts, and just-because dinners.</p></div>
            <span class="service-arrow" aria-hidden="true">↗</span>
          </article>
          <article class="service-item">
            <span class="service-number">03</span>
            <div><h3>Take a little home</h3><p>Bring the good stuff along with seasonal takeaway and pantry favorites.</p></div>
            <span class="service-arrow" aria-hidden="true">↗</span>
          </article>
        </div>
      </section>

      <section class="visit-section" id="contact" aria-labelledby="visit-title">
        <div class="visit-inner section-wrap">
          <div class="visit-copy">
            <p class="eyebrow eyebrow-light"><span></span> Your seat is waiting</p>
            <h2 id="visit-title">Come on in.</h2>
            <p>Good food is better together. We can't wait to welcome you.</p>
            <a class="button button-light" href="tel:+15035550148">Call to reserve <span aria-hidden="true">↗</span></a>
          </div>
          <div class="visit-details">
            <div>
              <h3>Find us</h3>
              <address>2148 SE Division Street<br>Portland, OR 97202</address>
            </div>
            <div>
              <h3>Hours</h3>
              <p>Tuesday–Thursday <span>4–9 pm</span><br>Friday–Saturday <span>4–10 pm</span><br>Sunday <span>4–8 pm</span><br>Monday <span>Closed</span></p>
            </div>
            <a class="text-link text-link-light" href="https://maps.google.com/?q=2148+SE+Division+Street+Portland+OR+97202" target="_blank" rel="noopener noreferrer">Get directions <span aria-hidden="true">↗</span></a>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="footer-inner">
        <a class="brand footer-brand" href="#home" aria-label="Saffron and Stone home">
          <span class="brand-mark" aria-hidden="true">
            <svg viewBox="0 0 42 42"><path d="M21 4c2.6 7.6 9.4 13.2 17 14.8-7.6 1.8-14.4 7.6-17 19-2.6-11.4-9.4-17.2-17-19C11.6 17.2 18.4 11.6 21 4Z"/><circle cx="21" cy="21" r="3.2"/></svg>
          </span>
          <span class="brand-name">Saffron <span>&amp;</span> Stone</span>
        </a>
        <p>Seasonal food, always room for one more.</p>
        <a class="footer-top" href="#home">Back to top ↑</a>
        <small>© 2026 Saffron &amp; Stone · Portland, Oregon</small>
      </div>
    </footer>
  </body>
</html>
```
## OUTPUT:
The completed page includes a restaurant introduction, story, seasonal menu with dish names and prices, services, address, opening hours, reservation contact, and footer.

### Screenshots

![alt text](<Screenshot 2026-12-21 020329.png>) ![alt text](<Screenshot 2026-12-21 020137.png>) ![alt text](<Screenshot 2026-12-21 020219.png>) ![alt text](<Screenshot 2026-12-21 020240.png>) ![alt text](<Screenshot 2026-12-21 020259.png>)



### Validation

- Rendered and checked in the integrated browser at 1440 px, 768 px, and 390 px viewport widths. All six local images loaded, navigation anchors resolved, and no horizontal page overflow was detected at those widths.
- HTML validation could not be completed: the W3C Nu validator returned HTTP 503 and its alternate endpoint returned HTTP 502.
- CSS validation could not be completed: the W3C CSS validator returned an internal error for the uploaded stylesheet.
- GitHub Pages is not enabled for the public repository. Enabling it requires repository settings access.

## RESULT:
The program for designing a static restaurant website using HTML and CSS is completed successfully.
