# multi-page-website
## AI DEVELOPMENT LOG

Copilot Prompt 1:
Help me plan a three-page anime-inspired website (index.html, about.html, gallery.html) sharing one styles.css file and navigation menu.

Copilot Prompt 2:
Create a responsive card grid, hover effects, and an interactive energy meter for the anime site.

Copilot Prompt 3:
Build the home, world/lore, and spotlight gallery pages with consistent styling and working navigation links.

One problem I encountered:
Getting the CSS styles to show up in the browser preview and making the layout feel interactive and responsive across screen sizes.

How I fixed it:
Saved styles.css in the same folder with <link rel="stylesheet" href="styles.css"> in each HTML head, did a hard refresh (Ctrl + Shift + R), and tested resizing the port 8000 preview window.

One change I made myself without Copilot:
Changed an accent color/value on my own and refreshed the browser preview to verify the update.

1. How does your website move from one page to another?
The site uses <a> anchor tags in the navigation bar on each page to link directly to index.html, about.html, and gallery.html.

2. How does one CSS file control the appearance of all three pages?
Each HTML file includes <link rel="stylesheet" href="styles.css"> inside its <head>, so the rules in styles.css apply to every page.

3. Where did you use Flexbox or Grid?
I used Flexbox for the header/navigation layout and CSS Grid for the card sections so the cards arrange cleanly and adapt on narrower screens.