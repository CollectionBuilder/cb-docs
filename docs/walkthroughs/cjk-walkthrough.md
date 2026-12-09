---
title: CJK Add-ons Walkthrough
parent: Walkthroughs
nav_order: 6
lazyload: true
---

# CJK search, static IIIF and a museum theme for CollectionBuilder: a short walkthrough

Satoru Nakamura (The University of Tokyo)


This walkthrough starts from a new CollectionBuilder-CSV (CB-CSV) project, loads a small collection of Chinese, Japanese and Korean materials, and adds three cb-add-ons, one at a time:

1. **CJK Search**: search that works for Chinese, Japanese and Korean text
2. **Static IIIF**: IIIF manifests made from the metadata CSV when the site is built, shown in Universal Viewer
3. **Museum Theme**: a new look for the whole site, with a light/dark switch

Each add-on only adds new files, and none of them needs a gem: the code they run at build time comes with them, in `_plugins/`. The few lines you change in CB-CSV's own files are listed in each step.
It takes about an hour. You should know the basics of CB-CSV: the metadata CSV, `_config.yml`, and building the site with Jekyll.

The sample data is the demo data of the [CB-multilingual](https://github.com/CollectionBuilder/cb-multilingual) template, the same items as [its demo site](https://collectionbuilder.github.io/cb-multilingual/): CB-CSV's own demo items (University of Idaho), 15 of them, and 11 items from the University of Tokyo Digital Archives.
The 11 Tokyo items have English titles and descriptions, and the original Chinese, Japanese and Korean text in their own columns.
Most of their images are on the university's IIIF server; two items have their images in the repository.


## 0. Setup

### 0-1. Create the project and get the files

You need Ruby, Bundler and Git, as for any CB-CSV project.
Use Ruby 3.1 or later (check with `ruby -v`).
The Ruby that comes with macOS (2.6) does not work; install a newer one, for example with Homebrew, and make sure it is the one on your PATH.

Create a new repository from the [CB-CSV template](https://github.com/CollectionBuilder/collectionbuilder-csv) on GitHub, here called `my-collection`.
This is the site you will build.

Next to it, get four more repositories.
You only copy files out of them; you do not work inside them.

- `cb-multilingual`: for the sample data. CB-CSV's own demo data is in English only, and CJK search needs Chinese, Japanese and Korean records. Step 0-2 copies the metadata CSV, two config CSVs and the images of two items (the images of the Idaho items are already in CB-CSV).
- The three add-ons: steps 1 to 3 copy their files.

```
git clone https://github.com/<your-account>/my-collection.git
git clone https://github.com/CollectionBuilder/cb-multilingual.git
git clone https://github.com/CollectionBuilder/cjk-search_cb-add-on.git
git clone https://github.com/CollectionBuilder/static-iiif_cb-add-on.git
git clone https://github.com/CollectionBuilder/museum-theme_cb-add-on.git
cd my-collection
```

(Instead of `git clone`, you can use "Code" > "Download ZIP" on each repository's page.)

### 0-2. Add the sample data

Copy the metadata, two config CSVs and the two local items' images:

```
cp ../cb-multilingual/_data/demo-multilingual-metadata.csv _data/
cp ../cb-multilingual/_data/config-search.csv ../cb-multilingual/_data/config-metadata.csv _data/
cp ../cb-multilingual/objects/local_*.jpg objects/
cp ../cb-multilingual/objects/small/local_* objects/small/
cp ../cb-multilingual/objects/thumbs/local_* objects/thumbs/
```

The two config CSVs replace CB-CSV's own. They differ from them only by rows for the sample data's extra columns:

- `config-search.csv`: `title_original` (indexed and shown in results), `alternative` and `description_original` (indexed, not shown)
- `config-metadata.csv`: the same three, and `holding` (the holding institution), shown on the item pages

In `_config.yml`, change the metadata file (and, if you like, `title` and `tagline`):

```yaml
metadata: demo-multilingual-metadata
```

In `_data/theme.yml`, change the featured image to an item of the new data:

```yaml
featured-image: agri_627f6b5d
```

About the sample data (`docs/cjk_test_collection.md` in cb-multilingual has more on the 11 Tokyo items):

| Group | Items | Language | Original text |
|---|---|---|---|
| University of Idaho (CB-CSV's demo) | 15 | English | none; CB-CSV's demo items as they are, covering its item page layouts |
| Veritable Records of the Joseon Dynasty | 1 | Classical Chinese | title in Japanese new forms (実録) |
| Ogura Collection | 3 | Korean | Hangul and Chinese characters; Hangul readings in `alternative` |
| Agricultural and Life Sciences Library | 7 | Japanese | old and new forms side by side (圖 / 図) |

- Of the 11 Tokyo items, 9 have in their `manifest` column the URL of a manifest on the University of Tokyo's server.
- The other two have no manifest. Their images are in `objects/`: a single-image map (`local_chokanzu`) and a book of three images (`local_gunpo09`, with three child rows). Step 2 makes manifests for these two.
- `display_template` is already `iiif` for the 11 Tokyo items. Until step 2, CB-CSV does not have this layout: the build prints a notice and uses its plain item page.
- Rights: the Veritable Records are free to reuse (General Library, The University of Tokyo); the other Tokyo items are CC BY 4.0. The `rights` and `rightsstatement` columns say which.

### 0-3. Check that it runs

```
bundle install
bundle exec jekyll s
```

Open http://localhost:4000/ and the browse page lists 26 items (15 from Idaho and 11 from Tokyo).
(The log says `http://127.0.0.1:4000`; it is the same server. Use `localhost`, which step 2 needs.)

The log shows one notice, which can be ignored:
`Notice cb_page_gen: could not find layout(s) item/iiif`: the sample data asks for a layout that step 2 adds. Until then the items use the normal item page.

The images come from the university's IIIF server, which can be slow: thumbnails may take several seconds to appear.

The home page looks like this: CB-CSV's own look, with a plate of lilies as the featured image.

{% include feature/image.html img="cjk-walkthrough-00-start-home.png" alt="CB-CSV home page with the sample data" border=true %}

Now type 実録 ("veritable records") in the search box.
**You get 0 results**, although one title contains exactly these two characters. (An English word such as `Veritable` finds the same item.) That is the first thing we fix.

{% include feature/image.html img="cjk-walkthrough-01-start-search.png" alt="Stock CB-CSV search: 0 results for 実録" border=true %}

## 1. CJK Search

CB-CSV's search page uses lunr.js with its English settings. lunr trims every character that is not a Latin letter or digit from the ends of each word, so a query in kanji, kana or Hangul becomes empty.
The add-on builds its own search index when the site is built and matches CJK text anywhere inside a field. Old and new forms of kanji (圖 / 図), hiragana and katakana, and (optionally) Simplified Chinese queries are treated as the same.
The work is done by a copy of the [cjk_index](https://github.com/nakamura196/cjk_index) gem's Jekyll plugin, which comes with the add-on in `_plugins/cjk_index/`. The `Gemfile` does not change.

### Steps

1. Copy the add-on into the project. The files have new names, and `--ignore-existing` makes sure nothing in your project is overwritten:

   ```
   rsync -a --ignore-existing --exclude .git --exclude /.github --exclude '/README*' --exclude /CLAUDE.md --exclude /LICENSE ../cjk-search_cb-add-on/ ./
   ```

   This adds two layouts (`search-cjk`, `browse-cjk`), their scripts, and the plugin in `_plugins/cjk_index/`.
   (The `/` in `'/README*'` keeps the plugin's own `_plugins/cjk_index/README.md`, which names the version it was copied from.)
   (`/.github` holds the add-on's own checks, which your project does not need.)

2. Add to the end of `_config.yml`:

   ```yaml
   # CJK search: also match Simplified Chinese queries (cjk-search_cb-add-on)
   cjk_index:
     variants: [ja, zh-safe]
   ```

   Without this block the plugin uses `variants: [ja]` (old and new forms of kanji treated as the same), which is enough for a Japanese collection.
   `zh-safe` adds Simplified Chinese: 图谱 finds 圖譜 and 図譜. It leaves out the pairs that are different characters in Japanese (後 / 后), so Japanese titles do not get false matches.
   This is the setting of the CB-multilingual template too.

3. Switch the two pages to the new layouts:
   - `pages/search.md`: `layout: search` → `layout: search-cjk`
   - `pages/browse.md`: `layout: browse` → `layout: browse-cjk`

4. Stop the server (Ctrl-C) and run `bundle exec jekyll s` again. A new plugin and changes to `_config.yml` are read only at start.
   If you open the search page before restarting, the log shows `ERROR '/assets/cjk-index/cjk-index.js' not found.`: the index does not exist yet. It goes away after the restart.

### Check

The build log shows `cjk_index: assets/cjk-index/search.json (51 documents)` (26 items and 25 child rows). On the search page:

| Query | Results | Why |
|---|---|---|
| 実録 | 1 | as written in the `title_original` column |
| 實錄 | 1 | the traditional forms find the Japanese new forms |
| 図譜 | 5 | finds 圖譜 and 図譜 in three titles, and 図譜 in two Japanese descriptions (`description_original`) |
| 图谱 | 5 | Simplified Chinese (`zh-safe`); the same five |
| 鳥瞰図 | 1 | finds 鳥瞰圖 |
| 帝国大学 | 2 | finds 帝國大學 in two titles |
| 小学 | 1 | finds 小學 in 소학언초[小學諺抄] |
| 소학 | 1 | Hangul; finds 소학언초 in the same item |
| 중용 | 1 | Hangul; finds the reading 중용언해 in the `alternative` column of 中庸諺解 |

The filter box on the browse page follows the same rules.

実録 now finds the item, with the match marked in the original title.

{% include feature/image.html img="cjk-walkthrough-10-cjk-search.png" alt="After adding CJK Search: 1 result for 実録" border=true %}

図譜 also finds the titles written 圖譜.

{% include feature/image.html img="cjk-walkthrough-11-cjk-search-zuhu.png" alt="図譜 finds 圖譜" border=true %}

### Notes

- **`zh-safe` does not merge every pair.** 实录 (Simplified) finds nothing here: its first character becomes the Japanese form 実, but 录 / 録 is one of the pairs `zh-safe` leaves out. For a Chinese collection, use `variants: [ja, zh]` or `[zh]`, which merge all Traditional and Simplified pairs (and also some characters that are different in Japanese).
- **Readings are not guessed.** とうきょう does not find 東京, and 중용 does not find 中庸. The sample data puts Hangul readings in the `alternative` column, marked `index` `true` and `display` `false` in `config-search.csv`; the same works for kana or romanization.
- The title of one Ogura item (`ogura_4e4d1e44`) contains characters for archaic Hangul stored in the Unicode Private Use Area, as in the source data. They show as boxes in most fonts and cannot be searched.
- The add-on's README has a section on preparing CJK metadata and on the limits.

## 2. Static IIIF

A IIIF manifest lets any IIIF viewer or tool open an item from one URL.
This add-on makes a manifest for each item that has images in `objects/`, when the site is built, from the metadata CSV you already have. No image server and no new CSV columns are needed. The work is done by a copy of the [static_iiif](https://github.com/nakamura196/static_iiif) library, which comes with the add-on in `_plugins/static_iiif/`. Again, the `Gemfile` does not change.

### Steps

1. Copy the add-on:

   ```
   rsync -a --ignore-existing --exclude .git --exclude /.github --exclude '/README*' --exclude /CLAUDE.md --exclude /LICENSE ../static-iiif_cb-add-on/ ./
   ```

   This adds the item layout `iiif` (`_layouts/item/iiif.html`), a Universal Viewer include (`_includes/feature/iiif-viewer.html`), the library in `_plugins/static_iiif/` and an optional rake task (`rakelib/generate_iiif.rake`).

2. Restart the server.

   No `_config.yml` edit is needed: on a CB-CSV site, the plugin takes the description, the rights statement, the item page URL and the site's details from CB-CSV's own settings.

### Check

- The `Notice ... item/iiif` from step 0 is gone.
- http://localhost:4000/iiif/3/local_gunpo09/manifest.json is a manifest with three canvases, one per child row, in CSV order.
- The item page http://localhost:4000/items/local_gunpo09.html shows the book in Universal Viewer. Under the viewer are a link to the manifest and a button to open it in Mirador.
- The Tokyo items with a `manifest` column (the other 9) use the same layout, with the university's manifest.
- Four of the Idaho items, those with an image in `objects/` (such as `demo_001`), get a manifest too. Their item pages do not change, as their `display_template` is not `iiif`.

{% include feature/image.html img="cjk-walkthrough-20-iiif-item.png" alt="Item page of local_gunpo09: the three-page book in Universal Viewer" border=true %}

Open the site at `localhost`, not `127.0.0.1`. The manifests carry the site's full address, and `jekyll s` uses `http://localhost:4000`.

The university's server refuses manifest requests from pages on `localhost` (it answers 403 Forbidden), so locally Universal Viewer shows an error for the other 9 items. They work on the published site. To see them locally too, add this line right after `<meta charset="utf-8">` in `_includes/head/head.html` (it only applies to `jekyll s`):

{% raw %}
```liquid
{% if jekyll.environment == "development" %}<meta name="referrer" content="no-referrer">{% endif %}
```
{% endraw %}

### Zoom into large images (optional)

The map `local_chokanzu` is 6000 × 4207 px. Without this step the viewer loads the whole image. With the libvips command-line tools installed (`brew install vips` on macOS, `apt-get install libvips-tools` on Ubuntu):

```
bundle exec rake generate_iiif
```

For each image in `objects/` that is listed in the metadata CSV's `object_location` column, it writes IIIF Image API level 0 files (a few fixed sizes, and tiles for images over 4000 px) to `objects/iiif/3/<name>/` (images not in the CSV are skipped). Here it makes eight folders, 9.4 MB in all: for the four images of the two Tokyo items (tiles for the map, and five sizes for each page of the book) and for four images of the Idaho items. Commit them (see step 5 about `.gitignore`). The manifests use them on the next build.

### Notes

- **Edit the CSV, never the manifests.** They are rewritten at every build.
- **Set `url` in `_config.yml` before you publish**, so the manifests carry the public address.
- Images that are already on another IIIF server can be used too (their `info.json` URL in `object_location`, then `bundle exec rake iiif_sizes`); see the add-on's README.

## 3. Museum Theme

The add-on gives the whole site a new look: white and navy, with the site name, the menu and the search box in a one-row header.
It has a dark palette too, and an optional light/dark switch.
The styles work through Bootstrap's CSS variables, so CB-CSV's own pages follow without changes to their templates.

### Steps

1. Copy the add-on:

   ```
   rsync -a --ignore-existing --exclude .git --exclude /.github --exclude '/README*' --exclude /CLAUDE.md --exclude /LICENSE --exclude /MUSEUM-THEME.md ../museum-theme_cb-add-on/ ./
   ```

2. A theme changes every page, so it needs a few lines in three of CB-CSV's files:

   - `_sass/_custom.scss`, at the end:

     ```scss
     @use "museum";
     @use "modern";
     ```

   - `_includes/head/head.html`, on a new line right after `<meta charset="utf-8">`:

     {% raw %}
     ```liquid
     {% include head/color-mode.html %}
     ```
     {% endraw %}

   - `_layouts/default.html`: replace

     {% raw %}
     ```liquid
         {% include collection-banner.html %}
         {% include collection-nav.html %}
     ```
     {% endraw %}

     with

     {% raw %}
     ```liquid
         {% include museum-header.html %}
     ```
     {% endraw %}

3. Add to `_data/theme.yml`:

   ```yaml
   color-mode-toggle: true # light/dark switch in the menu
   ```

   The theme picks its fonts from the page language (`<html lang>`). This site is in English, so nothing changes; for a site in Japanese, set `lang: ja` in `_config.yml`.
   For web fonts, set `font-cdn` in the same file (see the add-on's README). Without it, the system fonts are used, which is fine for the CJK text here.

4. Optional: a museum-style home page. In `pages/index.md`, change the front matter to:

   ```yaml
   ---
   layout: home-museum
   title: Home
   permalink: /
   banner-featured-image: true
   search-examples:
     - 實錄
     - 図譜
     - 소학
   ---
   ```

   The page shows a large search box with the example queries, and a grid of the items.

   {% include feature/image.html img="cjk-walkthrough-32-modern-home-museum.png" alt="The home page with the home-museum layout" border=true %}

5. Restart the server.

### Check

- The header is one row: site name, menu, search box, and a moon button. Click it: the page turns dark, and stays dark after a reload.
- A Grid / List view switch appears at the top right of the Browse and Search pages.
- The search and browse pages from step 1 and the viewer from step 2 follow the theme.

The browse page:

{% include feature/image.html img="cjk-walkthrough-30-modern-browse.png" alt="The browse page with the theme" border=true %}

After clicking the moon button:

{% include feature/image.html img="cjk-walkthrough-31-modern-dark.png" alt="Dark colours" border=true %}

An item page. The viewer from step 2 sits inside the same look.

{% include feature/image.html img="cjk-walkthrough-33-modern-item.png" alt="An item page with the theme" border=true %}

To remove the theme, undo the edits in step 2.

## 4. More than one language

The site you have built is in one language: an English interface, with English titles and the original CJK text beside them.
To build the same collection in several interface languages (for example English at `/` and Japanese at `/ja/`) from one repository, start from the [CB-multilingual](https://github.com/CollectionBuilder/cb-multilingual) template instead of CB-CSV.
It is built on CB-CSV, keeps the interface text in one file per language (`_data/locale/<lang>.yml`), and already includes the three add-ons of this walkthrough. The sample data of step 0-2 is its demo data; its `docs/localization.md` explains how to add a language.

## 5. Publishing on GitHub Pages

GitHub Pages' "Deploy from a branch" build runs only a small set of approved plugins.
CB-CSV relies on its own plugins (in `_plugins/`, such as `cb_page_gen`, which makes the item pages) even without any add-on, so that build cannot make the item pages of a plain CB-CSV site either (as CB-CSV's `docs/plugins.md` notes).
So build the site with GitHub Actions. The add-ons' plugins are in `_plugins/` too, and run in the same build.
(You can also run `bundle exec jekyll build` locally and put the resulting `_site/` on any web server.)

1. In `_config.yml`, set `url` and `baseurl`, for example:

   ```yaml
   url: https://<your-account>.github.io
   baseurl: /my-collection
   ```

2. CB-CSV's `.gitignore` ignores `objects/`, so the images of the two items copied in step 0-2 (and the files of `rake generate_iiif`) would not be committed, and the published site would miss them, as well as the images of the Idaho items. Delete the line `objects/` from `.gitignore` (the comment above it says so too), then check with `git status` that `objects/local_chokanzu.jpg` is listed.

3. In the repository's Settings → Pages, set Source to "GitHub Actions".

4. Add `.github/workflows/pages.yml`:

   {% raw %}
   ```yaml
   name: Deploy to GitHub Pages
   on:
     push:
       branches: [main]
     workflow_dispatch:
   permissions:
     contents: read
     pages: write
     id-token: write
   concurrency:
     group: pages
     cancel-in-progress: false
   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
         - uses: ruby/setup-ruby@13841a643d859a0b8166ebb0211afbf488121be4 # v1.346.0
           with:
             ruby-version: "3.3"
             bundler-cache: true
         - uses: actions/configure-pages@45bfe0192ca1faeb007ade9deae92b16b8254a0d # v6.0.0
         - run: bundle exec jekyll build
           env:
             JEKYLL_ENV: production
         - uses: actions/upload-pages-artifact@fc324d3547104276b827a68afc52ff2a11cc49c9 # v5.0.0
     deploy:
       needs: build
       runs-on: ubuntu-latest
       environment:
         name: github-pages
         url: ${{ steps.deployment.outputs.page_url }}
       steps:
         - id: deployment
           uses: actions/deploy-pages@368f82528645a54fb793d4d04e342629a3f51346 # v5.0.1
   ```
   {% endraw %}

   The actions are pinned to commit SHAs rather than version tags, because a tag can later be moved to different code.

5. Commit and push. When the workflow has finished, open `https://<your-account>.github.io/my-collection/`, and check the search, an item page with the viewer, and the light/dark switch.

Notes:

- `JEKYLL_ENV: production` writes the level 0 image files of step 2 as real files rather than links.
- Tiles add many files. GitHub Pages sites can be up to 1 GB; measure with `du -shL _site` after a production build (this site: 47 MB with the tiles).

## Where to go next

- Each add-on's README: all the options, how to prepare CJK metadata, how to make your own theme.
- [CB-multilingual](https://github.com/CollectionBuilder/cb-multilingual) ([site](https://collectionbuilder.github.io/cb-multilingual/)): the same add-ons in a template with several interface languages.
- The plugins in `_plugins/cjk_index/` and `_plugins/static_iiif/`, and the theme files, are copies. Send fixes to their own repositories ([cjk_index](https://github.com/nakamura196/cjk_index), [static_iiif](https://github.com/nakamura196/static_iiif), [cb-museum-theme](https://github.com/nakamura196/cb-museum-theme)); each add-on's README explains how to update the copies.

Text: CC BY-SA 4.0. Code examples: MIT.
