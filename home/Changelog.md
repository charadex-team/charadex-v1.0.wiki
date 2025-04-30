# v1.5.5 || Another Major Site Overhaul

- Complete rehaul of the JavaScript to be more modular.
- Hopefully fixed links - no more ugly extra slashes.
- Added ability to apply multiple ListJS filters.
- Added ability to filter out the gallery by URL parameters (there is no UI implementation for this yet.)
- Folders now use their own special `folder` property that's determined by your chosen key to prevent filters clashing.
- Profiles now use a universal `profileid` and `profilelink` instead of one of the original properties. (i.e. Profile links will look like ...charadex.com/masterlist.html?profile=CHA0001). Old links to profiles will still work by filtering out the gallery based on the property. (i.e. ?design=CHA0001 will bring users to the gallery but will only that specific design will show.)
- Ability to create grouped galleries - you'll be able to see these prominently on User Profiles. Their inventories are grouped and can be searched and filtered.
- User Profiles now have Owned Designs.
- The tags in the FAQs now work correctly and users will be able to click tags to bring them to other questions with the same tags.
- Rarities have pretty badges that you'll be able to change the colors to in the CSS.
- The index page lists have been overhauled a fair bit.
- Fixed the meta tags, I have no idea where I got property instead of name.
- Lots of other goodies, feel free to crack it open.

&nbsp;

&nbsp;

# v1.5.0 || Another Major Overhaul

**Sheet**
- I've simplified it down and am only using very few formulas to keep it from lagging at all.
- It has multiple new sheets for the site, including Inventory, Items, Traits, Prompts, FAQ, and Mods.
- Due to wanting to use Zapier to more easily fill out the sheet from Discord, I've opted for the sheet to be filled out top to bottom instead of vice versa.
- Images for MYOs are no longer automatically added, they'll need to be manually added.
- There's now an option to hide entries (on the site only).

**HTML/Site**
- Added the following pages:
    - **404** - custom 404 page, might only work on github pages
    - **Inventories** - for player inventories
    - **Items** - for item catalogue
    - **Masterlist** - index.html is no longer the masterlist
    - **Prompts** - for archiving prompts/events
    - **Species** - a blank page to use to explain your species
    - **Staff** - a page to list all your staff members
    - **Terms** - your Terms of Service page, already filled out with a very general TOS
    - **Traits** - for trait catalogue
    - **World** - a blank page to explain your species' world
    - **index.html** - this is now a nice front page that autofills with some info from above, like prompts and designs!
- I've gone ahead and added some fancy JS for the header and footer so you'll only have to edit them once and it'll change on all pages
- Added more meta tags
- Added meta image - it's the most popular size for meta images
- Added anti-ai scraping directives
- Updated some of the CSS to make the place cleaner

**Javascript**
- Has been separated and cleaned up to make it easier to edit and use.
- Reworded some areas for clarity - like param buttons are now faux folders
- Sheet array keys should now make it easier for you to add your own images and links to the dex
- There are now 2 different types of global Charadex functions - one for the gallery and cards and one just for the gallery
- Site configuration is located in a config.js file

There's a lot more but I forgot to write notes as a I went, gomen T v T

&nbsp;

&nbsp;

# v1.4.0 || My Third Eye Opens Slightly

- Another semi-complete remake.
- JS has been overhauled, and hopefully easier to read?
- Downgraded to Bootstrap 4.5 since it is the closest to Toyhou.se's current version.
- Added dropdown to sort by any column you specify. (Default: Design Type)
- Added dropdown to search specific columns (such as only searching owners or artists)
- Added prev/next links on single entry page for better navigation
- Can now log multiple species! Hooray!
- Fixed issue where Google Sheets would not output JSON with a header.
- Updated look for the site template.
- 'Softer' load in so it's not as jarring (shout out to all my light-sensitive besties out there, may your eyes prosper in these dark times)
- Added more CSS variables for even easier customization
- Reorganized the HTML a bit for better readability
- Died (again)

&nbsp;

&nbsp;

# v1.3.1 || Hotfix

- Sylueon patched the Google Sheet parser to parse the v4 API.

&nbsp;

&nbsp;

# v1.3.0 || Ultimate Edition

- Completely redid everything. Because I'm nuts.
- Switched to list.js instead of pagination.js.
- Added a nicer pagination and added the ability to search.
- Simplified the google sheet, hopefully this helps keeps older/slower computers from dying.
- HTML for the general masterlist and cards can now be edited in the HTML page, instead of in the JS.
- Added the ability to add more info!! Like traits and junk.
- Died.

&nbsp;

&nbsp;

# v1.2.0 || General Updates and QOL Fixes

- Consolidated the JS for the pages.
- Added single cards you can link to and get the info.
- Added loading page.
- YOU DO NOT NEED TO UPDATE THE INDEX FILE! Just the JS and CSS.
> All updates have been tested in major browsers, but I can't guarantee they'll work in lesser known browsers.

&nbsp;

&nbsp;

# v1.0.0 || Launch

- I didn't keep a changlog up to this point so this is where we will Begin.
- Added changelog