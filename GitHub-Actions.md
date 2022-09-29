Concatenating space data
------------------------

Space data is stored in Spacefinder in a series of JSON files within the `spaces` directory. This is to enable editing of the space data using [NetlifyCMS](https://www.netlifycms.org/). The Spacefinder application loads data for the spaces as a single data file called `spaces.json` to optimise delivery of the data, so a GitHub action [concat-spacefinder-data](https://github.com/uol-library/spacefinder-ui/actions/workflows/concat.yml) was created to concatenate the data in the JSON files within the `spaces` directory to refresh this master data file. The action is manually triggered, and uses the `node.js` script `_scripts/concat.js` which is run using the command `npm run concat`.

After the new data file has been generated, the action commits any changes to the repository. I'm currently investigating the use of the [Git Auto Commit](https://github.com/marketplace/actions/git-auto-commit) action to further automate this process and guard against the action failing when no changes are made to the data.

Opening Hours Updates
---------------------

The Libraries in the University of Leeds publish a calendar of their opening hours in JSON format at:

https://library.leeds.ac.uk/opening-hours-calendar

This data feed is a JSON object containing opening hours which is updated regularly by library staff and drives the opening hours and calendar on the library website.

Data from this feed is used to update data for spaces within Spacefinder using a `node.js` script in `_scripts/updateLibraryOpening.js`. This script is called using `npm run updateOpening` and is used in GitHub Actions [update-library-opening-hours-manual](https://github.com/uol-library/spacefinder-ui/actions/workflows/updateOpeningManual.yml) (manually triggered) and [update-library-opening-hours-scheduled](https://github.com/uol-library/spacefinder-ui/actions/workflows/updateOpeningScheduled.yml) (triggered on a schedule at 4:30am every Monday).

The script looks for spaces whose `space_type` is set to "Library", then looks in the `building` field which contains either the library name or the "Worsley building" for the Health Sciences library. Existing opening hours are first compared with those in the existing data to see if they differ, and if they do, the opening hours are updated with data from the JSON feed.

The script will update opening times for the current week, starting on Monday. This is the reason why it is scheduled to run on Monday morning to update data in Spacefinder for the current week. The manually triggered action can be used in cases where opening hours are changed at short notice.

After the update, the action runs `npm run concat` which will concatenate the files and commit any changes to the repository (if any changes have been made).

Scheduled Tasks
---------------

Updates on space data can be scheduled by adding instructions to `_data/crontab.json`. This file contains jobs represented by JSON objects with a date (`d-m-yyyy`) and `updates` array.

Updates match spaces on whatever field is specified in the `match` property of an update, with the value given in the `term` property of the update. This way, multiple spaces can be matched to update them with the same information.

Updates can be carried out on a single field or multiple fields for each space matched - single fields use the properties `field` and `value`, multiple fields use the properties `fields` and `values` (which must be identically sized arrays).

```json
{
    "jobs": [
        {
            "date": "13-7-2022",
            "updates": [
                {
                    "match": "title",
                    "term": "Worsley Building - 11.006 (LIDA cluster)",
                    "field": "published",
                    "value": true
                }
            ]
        }
    ]
}
```
This example will publish the space with the title "Worsley Building - 11.006 (LIDA cluster)" on the 13th July 2022.

These tasks are enabled using the Github Action [cron-updates](https://github.com/uol-library/spacefinder-ui/actions/workflows/cronUpdates.yml) which calls the `node.js` script `_scripts/cron.js`, run using the command `npm run crontab`. This script loads the data file and performs any scheduled updates then runs `npm run concat` and commits any changes to the repository (if any changes have been made).
