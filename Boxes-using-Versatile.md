The Utah State Archives uses a product called Versatile by Zasio to manage its Records Center boxes and related functionalities. AXAEM integrates with Versatile at the database level. This documentation will describe the AXAEM side. The Boxes and Files Menu provides options to view container information as held in Versatile without needing to log in directly to Versatile. It also provides access to older location data that was created decades ago before Versatile was in use. More recently, AXAEM has been developed with its own box inventory system. If using Versatile, the Boxes Menu looks like this:

![Boxes Menu](https://axaemarchives.utah.gov/community/axaem/files/boxes-tab1.jpg)

Click on the Boxes by Box (RCL)# option.

Enter a Versatile box number and click OK to view:

![Box Detail](https://axaemarchives.utah.gov/community/axaem/files/boxes-box-detail.jpg)

The metadata here reflects what is currently held in Versatile for this box, as a live view of that database record. Versatile data is not edited through AXAEM, so this information is read-only. The Sort By button offers the user to look up a box by a different field. Depending on the choice, it might take some time for the data to come up. Click Exit or Cancel to return to the Boxes Menu.

Click the Boxes by Series option:

![Boxes by Series](https://axaemarchives.utah.gov/community/axaem/files/boxes-boxesbyseries-link.jpg)

Provide a series number in the field given, then click OK or hit Enter to bring up a scrolling list:

![Boxes by Series](https://axaemarchives.utah.gov/community/axaem/files/boxes-boxesbyseries.jpg)

To view the detail about an individual box record, click the View Detail button.

![Box Detail 2](https://axaemarchives.utah.gov/community/axaem/files/boxes-detail2.jpg)

Click Exit or Cancel to return to the scrolling list. Note that scrolling lists can be navigated by hitting the Page Down key on the keyboard, or using the buttons on the scrollbar. Click the GoTo button to change the series being searched. Click Cancel to exit back to the menu.

Click the Boxes in ASRS button:

![Box in ASRS](https://axaemarchives.utah.gov/community/axaem/files/boxes-boxesinASRS-link.jpg)

Periodically, a snapshot of box data is copied from the server maintaining the robotic system in our permanent records room and uploaded to AXAEM for general staff use. It includes minimal metadata about the boxes, but does show which boxes have been inducted into the permanent records room, which facilitates the Records Center staff’s knowledge of where a particular item resides.

![Box in ASRS](https://axaemarchives.utah.gov/community/axaem/files/boxes-boxesinASRS.jpg)

Click Cancel to return to the menu.

Click on the Files by File # option:

![Files by File Link](https://axaemarchives.utah.gov/community/axaem/files/boxes-filesbyfile-link.jpg)

This option is similar to the Boxes by RCL number option, but refers to containers in Versatile that are considered “files”. Note that individual reels of microfilm fall into this category.

![Files by File Link](https://axaemarchives.utah.gov/community/axaem/files/boxes-filesbyfile.jpg)

Click View Detail to drill down to a specific file:

![Files Detail](https://axaemarchives.utah.gov/community/axaem/files/boxes-file-detail.jpg)

Click Cancel to return to the scrolling view, and Cancel again to return to the menu.

Click the Files by Series option and bring up a series:

![Files by Series](https://axaemarchives.utah.gov/community/axaem/files/boxes-filesbyseries.jpg)

To print the film located in the public area, click the associated button. The query asks for the record series ID, and the file room is pre-set:

![Files Print](https://axaemarchives.utah.gov/community/axaem/files/boxes-files-printfilminpublicarea-query.jpg)

The resulting PDF report totals the amount of film in that location:

![Files Print](https://axaemarchives.utah.gov/community/axaem/files/boxes-files-printfilminpublicarea-report.jpg)

The button to print film in staff area works similarly.

Click Cancel to return to the menu.

Click on the Update Box Totals by Agency option:

![Update Totals](https://axaemarchives.utah.gov/community/axaem/files/boxes-updatetotals-link.jpg)

This runs a process that counts all the boxes associated with an agency and displays the totals in Entity Input on the Resources tab:

![Entity Input](https://axaemarchives.utah.gov/community/axaem/files/boxes-entityinput-resources.jpg)

Click the Box Totals button to view:

![Entity Boxes](https://axaemarchives.utah.gov/community/axaem/files/boxes-entity-totalboxes.jpg)

Click Cancel and return to the menu.

Click on the Pull Requests from Web:

![Pull Requests](https://axaemarchives.utah.gov/community/axaem/files/boxes-pullrequests-link.jpg)

This used to be connected to a web form (file-request-appx.html, from 2011 /recordsmanagement/forms) that was in testing, allowing an agency to submit a pull request for a file and have it land directly in the database, where it could be linked to a specific agency, making searching for such requests easier. The project was never completed.

![Pull Requests](https://axaemarchives.utah.gov/community/axaem/files/boxes-pullrequests.jpg)

Click Cancel to return to the menu.

Click on Pull Request Agency Links:

![Pull Request Agencies](https://axaemarchives.utah.gov/community/axaem/files/boxes-pullrequestagencies-link.jpg)

![Pull Request Agencies](https://axaemarchives.utah.gov/community/axaem/files/boxes-pullrequestagencies.jpg)

This list was related to the above project that was never completed. It was to be used as a data lookup file when linking a particular pull to an agency, since pull requests are typically only done by a limited number of agencies, so using a limited list would be easier than linking to the master Agency file.

Click Cancel to return to the Boxes menu.

Click on the Versatile & APPX Series/Agency Comparison:

![Versatile Agency Compare](https://axaemarchives.utah.gov/community/axaem/files/boxes-versatileagency-link.jpg)

This brings up a table widget that shows the series as it exists in Versatile, the agency tied to that series record in Versatile, the agency tied to that series in AXAEM, and unique key value associated with the Versatile series record. The contents of the table widget can be copied into a spreadsheet for further data manipulation. The purpose of this information is to determine if series/agency links have become out of sync between the two databases. The data gets out of sync if someone updates a series to a new agency in AXAEM, or if a series is merged, and corresponding changes do not take place in Versatile. Note that some changes, such as series title and agency name, do get updated on the Versatile side automatically when the data changes in AXAEM; however, both series and agencies must be manually entered in Versatile, and they are connected together, so if a structural change happens such as a series moving to a new agency, that must be manually updated in Versatile.

![Versatile Agency Table](https://axaemarchives.utah.gov/community/axaem/files/boxes-versatileagency-table.jpg)

Click Cancel to return to the menu.

Fixing box problems in Versatile if the series and agency information is not current can be problematic. Boxes must be removed from a series before a series in Versatile can be deleted, but that interface does not clearly display which series record a container is attached to if there are two Versatile series records trying to represent a single series record in AXAEM (perhaps one where it is tied to the agency, and one where it is not). Therefore, in AXAEM, there is a screen that shows boxes by series and identifies the unique key value that Versatile has assigned to it (called the Auto Index number). Using this screen can help the user understand which box records need updating in Versatile, to connect to the correct series record.

Click on the Boxes by Series with Versatile ID option to view this information:

![Versatile Series Link](https://axaemarchives.utah.gov/community/axaem/files/boxes-versatileseries-link.jpg)

![Versatile Series Link](https://axaemarchives.utah.gov/community/axaem/files/boxes-versatileseries.jpg)

Click Cancel to return to the menu.

Click on the Print tab on the Boxes menu:

![Boxes Menu Print Tab](https://axaemarchives.utah.gov/community/axaem/files/boxes-tab3.jpg)

A variety of reports are available to assist users with box information.

The Box Inventory Report (PDF) is an item-by-item listing of each container in storage location order, for the purpose of doing box inventories and reconciling what is physically on the shelf with what is in the database. It provides this information:

![Boxes Inventory Report](https://axaemarchives.utah.gov/community/axaem/files/boxes-boxinventory-report.jpg)

The Boxes with Null Data fields produces a list of boxes that have null values if that condition is set in the query (click the field value, then click Value/Blank to search for a null condition). The default query searches only Records Center holdings (not Archives), where boxes are listed as inactive, meaning they have not been destroyed.

![Boxes with Null Data](https://axaemarchives.utah.gov/community/axaem/files/boxes-nulldata-query.jpg)

![Boxes with Null Data](https://axaemarchives.utah.gov/community/axaem/files/boxes-nulldata-report.jpg)

This is a text report, not PDF.

The Boxes Whose Create Date is Prior to To Date option runs just what it says it does. This is a text report, not PDF. Since the Creation Date is when the record is accessioned into the Records Center, it would be an error for the box contents to extend beyond that date.

![Boxes Whose Create Date](https://axaemarchives.utah.gov/community/axaem/files/boxes-createdatelessthan-report.jpg)

The Processed Boxes with Conservation Needs option gives the user the ability to search by several common conservation actions, as indicated in the Processed Boxes, Box Detail screen in Series Input.

![Conservation Needs](https://axaemarchives.utah.gov/community/axaem/files/boxes-processedconservation-report.jpg)

The Processed Boxes with Media option searches for containers listed in the Processed Boxes, Box Detail screen in Series Input where a certain media choice has been checked as being inside the container. It’s a way to keep track of some hidden media items in boxes.

![Processed Media](https://axaemarchives.utah.gov/community/axaem/files/boxes-processed-media-report.jpg)

The Box Counts in RC and ARC option reflect items in those Versatile storage rooms.

![Box Counts](https://axaemarchives.utah.gov/community/axaem/files/boxes-boxcounts-report.jpg)

The Box Counts by Series (in Excel) should produce a spreadsheet of series with box totals from the Records Center. [Bug report: the spreadsheet only has column headers, no data, due to looking for data in the old Decker Lake Records Center storage room instead of Clearfield.]

The Boxes by Series (in Excel) report brings up a spreadsheet:

![Boxes by Series](https://axaemarchives.utah.gov/community/axaem/files/boxes-boxesbyseries-report.jpg)

The Boxes Monthly Accession Count (in Excel) brings up a spreadsheet of boxes added to Versatile during a given time span (as provided in the query):

![Monthly Accession](https://axaemarchives.utah.gov/community/axaem/files/boxes-monthlyaccession-report.jpg)

The Boxes Added Per Department report brings up each box and a grand total for a given department based upon the query parameters. The default value for the box number value in the query should be changed to be the first box number added that month, if the report is intended for monthly reporting. This is a text report, not PDF.

![Added Per Dept](https://axaemarchives.utah.gov/community/axaem/files/boxes-addedperdept-report.jpg)

The Boxes by Date with Series and Agency (in Excel) results in a list of boxes with agency and series information included.

![Boxes by Date](https://axaemarchives.utah.gov/community/axaem/files/boxes-bydatewithseries-report.jpg)

The Box List By Agency & Series for Defunct Agencies report needs a query option set to look for closed-dated agencies, otherwise it will pull up non-defunct agency data. Set Value/Blank for the Dissolved Date. Also, the report is a text file not a PDF report.

![Boxes of Defunct](https://axaemarchives.utah.gov/community/axaem/files/boxes-defunctagencies-query.jpg)

![Boxes of Defunct](https://axaemarchives.utah.gov/community/axaem/files/boxes-defunctagencies-report.jpg)

The Box List By Agency & Series with Disposition Date report provides a list of all boxes belonging to a particular agency, broken down by series:

![Boxes List with Disposition](https://axaemarchives.utah.gov/community/axaem/files/boxes-dispositiondate-report.jpg)

