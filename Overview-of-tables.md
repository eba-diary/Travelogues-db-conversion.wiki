The three main tables are `publications`, `travelers`, and `contributions`. If you are simply editing publication or traveler information, you don't need to look at any tables other than these three.

**Important: You will never need to manually assign the `id` column of anything in these tables. They are automatically assigned.**

# publications
Each row in the `publications` table represents a publication, usually a book. Each have the following rows:
* `id` - An auto-assigned, unique ID number
* `title` - Publication title
* `travel_dates` - A human-readable string representing travel dates that the publication describes. The format mimics how travel dates appear in Kalfatovik.
* `travel_year_min` - **Can either be 3 or 4 digits long** depending on if you know the precise year of the start of travel. Can also be NULL if you just don't know. For example, you could put `1932` if you know travel started in 1932, or you could put `193` if you know it started in the 1930s but not which year. 
* `travel_year_max` - **Can only be 4 digits long.** Can also be NULL if you just don't know. This is the last travel year of the publication.
* `publisher` - Publisher of the publication
* `publication_place` - Place of publication
* `publication_date` - Date of publication. This column is text because one of the publications in Kalfatovik had a date range.
* `publisher_misc` - Any miscellaneous or uncategorized publication info
* `summary` - Summary of the publication
* `url` - **Do not put anything here.** Currently unassigned use. Carryover from when the DB was being converted from a spreadsheet. Will likely be used for TEI URLs when we figure out how that works.
* `iiif` - URL of the IIIF manifest file that can be given to an IIIF reader to display images of book pages.