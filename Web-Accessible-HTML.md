# Semantic HTML = accessible

* [Document Structure and Landmarks](#document-structure-and-landmarks)
* [Lists](#lists)
* [Navigation and Skip Links](#navigation-and-skip-links)
* [Tables](#tables)
* [Forms, Focus, and Color Contrast](#forms-focus-and-color-contrast)

## Document Structure and Landmarks

There are two basic groups that form the document structure and landmarks.

1. The DOM - What the computer reads
2. The content - What the human reads

The DOM is how the page itself is actually structured, the frame or architecture. Document here means the page in the development sense. This is basically machine readable code, important for assistive technologies like screen readers. One part of this is landmarks. Landmarks are sectioning containers, standard ways of designating sections for your page. These are basically your HTML5 elements like header, main, aside, footer, etc. 

The second is how the content is structured or the information architecture of your page. This is human readable information, there has to be an order to your content that makes sense. This includes headings, and creating a logical document outline.

**Things to watch for:**
* A4.1.1 - Parsing: The page must have a doctype (e.g. `<!doctype html>`) 
* A3.1.1 - Language of the page: The html tag needs need the lang attribute to meet A3.1.1 - language of the page which is a ISO 639-1 code.
  (en for English. [Full list ISO 639-1 Language](https://en.wikipedia.org/wiki/ISO_639-1))

  `<html lang="en">`

* A2.4.2 - Page Titled: Unique descriptive title that is different for every page.

  ` <title>Welcome to Accessible HTML!</title>`
  
* AA 1.4.4 - Resize Text: Set meta viewport to:

  ` <meta name="viewport" content="width=device-width, initial-scale=1.0, shrink-to-fit=no">`
* 1.4.1: Increase text up to 200% without losing readability or functionality. Text, images and controls cannot be cut off, nor do you want the text increase to cause any horizontal scrollbars. Use relative units for sizing your element, either use rem or ems.

* A 1.3.1 - Info and Relationships, A 2.4.a - Bypass Blocks: Use HTML5 landmark tags (e.g. header, main, footer, aside, nav). Use aria-label to label multiple page landmarks.

* A 2.4.6: Use headers (h1, h2, h3) to outline your page. Every Page should have only one h1 and should be the first element in your <main> section. Most screen reader users will navigate the page using headers, this is why it’s important to provide a logical outline for your content.

   Mac users can use **Apple's VoiceOver: Launch by pressing Cmd + F5**



### Example HTML of a Page

[Example Homepage](https://csholm22.github.io/web-accessibility-meeting-guidelines/Acme/index.html)

```html
        <!doctype html>
        <html lang="en">

        <head>
          <meta charset="utf-8" />
          <meta http-equiv="x-ua-compatible" content="ie=edge">
          <title>Welcome to Accessible HTML!</title>
          <meta name="viewport" content="width=device-width, initial-scale=1.0, shrink-to-fit=no">
          <meta name="description" content="We build and design the best sites!" />

          <link href="css/main.css" rel="stylesheet" />

        </head>

        <body>
          <header class="header">
            <a class="skip-link" href="#main">Skip to main</a>
            <div class="wrapper">
              <img class="header-logo" src="images/logo.png" alt="" />
              <span class="header-title">Accessible HTML!, is the best!</span>
              <form action="/search" method="POST" role="search">
                <label class="visuallyHidden visible@768" for="query">Search</label>
                <input id="query" type="search" />
                <button>Search</button>
              </form>
            </div>
            <button id="menu-trigger" type="button">Menu</button>
          </header>

          <nav id="main-nav" class="navigation" aria-label="site">
            <ul>
              <li><a href="index.html">Home</a></li>
              <li><a href="about.html">About</a></li>
              <li><a href="products.html">Products</a></li>
              <li><a href="services.html">Services</a></li>
              <li><a href="portfolio.html">Portfolio</a></li>
              <li><a href="contact.html">Contact</a></li>
            </ul>
          </nav>

          <div class="hero">
            <img src="images/home-header.png" width="1280" height="360" alt="Web design is home for us" />
          </div>

          <div id="wrapper">
            <main id="main" class="main" tabindex="-1">
              <h1>Welcome to Acme Web Design!</h1>
              <p>
                Accessible HTML makes the best web sites. There is nobody better. Please take the time to read about our awesome company.
              </p>

              <h2>How to make an awesome website</h2>
              <ol>
                <li>Find examples of other sites you like</li>
                <li>Gather any pictures or graphics you like</li>
                <li>Contact Acme Web Design</li>
                <li>Get an awesome domain name</li>
                <li>Get an awesome web host</li>
              </ol>

            </main>

            <aside class="sidebar">
              <nav class="navigation" aria-label="page">
                <ul>
                  <li><a href="link1.html">Sub Link 1</a></li>
                  <li><a href="link2.html">Sub Link 2</a></li>
                  <li><a href="link3.html">Sub Link 3</a></li>
                  <li><a href="link4.html">Sub Link 4</a></li>
                </ul>
              </nav>
            </aside>
          </div>

          <footer class="footer">
            <nav class="navigation" aria-label="site">
              <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="about.html">About</a></li>
                <li><a href="products.html">Products</a></li>
                <li><a href="services.html">Services</a></li>
                <li><a href="portfolio.html">Portfolio</a></li>
                <li><a href="contact.html">Contact</a></li>
              </ul>
            </nav>
            <p>Copyright 2016, All rights reserved.</p>
            <p>Best if viewed on my monitor</p>
            <p><a href="sitemap.html">Site Map</a></p>
          </footer>
          <script src="js/navigation.js"></script>
        </body>

        </html>
```

## Lists
**The three types of lists:**
* Ordered List `<ol>`
* Unordered List `<ul>`
* Description List `<dl>`

There isn't a specific requirement that calls for the use of lists, but they are part of meeting Level A 1.3.1 - Info and Relationships. Using lists and meeting this guideline is really dependent on the content you have, so you may not need them. Chances are though, you will.

### Example HTML of Lists 

[Example Services Page](https://csholm22.github.io/web-accessibility-meeting-guidelines/Acme/services.html)

``` HTML
      <h2>How to make an awesome website</h2>
      <ol>
        <li>Find examples of other sites you like</li>
        <li>Gather any pictures or graphics you like</li>
        <li>Contact Us</li>
        <li>Get an awesome domain name</li>
        <li>Get an awesome web host</li>
      </ol>


      <h2>List of services</h2>

      <ul>
        <li>Web Design</li>
        <li>Web Development</li>
        <li>Accessibility</li>
        <li>Search Engine Optimization</li>
        <li>Graphic/ Logo Design</li>
        <li>Copywriting</li>
        <li>Maintenance</li>
      </ul>

      <h2>Frequently Asked Questions</h2>

      <dl>
        <dt>Can you help me get a domain name?</dt>
        <dd>Yes, we can help you get a domain name.
          Read more on our <a href="products.html">products</a> page.
        </dd>
        <dt>Do you provide web hosting</dt>
        <dd>Yes, we have really awesome servers.
          <a href="products.html">Read more
            <span class="visuallyHidden"> on our products page</span></a>.
        </dd>
        <dt>Do you use semicolons in your Javascript</dt>
        <dd>Yes, if its good for Tim Berners-Lee then it's good for us</dd>
      </dl>
```

## Navigation and Skip Links

### Level AA guideline, 3.2.3 - Consistent Navigation. 
This guideline states that any navigation that is repeated across your site should also remain in the same order. Basically that means it should always be in the same spot and in the same order. 


### Level AA guideline, 2.4.5 - Multiple Ways. 
This guideline states that you need to provide more than one way to find pages in your site. And one way we can do this in the header is providing search functionality. If you don't have the capability of providing this functionality, you should provide a site map.

 ### Level AA guideline 3.2.4 - Consistent Identification. 
 This states that components that have the same functionality should be identified consistently. Just like consistent navigation, buttons and icons should be labeled the same if they are used for the same purpose. Using a search box as an example, the Submit button can't be labeled Search on one page and go on another, keep them the same.

 ### Level A guideline 2.4.4 - Link Purpose. 
 This guideline states that the purpose of each link can be determined by the link text alone. Basicaly, don't use words like Click Here ,Read More, Learn More. When using a screen reader, the user doesn't have any context to where this link will take them. Be descirptive on where the link will take them. If you really must hide the disciptive text for sighted users, use a span with a screen reader only css class.

 ```HTML
  <a href="products.html">Read more
            <span class="visuallyHidden"> on our products page</span></a>. 
 ```

**Angular Router Link Example**

```HTML
   <a role="button"
   (click)="checklistNavigation(oChecklistItem)"
   (keyup.enter)="checklistNavigation(oChecklistItem)"
   tabindex="0">
```


  ### Level A guideline, 2.4.1 - Bypass Blocks. 
  This guideline states that we provide a way to bypass blocks of content that are repeated across our pages.
  These users use the Tab key, and since most templates always has navigation at the top of the page it can get very frustrating to have to move past each one of those links just to get to the main content. For these users we provide a skip link. A skip link is the very first item on the page that is encountered. It is a link that will take them to the main content.

  ```HTML
<body>
  <header class="header">
    <a class="skip-link" href="#main">Skip to main</a>
    ...
  <main id="main" class="main" tabindex="-1">
      <h1>Services</h1>

  ```

## Tables
A table is used to display data like text, images, links, form fields, etc., in a structured format using rows and columns of cells. 

---

**Tables should not be used for layout**, this is not 1999.

---


### Things to keep in mind when structuring a table.
 
* **Table caption:** Used to display a title for the table.

* **Grouping elements for specific sections:** thead, tfoot, and tbody. These are also optional in most simple cases, but they can make more complex tables easier to read and style.






### Example HTML of Tables (Simple)

[Example Product Page](https://csholm22.github.io/web-accessibility-meeting-guidelines/Acme/products-alt.html)

```HTML

<h2>Bundles</h2>

      <table>
        <caption>Basic Bundle</caption>
        <thead>
          <tr>
            <th scope="col">Product</th>
            <th scope="col">Cost</th>
          </tr>
        </thead>
        <tfoot>
          <tr>
            <td>Cost (with discount)</td>
            <td>$699</td>
          </tr>
        </tfoot>
        <tbody>
          <tr>
            <td>Basic Web Server</td>
            <td>$199</td>
          </tr>
          <tr>
            <td>Basic Web Design</td>
            <td>$599</td>
          </tr>
        </tbody>
      </table>

      <table>
        <caption>Awesome Bundle</caption>
        <thead>
          <tr>
            <th scope="col">Product</th>
            <th scope="col">Cost</th>
          </tr>
        </thead>
        <tfoot>
          <tr>
            <td>Cost (with discount)</td>
            <td>$999</td>
          </tr>
        </tfoot>
        <tbody>
          <tr>
            <td>Awesome Web Server</td>
            <td>$299</td>
          </tr>
          <tr>
            <td>Awesome Web Design</td>
            <td>$799</td>
          </tr>
        </tbody>
      </table>

      <table>
        <caption>Bundle Upgrades</caption>
        <thead>
          <tr>
            <th scope="col">Product</th>
            <th scope="col">Cost</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Accessibility</td>
            <td>$299</td>
          </tr>
          <tr>
            <td>Search Engine Optimization</td>
            <td>$199</td>
          </tr>
          <tr>
            <td>Responsive (Mobile Friendly)</td>
            <td>$599</td>
          </tr>
        </tbody>
      </table>
```

### Example HTML of Tables (Complex)

[Example Product Page](https://csholm22.github.io/web-accessibility-meeting-guidelines/Acme/products.html)

```HTML
      <table>
        <caption>
          Bundles
          <span class="visuallyHidden">: This table has a list of bundles,
          which are collections of products and services. The first column
          is the product or service and the second column is the cost. Each
          bundle includes a total cost, including any discounts.</span>
        </caption>
        <thead>
          <tr>
            <th id="prod" scope="col">Product</th>
            <th id="cost" scope="col">Cost</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th id="basic" colspan="2" scope="colgroup">Basic Bundle</th>
          </tr>
          <tr>
            <td headers="basic prod">Basic Web Server</td>
            <td headers="basic cost">$199</td>
          </tr>
          <tr>
            <td headers="basic prod">Basic Web Design</td>
            <td headers="basic cost">$599</td>
          </tr>
          <tr>
            <td headers="basic">Cost (with discount)</td>
            <td headers="basic cost">$699</td>
          </tr>
        </tbody>
        <tbody>
          <tr>
            <th id="awesome" colspan="2" scope="colgroup">Awesome Bundle</th>
          </tr>
          <tr>
            <td headers="awesome prod">Awesome Web Server</td>
            <td headers="awesome cost">$299</td>
          </tr>
          <tr>
            <td headers="awesome prod">Awesome Web Design</td>
            <td headers="awesome cost">$799</td>
          </tr>
          <tr>
            <td headers="awesome">Cost (with discount)</td>
            <td headers="awesome cost">$999</td>
          </tr>
        </tbody>
      </table>
```


## Forms, Focus, and Color Contrast

Forms are one of the most common pitfalls for accessibility.

* inputs need to have proper labels.
  ```html
     <label for="fullname">
          Name (Required):
          <span class="error-message">Name cannot be empty</span>
        </label>
        <input id="fullname" name="fullname" type="text" required="">
  ```
* Placeholders
  * Placeholders should never be used in place of labels

  * Default browser placeholders are hard to see for users with low vision or users that have a level of colorblindness. 
  
  *  Light gray color against a white background has poor contrast. Level AA guideline 1.4.3 for Contrast states that visual presentation of text and images of text have a contrast ration of at least 4.5:1.

  *  Darkening placeholder text can lead some users will think that these fields are already prefilled, which can lead to confusion.
    
* Maintain proper color contrast throughout your site    
  * Foreground color stands out from the background color including:
    * links states (hover, focus) 
    * images and videos
    * other elements
  * Doesn't apply to disabled elements or logos
  *  Having proper color contrast not only affects low-vision users, but it could also be situational or environmental, such as the case when you're outside with your mobile phone and the screen gets washed out by the sun.

* If special format is required, like for dates or currencies, then you need to provide instructions. 

* When building your own interfaces you need to make sure that you provide the same level of accessibility that would be provided with native HTML elements, so your fancy widgets need to be just as accessible.

* Inputs and Labels should have a logical structure and groupings.

* Level A guideline 1.3.3 for Sensory Characteristics states that instructions provided for understanding and operating content do not rely solely on sensory characteristics of components such as shape, size, visual location, orientation, or sound. Basically, you can't use instructions that include things like the big rectangle or the red item to the right.

* All functionality of content is operable through a keyboard interface.
  * Level A guideline 2.1.2, which states that if a keyboard focus can be moved to a component of the page using a keyboard interface, then focus can be moved away from that component using only a keyboard interface. Keyboard traps can occur when scripting is used to either intercept or highjack keystrokes like tab or arrow keys.

*  For Level AA guideline 2.4.7 for Focus Visible make sure we provide some level of focus indication, to let the keyboard user know which element they're interacting with.

*  Level A guideline 1.4.1, basically states that color is not used as the only visual means of conveying information, indicating either action, prompting a response, or distinguishing a visual element.

***

    A red border to indicate the error is not very helpful for vision impaired users.

*** 

   Colorblind doesn't mean that you can't see colors, or that you see everything in grayscale, and red or green deficiency just means that you have a hard time distinguishing those colors from others.

* Level AA guideline 3.3.3 for Error Suggestion states that when possible, you should provide information on how to correct the error.


* Tabindex
  * should follow the visual order of elements on the screen, and the visual order of elements should match the DOM.

  *  The only acceptable values that should be used are -1 and 0.

      Setting tabindex higher than 0 will lead to unpredictable behavior, you will need to set a numbered tabindex for every element on the screen.

  * Tabindex of 0 will add the element to the natural tab order.
  
  *  Tabindex of -1 is focusable via JavaScript.


* Level AA guideline 3.3.4 for Error Prevention. This guideline basically states that any time a user is engaging in a legal, financial, or data action, you must allow a way to reverse that action, check the action before completing, and then providing a confirmation of the completed action. 

  Think of this as your typical shopping cart scenario where you can cancel your order during checkout, you're presented with a summary of items you're about to order, and finally a confirmation of a successful order. 
  
* Level A guideline 2.2.1 Timing Adjustable, which states that for each time limit that is set by the content, the user has the ability to turn off, adjust, or extend the time limit. 

  This applies to any forms with time limits to submit, or even automatically logging out due to inactivity. Users must be given at least 20 seconds in order to extend a time limit via a simple action like pressing any key.

  This guideline does not apply to time sensitive cases like auctions or reserved seats for events.

### Example HTML of a form

[Example Contact Page](https://csholm22.github.io/web-accessibility-meeting-guidelines/Acme/contact.html)


```html

        <section id="errors" aria-live="assertive" tabindex="-1"></section>

        <form id="contact" action="/contact.php" method="POST" novalidate>


            <label for="fullname" aria-live="assertive">
          Name (Required):
          <span class="error-message">Name cannot be empty</span>
        </label>
            <input id="fullname" name="fullname" type="text" required />

            <label for="email" aria-live="assertive">
          Email (Required):
          <span class="error-message">Email cannot be empty</span>
        </label>
            <input id="email" name="email" type="email" required />


            <label for="phone">Phone Number</label>
            <input id="phone" name="phone" type="tel" />

            <fieldset>
                <legend>Phone Number Type</legend>

                <label>
            <input type="radio" name="phone-type" value="home"> Home
          </label>

                <label>
            <input type="radio" name="phone-type" value="work"> Work
          </label>

                <label>
            <input type="radio" name="phone-type" value="cell"> Cell
          </label>
            </fieldset>

            <fieldset class="reset">
                <legend class="styled-legend">Address</legend>

                <label for="street">Street</label>
                <input id="street" name="street" type="text" />

                <label for="city">City</label>
                <input id="city" name="city" type="text" />

                <label for="state">State</label>
                <input id="state" name="state" type="text" />

                <label for="zip">Zip</label>
                <input id="zip" name="zip" type="text" />

            </fieldset>

            <label for="comments" aria-live="assertive">
          Comments (Required):
          <span class="error-message">Comments cannot be empty</span>
        </label>
            <textarea id="comments" name="comments" required></textarea>


            <label>
          <input type="checkbox" name="newsletter"> Subscribe to newsletter
        </label>

            <button type="submit">Submit</button>

        </form>
    </main>

    <script>
        var errors = document.getElementById('errors');
        var form = document.getElementById('contact');
        var required = Array.prototype.slice.call(form.querySelectorAll('[required]'));

        form.addEventListener('blur', function(e) {

            if (e.target.hasAttribute('required')) {
                validate(e.target);
            }

        }, true);

        form.addEventListener('submit', function(e) {
            e.preventDefault();
            var invalid = [];

            required.forEach(function(field) {

                if (validate(field)) {
                    invalid.push(field);
                }
            });

            if (invalid.length) {
                var list = '<h2>Errors</h2><ol id="error-list">';

                invalid.forEach(function(field) {
                    list += '<li><a href="#' + field.id + '">' +
                        field.previousElementSibling.querySelector('.error-message')
                        .textContent + '</a></li>';
                });

                list += '</ol>';

                errors.innerHTML = list;
                errors.focus();
            } else {
                errors.innerHTML = '';
            }
        });

        function validate(field) {

            var label = field.previousElementSibling;

            if (!field.value.length) {
                label.classList.add('is-invalid');
                field.setAttribute('aria-invalid', 'true');
                return true;
            } else if (field.hasAttribute('aria-invalid')) {
                label.classList.remove('is-invalid');
                field.removeAttribute('aria-invalid');
            }
        }
    </script>

```



  















