---
title: Add Ons
parent: Customize
nav_order: 10
---

# CB Add Ons

CB Add Ons are small packages of files that can be pasted into a CB-CSV project to add additional functionality. 
These are typically libraries and includes to support additional object formats.

The "README" of each Add On will have instructions about how to add it to your CB-CSV project.

Current Add Ons:

- [cjk-search_cb-add-on](https://github.com/CollectionBuilder/cjk-search_cb-add-on) - provides layouts, scripts and a Jekyll plugin so that the search page and the browse page's filter box work for Chinese, Japanese and Korean text. The search index is built with the site and matches CJK text anywhere inside a field, treating old and new forms of kanji (and optionally Simplified and Traditional Chinese) as the same.
- [museum-theme_cb-add-on](https://github.com/CollectionBuilder/museum-theme_cb-add-on) - provides a theme for the whole site: a one-row header with the site name, menu and search box, a dark palette with an optional light/dark switch, and an optional home page layout with a large search box.
- [o3dv_cb-add-on](https://github.com/CollectionBuilder/o3dv_cb-add-on) - provides library and template files to add an [Online3DViewer](https://github.com/kovacsv/Online3DViewer) option into a CollectionBuilder-CSV project. It uses the o3dv library to allow embedding an interactive 3d model into pages in your collection project.
- [rti-viewer_cb-add-on](https://github.com/CollectionBuilder/rti-viewer_cb-add-on) - provides library and template files to add an RTI viewer option into a CollectionBuilder-CSV project. Reflectance Transformation Imaging (RTI) is an imaging technique used to reveal surface characteristics of 3d objects. RTI viewers allow users to change lighting angles and characteristics to explore the surface features and details. This add-on uses Relight and OpenLIME to allow displaying RTI items directly in your CollectionBuilder digital collection.
- [static-iiif_cb-add-on](https://github.com/CollectionBuilder/static-iiif_cb-add-on) - provides a Jekyll plugin, an item layout and a Universal Viewer include that make a IIIF Presentation 3 manifest for each item when the site is built, from the metadata CSV, with no image server. An optional rake task writes static IIIF Image API level 0 files for deep zoom.

For a step-by-step example that adds cjk-search, static-iiif and museum-theme to a new project with Chinese, Japanese and Korean materials, see the [CJK walkthrough]({{ '/docs/walkthroughs/cjk-walkthrough/' | relative_url }}).
