## Development goals

1. Improve the accessibility of the application UI to bring it in line with current Accessibility best practice. This required fundamental changes to the way the UI operates, for example moving all filtering options into a form (rather than using Javascript) to make them accessible to assistive technologies. It also required a review of the colour contrast of the site and the addition of keyboard navigation support to all interactive elements.
2. Remove any reliance on Javascript libraries (e.g. jQuery) and old components (jQuery UI, Infobubble) and replace with ES6 code to bring the code up to date and make it easier to maintain.
3. Recreate the application as a static, single-page web application to increase its responsiveness to user interactions and provide instant feedback.
4. Improve the UI by adding geolocation tools, sorting tools and additional filtering options.

These goals have been met in the [v0.1.0 release](https://github.com/uol-library/spacefinder-ui/releases/tag/v0.1.0)

## Changes made to the original application

* The major change is the decoupling of the application into User Interface and server-side components. Here, the data for all spaces is served as a single JSON file rather than using a data endpoint driven by a server-side application.
* This change impacts on the loading and behaviour of the UI, making filtering of spaces by facets more responsive (as all the data is already present in the UI).
* Other parts of the application which were originally driven by AJAX calls (the loading of templates) have been altered so all templates are preloaded into the UI.

## Impacts of these changes

The main impact is the facilitation of alternative service to feed the UI - this implementation uses Github Pages and Jekyll, and the editing of space data is being investigated using NetlifyCMS with these systems. 

* The initial load time for the application has been decreased - the Cambridge version loads ~8MB of resources whereas this version loads under 2MB. This is down to code optimisations and the removal of Javascript libraries.
* Rather than loading 35 spaces at a time, data for all spaces is loaded, which makes the map look much busier than it does in the live application.
* The loading of images for the UI has been optimised so only images which are in the viewport are loaded - others are laoded when they become visible.
* Functions for paging spaces and searching/filtering spaces have been decoupled from the server so they are more responsive in the UI.
* Some filters are mutually exclusive (noise levels for example) and have been made so in the UI.
* Data from the original app included some user-generated content and the ability for users to add tags to spaces - this has been removed.

## Additional Features

* The main purpose of this repository is to develop the UI of the application to make it accessible. List views, single space views and filtering controls have been changed enable this (maps are considered to be exempt). Colour contrast has been improved, and conformance with WAI-ARIA added.
* The ability to sort spaces alphabetically or by distance from the user (if geolocation services are enabled) has been added.
* The ability to search spaces by keyword and filter spaces by type have been added.
* User feedback in the list view to show which search terms or filters are used, and allow them to be removed, has been added.


 