The Catalog Menu brings together many disparate functions that are related to describing records and producing a catalog output. The Merge Record Series function is described in a separate document.

![Catalog Menu](https://archives.utah.gov/community/axaem/files/catalog-tab1.jpg)

Click Browsing Subjects for Finding Aid.

![Browsing Subjects Link](https://archives.utah.gov/community/axaem/files/catalog-browsingsubjects-link.jpg)

![Browsing Subjects](https://archives.utah.gov/community/axaem/files/catalog-browsingsubjects.jpg)

Browsing subjects are part of a local initiative among Utah archival institutions to come up with some common terms to be used within finding aids. This is where the “authority file” of these terms are stored, providing data lookup values when interacting with series. These terms are two-tiered: broad and narrow. The broad terms currently consist of:
* Agriculture and Natural Resources
* Arts, Humanities, and Social Sciences
* Business, Industry, Labor, and Commerce
* Education
* Environment and Conservation
* Immigration and American Expansion
* Politics, Government, and Law
* Science, Technology, and Health
* Social Life and Customs
* Religion
* Material Types

Users may apply terms at either the broad or narrow level. Click Sub-Categories. Some narrower terms associated with the Agriculture and Natural Resources option include:
* Agriculture
* Fisheries and Wildlife
* Forestry and Logging
* Mines and Mineral Resources
* Ranching
* Water and Water Rights

![Browsing Subjects Specific](https://archives.utah.gov/community/axaem/files/catalog-browsingspecific.jpg)

Click Cancel to return to the previous screen. Click Cancel again to return to the Catalog Menu.

Click Catalog Control Fields.

![Control Fields](https://archives.utah.gov/community/axaem/files/catalog-controlfields-link.jpg)

![Control Fields](https://archives.utah.gov/community/axaem/files/catalog-controlfields.jpg)

These field elements are used in catalog output. Only three fields from this screen appear to be used anywhere in the code. The RLIN Identification Code is used when creating the catalog record as part of the master file ID. And the Last Converted series and How Many To Convert fields are also used when updating the catalog work file from the live series data. The remaining field appear to be obsolete. Click Cancel in the toolbar to return to the Catalog Menu.

Click Convert All Agencies to Catalog.

![Convert Agencies Link](https://archives.utah.gov/community/axaem/files/catalog-convertagencies-link.jpg)

![Convert Agencies](https://archives.utah.gov/community/axaem/files/catalog-convertagencies.jpg)

This process produces a catalog work file containing agency records that can be uploaded into a MARC-based cataloging system. It will cycle through as many agencies as contained in the How Many Agencies to Convert field, and will keep track of the last agency number converted. To run the conversion, click OK.

Click Convert Many Series to Catalog.

![Convert Series Link](https://archives.utah.gov/community/axaem/files/catalog-convertseries-link.jpg)

![Convert Series](https://archives.utah.gov/community/axaem/files/catalog-convertseries.jpg)

This process takes the live data from a series, and converts it to a catalog work file, which can then be uploaded into a MARC-catalog system. Click Convert.

Click Records in the Catalog.

![Records in Catalog Link](https://archives.utah.gov/community/axaem/files/catalog-recordsincatalog-link.jpg)

![Records in Catalog](https://archives.utah.gov/community/axaem/files/catalog-marcrecords.jpg)

This screen provides a view of all the records in the catalog work file, including agency records. Note that the resulting catalog record in relation to an agency appears to treat the agency as if it were a bibliographic record, rather than an authority file. Select a record, then click Leader Record.

![MARC Header](https://archives.utah.gov/community/axaem/files/catalog-marcheader.jpg)

Some of the values here could be adapted for the values needed in an authority record, but other values for additional positions in the leader record would need to be defined.

Current MARC leader records require:

![MARC Leader Rules](https://archives.utah.gov/community/axaem/files/catalog-marcleaderrules.jpg)

Click OK or Cancel to return to the previous screen. Click 001 and 003 Records.

![MARC 001 and 003](https://archives.utah.gov/community/axaem/files/catalog-marc001.jpg)

These fields correspond with the 001, 003, and 005 MARC fields. Click Cancel to return to the previous screen. Click 008 Record.

![MARC 008](https://archives.utah.gov/community/axaem/files/catalog-marc008.jpg)

These fields are describing the needs for a bibliographic record in the 008 field, not an agency authority file. Agencies would instead need:

![MARC 008 Rules](https://archives.utah.gov/community/axaem/files/catalog-marc008rules.jpg)

Click Cancel to return to the previous screen. Click Directory.

![MARC Fields](https://archives.utah.gov/community/axaem/files/catalog-marcfields.jpg)

This screen scrolls through all of the MARC tags that are included for this record. To see further information on a tag, select a row and click Full Text.

![MARC File Text](https://archives.utah.gov/community/axaem/files/catalog-marcfiletext.jpg)

Click Cancel to return to the previous screen. Click another row and then click Subfield Breakdown.

![MARC Subfields](https://archives.utah.gov/community/axaem/files/catalog-marcsubfields.jpg)

Each subfield piece is recorded in its own row. Click The Rest of the Text.

![MARC Subfields](https://archives.utah.gov/community/axaem/files/catalog-marcrestoftext.jpg)

If the field length of the subfield is not long enough to contain the necessary text, type the remainder here. Press Enter to save your changes or click Cancel in the toolbar to return to the previous screen. [Bug report: the old version of this screen is linked to the input process instead of the newer RLN MARCSUBM BROWN.]

Click Indicators on the MARC Directory screen.

![MARC Indicators](https://archives.utah.gov/community/axaem/files/catalog-marcindicators.jpg)

Click Cancel again to return to the Catalog Menu. Click Subject Authority File.

![MARC Subject Authority](https://archives.utah.gov/community/axaem/files/catalog-subjectauthority-link.jpg)

![MARC Subject Authority Table](https://archives.utah.gov/community/axaem/files/catalog-subjectauthority-table.jpg)

These subject terms are used to formulate full access points. Each part of a term is added separately, and then joined together when adding the access point. For example, “Commercial vehicles—Utah” uses two subjects terms to come up with the one access point. These subject terms provide an authority file, and if a term is updated as to spelling or replaced if a newer term is now in favor, all the access points utilizing that term are automatically updated. These subject terms are a subset of the Library of Congress subject terms, and changes to those terms by the Library of Congress must be made manually here. Click a row and choose Go To Subjects.

![MARC Subject Authority](https://archives.utah.gov/community/axaem/files/catalog-subjectauthority.jpg)

Provide the subject title. The cataloging rules are instructions that accompany the term, as noted in the Library of Congress subject headings. If a term can be modified, click Subject Modifiers.

![MARC Subject Modifiers](https://archives.utah.gov/community/axaem/files/catalog-subjectmodifiers.jpg)

Provide the modifier:
BT = Broader Term
NT = Narrower Term
RT = Related Term
UF = Used For
US = Use Instead

And then provide the subject term related to the modifier. Click OK to save your changes, or Cancel to return to the Subject Authority File screen.

For each subject term, it may appear in one or more MARC codes. Click MARC Subject Codes.

![MARC Subject Codes](https://archives.utah.gov/community/axaem/files/catalog-subjectmarccodes.jpg)

Provide the MARC code’s numerical value. In the fields underneath that value, the subject term will automatically appear. If the subject term should be preceded by the agency’s geographical location, check the checkbox. Click OK to save your changes, or Cancel to return to the Subject Authority File screen.

Click Series Linked to Subject.

![Series Linked to Subject](https://archives.utah.gov/community/axaem/files/catalog-subjectserieslinked.jpg)

A list of series using this subject is displayed. Choose a row and click OK to drill down to Series Input.

![Series Input](https://archives.utah.gov/community/axaem/files/catalog-series-input.jpg)

Click Cancel to return to the previous screen. Click Cancel again to return to the Subjects Table.

To add a new subject term, click Add New Subject.

![Series Input](https://archives.utah.gov/community/axaem/files/catalog-subjectseriesshaded.jpg)

Type the Subject Title and define the MARC Subject Codes. Click OK to save your changes or Cancel to return to the Subjects Table. Click Cancel again to return to the Catalog Menu.

The Merge Record Series and Display Merged Series options on the menu are discussed in a separate document. Click Links to Indexes.

![Links to Indexes](https://archives.utah.gov/community/axaem/files/catalog-linkstoindexes-link.jpg)

![Links to Indexes](https://archives.utah.gov/community/axaem/files/catalog-linkstoindexes.jpg)

In finding aids, when references are made to other series inventories, indexes, or agency histories, this file stores the base location and the file extension. The programming will automatically insert the series or agency number as needed. Click OK to save your changes, or Cancel to return to the Catalog Menu.

Click Note Major Category.

![Note Categories](https://archives.utah.gov/community/axaem/files/catalog-notecategory-link.jpg)

![Note Categories](https://archives.utah.gov/community/axaem/files/catalog-notecategories.jpg)

There are many types of note categories used in different parts of the system. For each category, there are several different note types. Choose a row and click OK to see the note types.

![Note Categories](https://archives.utah.gov/community/axaem/files/catalog-notecategoriestypes.jpg)

To add a new note type, click New in the toolbar. Or click Cancel to return to the Catalog Menu.

Click Note Type Input.

![Note Types](https://archives.utah.gov/community/axaem/files/catalog-notetypes.jpg)

This screen shows all the note types at once, regardless of the note category they are a part of. To associate a note type with a note category, click on a note type and then click OK.

![Note Categories](https://archives.utah.gov/community/axaem/files/catalog-notecategoriestypes2.jpg)

You may add a note category to this list by clicking New. The Note Format field offers these options:
* Text
* EAD
* EAC
* Plain Text

Depending on the format you choose, that will cause the note text to be formatted a certain way for output. The difference between Text and Plain Text is that if something is plain text, the HTML editor for the note field will be disabled. If you use the Text option, you can add XML to the source code and the note will be formatted correctly for output. The EAD and EAC options should wrap the correct tags around note fields that are of a certain type, provided those note types have been identified in system parameters as linked to certain types of content. The EAD notes will produce chronological lists in HTML, and the EAC notes will produce a bulleted list, also in HTML, for editing in the HTML editor.

Click Cancel to return to the Catalog Menu.

Click Research Guides Input.

![Research Guides](https://archives.utah.gov/community/axaem/files/catalog-researchguides-link.jpg)

![Research Guides](https://archives.utah.gov/community/axaem/files/catalog-researchguides.jpg)

For each research guide that has been created, list them here, including the file name as it appears on the website. These research guides are linked to series inventories through the Finding Aids process within Series Input. Click OK to save your changes, or Cancel to return to the Catalog Menu.

Click Catalog Volume Count (several minutes).

![Catalog Volume](https://archives.utah.gov/community/axaem/files/catalog-volumecount-link.jpg)

This option runs a process that looks at all series, then looks in Format Management to see if there is any retention for film or fiche, and if so, is it to come to the Archives. If the film is, then the actual master film is counted. Boxes in Versatile are also counted, provided they have a disposition of Custody and the disposition date has been met. This process takes a few minutes to run.

![Catalog Volume](https://archives.utah.gov/community/axaem/files/catalog-volumecount.jpg)

[Bug report: it’s not counting film because the BEG AT/END AT statements are using BIBLGRPC KEY instead of BIBLGRPC RECORD ID when reading MIC PROCFILM.]

Click Exit to return to the Catalog Menu. Click Finding Aid Volume Count (a few minutes).

![Finding Aid Volume](https://archives.utah.gov/community/axaem/files/catalog-findingaidvolume-link.jpg)

This report is similar to the Catalog Volume Count above, but it first checks to see if the series has a series inventory finding aid before it counts the containers associated with it. [Bug report: BIB subr FINDAIDS VOLUME COUNT uses BIBLGRPC KEY instead of BIBLGRPC RECORD ID when reading MIC PROCFILM and BIB FINDAIDS.]

![Finding Aid Volume](https://archives.utah.gov/community/axaem/files/catalog-findingaidvolume.jpg)

Click the MARC File tab in the Catalog Menu.

![Catalog Menu MARC](https://archives.utah.gov/community/axaem/files/catalog-tab2.jpg)

Click Archives ID Code.

![Archives ID](https://archives.utah.gov/community/axaem/files/catalog-archivesidcode.jpg)

These codes are used to uniquely identify an institution to cataloging systems shared among institutions. The ID used in MARC Code to identify the Utah State Archives is UTSV, while the ID used by the Library of Congress is U-Ar. These codes preface record id numbers, such as the series number, to provide a unique identifier for the catalog entry. Click OK to save your changes or Cancel to return to the Catalog Menu, MARC File tab.

Click Form/Genre Types.

![Form Genre](https://archives.utah.gov/community/axaem/files/catalog-formgenre-link.jpg)

![Form Genre](https://archives.utah.gov/community/axaem/files/catalog-formgenre.jpg)

The form/genre types as used in the current MARC cataloging standard are listed here for use when adding access points to a series related to form or genre. To keep this list up-to-date, reference changes at [www.loc.gov/marc](http://www.loc.gov/marc) and Library of Congress Subject Headings. Click OK to save your changes, or Cancel to return to the Catalog Menu, MARC File tab.

Click Leader Record.





