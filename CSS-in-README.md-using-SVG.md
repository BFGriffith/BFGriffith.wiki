* [style in README.md using CSS directly using this simple trick with SVG images](https://github.com/sindresorhus/css-in-readme-like-wat)
* [or check out this more detailed explanatory tutorial from Chris Coyier](https://css-tricks.com/custom-styles-in-github-readmes/)
> Even though GitHub Readme files (typically `./readme.md`) are Markdown, and although Markdown supports HTML, you can’t put `<style>` or `<script>` tags in them. (Well, you can, but they’ll just get stripped.) So you can’t apply custom CSS styles to these files… Or can you?

1) You can use SVG as an `<img src="./file.svg" alt="" />` (anywhere in GitHub markdown files).
2) When used that way, even stuff like CSS animations within them will play!
3) SVG has stuff like `<text>` for textual content, but also `<foreignObject>` for normal HTML content.
4) SVG supports `<style>` tags.
5) Your `readme.md` files on GitHub do support `<img>` with SVG sources.