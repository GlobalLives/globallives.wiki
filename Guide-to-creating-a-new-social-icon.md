1. Using https://pngtree.com find the icon you need.
2. Resize it to 16x16 and invert the colors in your image editor of choice.
3. Rename the image to "social-<a>.png" where <a> is a two letter abbreviation of the social media name.
4. Move the image into wp-content/themes/glp/img/.
5. Run sudo sass --watch src/sass/style.scss:css/style.min.css --style minified
6. Edit wp-content/themes/glp/src/sass/style.scss.
7. Upload the image and minified style.
8. Switch to the wordpress backend.
9. In the left bar click "appearance > menus."
10. View the menu, "Social Media Icons."
11. At the top of the screen click, "Screen Options."
12. Make sure, "CSS Classes," is checked under, "advanced options."
13. Add a new custom link in the left content bar.
14. Once it's in the menu add a custom class.
15. Save the menu.