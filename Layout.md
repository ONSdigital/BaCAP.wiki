
## The source directory (src)
This contains all the source code required for the app. 

### Outline structure
The general structure is as follows: 

1. **The routes folder** outlining each individual route when browsing the website 
2. Within the routes folder we have **layout groupings**, as denoted by directories with parenthesis around them e.g. `(build)`
3. Each layout grouping has the individial route files as named in the app, e.g. `appurl.com/build` -> `src/routes/(main)/build/`
4. For each route directory we have a `+page.svelte` file. This contains the svelte code for the individual page which is couped with the `layout.js` and `layout.svelte` in its parent directory.

### Drive map
```shell
  12K   ┌── .DS_Store                           │         █ │   1%
 528K   ├── ons.css                             │       ███ │  23%
  12K   │ ┌── .DS_Store                         │      ░░░█ │   1%
 8.0K   │ │   ┌── centroid_utils.js             │      ░░░█ │   0%
 8.0K   │ │   ├── drawing_utils.js              │      ░░░█ │   0%
  20K   │ │   ├── +page.svelte                  │      ░░░█ │   1%
  48K   │ │ ┌─┴ draw                            │      ░░░█ │   2%
  12K   │ │ │ ┌── +page.svelte                  │      ░░░█ │   1%
  72K   │ │ │ ├── newtables.json                │      ░░░█ │   3%
 100K   │ │ ├─┴ build                           │      ░░░█ │   4%
 168K   │ ├─┴ (main)                            │      ░░░█ │   7%
 528K   │ │ ┌── ons.css                         │      ░███ │  23%
 548K   │ ├─┴ (embed)                           │      ░███ │  24%
 740K   ├─┴ routes                              │      ████ │  33%
  12K   │ ┌── .DS_Store                         │     ░░░░█ │   1%
  12K   │ ├── chart                             │     ░░░░█ │   1%
  12K   │ ├── topics.json                       │     ░░░░█ │   1%
  12K   │ │ ┌── custom_profiles_tables copy.json│     ░░░░█ │   1%
  24K   │ ├─┴ util                              │     ░░░░█ │   1%
  12K   │ │ ┌── Icon.svelte                     │     ░░░░█ │   1%
  56K   │ ├─┴ ui                                │     ░░░░█ │   2%
  16K   │ │   ┌── data.json                     │     ░░░░█ │   1%
  48K   │ │ ┌─┴ cards                           │     ░░░░█ │   2%
  72K   │ ├─┴ tables                            │     ░░░░█ │   3%
  76K   │ ├── examplehash.js                    │     ░░░░█ │   3%
  16K   │ │ ┌── old_layout.svelte               │     ░░░░█ │   1%
  32K   │ │ ├── Toolbar                         │     ░░░░█ │   1%
  36K   │ │ │ ┌── mapbox-gl.css                 │     ░░░░█ │   2%
  44K   │ │ ├─┴ css                             │     ░░░░█ │   2%
  92K   │ ├─┴ draw                              │     ░░░░█ │   4%
  12K   │ │ ┌── .DS_Store                       │     ░░░░█ │   1%
  40K   │ │ ├── partial                         │     ░░░░█ │   2%
 108K   │ ├─┴ layout                            │     ░░░░█ │   5%
 200K   │ ├── nomis_tables@1.json               │     ░░░░█ │   9%
 276K   │ ├── mapshaper.js                      │     ░░░██ │  12%
 972K   ├─┴ lib                                 │     █████ │  43%
 2.2M ┌─┴ .                                     │██████████ │ 100%
```
### Category list 
Relevant route documentation is directed under:
* [build](https://github.com/ONSvisual/BaCAP/wiki/build)  - where tables are selected
* [draw](https://github.com/ONSvisual/BaCAP/wiki/draw)  - where we draw our geographies
* [embed](https://github.com/ONSvisual/BaCAP/wiki/embed)  - the embeddable location
* [lib](https://github.com/ONSvisual/BaCAP/wiki/lib)  - global libraries for the app

## The Static folder
These are files which are needed globally for the site to run. 
_Files within this directory can be reached from the origin website following `/`._


```shell
 9.1M   │ ┌── oa21-data-v3.csv -- not used
 8.1M   │ ├── oa21-data-v4.csv -- optimised lat-lon csv
  13M   │ ├── distances.csv -- the distance file to each oa
  29M   │ ├── bundle.js.map -- bundle map
  60M   ├─┴ static
```
