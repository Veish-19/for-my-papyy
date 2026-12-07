# Birthday Website 💌

A romantic one-page birthday website. It opens with a sealed envelope, then shows a love letter, a list of reasons you love her, a few promises, a garden of flowers she can tap for little wishes, and a birthday cake where she can blow out the candle and make a wish.

## What's included

- `birthday.html`: the whole website in one file (HTML, CSS and JavaScript together)
- `README.md`: this guide

No installation or build step is needed. The only external resources are two Google Fonts (Fraunces and Caveat), which need an internet connection to load. If they fail to load, the page falls back to standard fonts.

## Run it locally

Double-click `birthday.html` to open it in your browser.

## Customise it

Open `birthday.html` in any text editor (Notepad, VS Code, etc.).

### 1. Her name and your sign-off

Near the bottom of the file, in the `<script>` section, find:

```js
var NAME = "my love";
var FROM = "Yours, always";
```

Change `"my love"` to her name and `"Yours, always"` to something like `"Forever yours, Alex"`.

### 2. The "things I love about you" cards

In the same script section, edit the `REASONS` list. Each entry is `["Title", "Description"]`:

```js
["Your laugh", "It turns any bad day around within seconds..."],
```

You can add, remove or reorder entries.

### 3. The letter

Search for `A little letter` in the file. The three `<p>...</p>` paragraphs below it are the letter. Replace them with your own words, ideally with real memories and inside jokes.

### 4. The promises

Search for `My promises to you`. Each `<li>...</li>` is one promise.

### 5. The opening line and poem

Search for `Happy birthday to the love of my life` and `You are my favourite hello` to change the text at the top of the page.

### 6. The flowers

In the script section, find the `COLORS` and `WISHES` lists. Each flower has one colour and one wish, matched by position, so keep both lists the same length (9 by default). The wish appears when she taps that flower. To add more flowers, add an entry to both lists.

### 7. Colours

At the top of the file, in the `<style>` section, the colours are defined as variables (`--berry`, `--rose`, `--bg` and so on). Change the hex values to restyle the whole page.

## Put it online

To get a link you can send her:

1. **Netlify Drop**: go to https://app.netlify.com/drop and drag the `birthday.html` file in. For the best result, rename the file to `index.html` first.
2. **GitHub Pages**: create a repository, upload the file as `index.html`, then enable Pages in the repository settings.
3. **Vercel**: create a project and deploy a folder containing `index.html`.

You can also just send her the file directly. It works when opened on a phone or computer.

## Tips

- Open the page on your phone before sending it, since she will probably view it there.
- Tap through everything once: the envelope, every "things I love" card, and the candle.
- Schedule the message so she gets the link on the morning of 8 December.

Happy birthday to her! 🎂
