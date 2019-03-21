Terms:

- **Accessibility**: being able to access something (implies disability)
- **Universal Access**: making sure everyone can use something (inclusive of all)
- **Inclusive design**: designing to covere the needs for everyone, keeping in mind any special situational, temporary, or permament accomodations
  - [Microsoft has an amazing document (PDF)](https://download.microsoft.com/download/B/0/D/B0D4BF87-09CE-4417-8F28-D60703D672ED/INCLUSIVE_TOOLKIT_MANUAL_FINAL.pdf) on this exact topic.

## Cockpit-related accessibility documents

- [Installing NVDA on Linux](https://github.com/cockpit-project/cockpit/wiki/Accessibility:-Installing-NVDA-on-Linux)
- [ChromeVox HowTo](https://github.com/cockpit-project/cockpit/wiki/Accessibility:-ChromeVox-HowTo) (easier to install & set up on Linux — but, caution: it's not what our users will be using)

## Resources

### Introduction

- [Accessibility Fundamentals with Rob Dodson](https://www.youtube.com/watch?v=z8xUCzToff8) (video)
- [MDN Accessibility overview](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_is_accessibility)
- ["Accessibility is hard" intro @ ALLY Project](https://a11yproject.com/about)

### Cheat sheet

- [ARIA Authoring Practices](https://www.w3.org/TR/wai-aria-practices-1.1/): A "cheat-sheet" reference to make sure widgets (both built-in and custom-made) are accessible.

### Articles

- [Simply Accessible articles](https://simplyaccessible.com/articles/)
- [Building an Open Source React Component: Why and How I Made `react-aria-menubutton`](http://davidtheclark.com/building-react-aria-menubutton/)

### Organizations 

- [The A11Y Project](https://a11yproject.com/): A community-driven effort to make web accessibility easier
- [WebAIM](https://webaim.org/): Non-profit to help make the web more accessible

### Screenreader survey results

- [WebAIM Screen Reader User Survey #7 Results](https://webaim.org/projects/screenreadersurvey7/)

### Section 508
[Section 508](https://www.hhs.gov/web/section-508/) is law in the USA, to ensure everyone can use something.

- HTML checklist:
  - [HHS section 508 checklist](https://www.hhs.gov/web/section-508/making-files-accessible/checklist/html/index.html)
  - [WebAIM section 508 checklist](https://webaim.org/standards/508/checklist)
  - [Section508.gov Accessibility improvement](https://section508.gov/content/build/website-accessibility-improvement)
- [Development Methodology for Section 508 Compliance](https://www.nasa.gov/accessibility/section508/508-files/trainingRes/256985main_Web_Application_Methodology.pdf) (pdf)

### Testing 

- [Testing accessibility with real people](https://medium.theuxblog.com/danger-testing-accessibility-with-real-people-4515f72db648)
- [Screen reader reliability tests @ PowerMapper](https://www.powermapper.com/tests/screen-readers/)

### HTML-specific resources

- [Tabindex](https://webaim.org/techniques/keyboard/tabindex)
  - summary: use 0 or -1, but nothing higher
- Skip link

#### ARIA

ARIA stands for _Accessible Rich Internet Applications_.

- [ARIA @ MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
- "First rule of ARIA club" is [to not use ARIA, unless there's no other way](https://www.w3.org/TR/using-aria/#rule1) (that is: if there's a semantic element that provides the feature, use that instead — it's much prefered and simpler than marking up everything with ARIA)
- [Landmarks](https://www.w3.org/TR/wai-aria-practices/examples/landmarks/HTML5.html)
- Articles
  - [Landmarks: HTML5 vs. ARIA](https://dequeuniversity.com/assets/html/jquery-summit/html5/slides/landmarks.html)
  - [AIRA tabs (danger!)](https://simplyaccessible.com/article/danger-aria-tabs/)
  - [Don’t Use ARIA Menu Roles for Site Nav](http://adrianroselli.com/2017/10/dont-use-aria-menu-roles-for-site-nav.html)
    - "A properly-coded web page navigation menu needs no ARIA. Once you add ARIA, however, you have put yourself on the hook to handle some complex interactions."
    - "Somehow many developers have come to the conclusion that a web page is inaccessible unless it uses ARIA. This is a combination of patterns that do not use semantic HTML, a misunderstanding of ARIA, and not having practical experience with assistive technology."
    - "Tutorials often get it wrong, such as the always useless W3 Schools in its Bootstrap documentation. Not that Bootstrap is off the hook, given that its 2.x documentation recommended menu roles and I still see that code copy-pasted into projects today."

### React

- [React documentation: Accessibility](https://reactjs.org/docs/accessibility.html)
- [Creating accessible React apps](https://medium.com/@svinkle/creating-accessible-react-apps-38dc1c2775cf)
- [Getting Started with Web Accessibility in React](https://blog.usejournal.com/getting-started-with-web-accessibility-in-react-9e591fdb0d52)

### Testing framework

- [aXe](https://www.axe-core.org/): "The Accessibility Engine"
- [Accessibility Developer Tools](https://github.com/GoogleChrome/accessibility-developer-tools) from Google

#### React-specific a11y testing

- [eslint-plugin-jsx-a11y](https://github.com/evcohen/eslint-plugin-jsx-a11y): Static AST checker for a11y rules on JSX elements
- [react-axe](https://github.com/dequelabs/react-axe): Accessibility auditing for React.js applications
- [react-a11y](https://github.com/reactjs/react-a11y): Identifies accessibility issues in your React.js elements
- [axe-webdriverjs](https://github.com/dequelabs/axe-webdriverjs): Provides a chainable aXe API for Selenium's WebDriverJS and automatically injects into all frames
  - [react-axe-webdriverjs-demo](https://github.com/marcysutton/react-axe-webdriverjs-demo): A demonstration of using axe-webdriverjs with a React application

### Browser add-ons

- aXe Extension: https://addons.mozilla.org/en-US/firefox/addon/axe-devtools/
- WAVE (WebAIM): https://addons.mozilla.org/en-US/firefox/addon/wave-accessibility-tool/
- Tota11y: Accessibility toolkit: https://addons.mozilla.org/en-US/firefox/addon/tota11y-accessibility-toolkit/
  - Based on Tota11y by Khan Academy: https://khan.github.io/tota11y/
- a11y.css: https://ffoodd.github.io/a11y.css/
  - There's a bookmarklet on the page, letting you run it like an add-on (sort of), instead of adding it on the dev site. Be sure to select "English", click "Generate", and then drag and drop the "Grab your bookmarklet" to your bookmarks (or bookmarks bar).


### Desktop screen reader

- Orca is included in GNOME
  - `speech-dispatcher-flite` adds a better voice for Orca (which is used once it's selected)
  - `orca -s` lets you configure Orca, including the voice used

### Web screen reader

- Epiphany (GNOME-Web) can use Orca
- Chrome has a plugin called [ChromeVox](https://chrome.google.com/webstore/detail/chromevox/kgejglhpjiefppelpmljglcjbhoiplfn?hl=en)