The Electronic Records functionality in AXAEM consists of two modules: one for Archival Information Packages (AIPs) and one for Submission Information Packages (SIPs). Both modules function very similarly in the mechanics of how they work, although differences will be noted below.

In the submission workflow, records are transferred to the Archives with a form similar to the Records Transfer Sheet used when transferring boxes. Once that form and the records are in hand, data can be recorded in AXAEM about the transfer.

From the Electronic Records Menu, click on the SIPs tab, and then the Records Transfers (Submission Agreements) option:

![Electronic Transfers](https://axaemarchives.utah.gov/community/axaem/files/electronic-rts-link.jpg)

This screen provides some minimal documentation of what is contained on the transfer form itself, and is mostly a way to attach the form to the database, so that records that are ingested can be linked directly to the transfer documentation by use of the Transfer Key:

![Electronic Transfers](https://axaemarchives.utah.gov/community/axaem/files/electronic-rts.jpg)

The Electronic Records module in AXAEM supports donor agreements, which are generally used to document the transfer of private manuscript collections rather than institutional archives. If this is not pertinent to the transfer at hand, those fields can be omitted. If it is pertinent, then donor information can be accessed from the Submission Packages Menu under Donor Relations, where a donor’s contact information and contributions are recorded.

Once the transfer paperwork is logged, click OK to save the record, then Cancel to return to the menu. Click on SIP Accession Workflow:

![SIP Workflow](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-workflow-link.jpg)

![SIP Workflow](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-accession-workflow.jpg)

The purpose of this screen is to document how the transferred records are working their way through the Archives’ accessioning process, all the way through AIP and DIP creation. It is intended to reflect the PAIMAS standard (see [http://public.ccsds.org/publications/archive/651x0m1.pdf](http://public.ccsds.org/publications/archive/651x0m1.pdf)). As multiple staff and/or volunteers may contribute to this workflow, having a single screen that documents what steps have been taken and when will facilitate communication. The date fields become important metadata.

If specific technical actions have taken place with regard to the SIP, they can be logged through the Actions button.

![SIP Action Notes](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-action-notes.jpg)

This screen could be tied to the Preservation Policies actions (discussed later), but it has not yet. That would normalize the language associated with the action to steps that could be understood by a machine, rather than allowing open text that can’t be understood by a machine. Click OK to save the record or Cancel to exit.

The Rights Button associated with the Submission screen offers the user a way to link a Rights Rule to the records in question. Rights are important metadata that should be recorded as part of the submission process, according to PAIMAS; however, it would be unusual for an individual submission to have rights that are different from the rights associated with a particular series, so rights may be omitted here and just recorded at the series level. Note that there is a data lookup option on the Rights Type field to link to the Rights Rule:

![SIP Rights](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-rights.jpg)

If rights expire at a given moment in time, there is a field to record when, but that field isn’t referenced elsewhere in the database yet, so access to records are not controlled by the date provided. Such a feature could be built into the system later. Click OK to save your changes, or Cancel to exit.

The Media button is to identify the media used to either transfer these records or store the transfer. It is more precise than the dropdown field contained on the Transfer screen, since it references actual instances of media that will continue to be stored on that media until such time as the SIP process is complete or media policies have been executed. Click OK to save the record, or Cancel to exit.

On the Submission Packages Menu, click Individual Media:

![SIP Media](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-individual-media-link.jpg)

![SIP Media](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-individual-media.jpg)

To identify each media instance, a local ID may be provided, which is a name that follows a known pattern or is something easier to remember than a barcode. Provide the Media Type Key, which is a list of known media types. (To edit this list of known media types, go to the Reference Files tab on the menu, then click Media Types. Add new media types as needed.) Identify when the hardware was purchased, written, and accessioned. These dates are important for conservation actions such as replacing individual media when their known life span is ending. Record if conservation actions have taken place or if the media has been tested or destroyed. While typical conservation action time periods are recorded within the Media Type, there is no direct link yet between that information and the date fields on the above screen. Ideally, disposition dates would pre-populate when a media type is selected, and reports could be run for media needing attention, with perhaps links to a calendar.

![SIP Media Types](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-mediatypes-link.jpg)

Click Cancel to return to the menu.

From the Submission Packages Menu, Edit tab, click on Preservation Policies:

![SIP Preservation Policies](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-preservationpolicies-link.jpg)

Preservation policies are individual actions taken with regard to electronic records, including software used and workflow followed. Individual policies can be grouped together as part of a Preservation Policy Group to record entire workflows easily. This metadata is part of PREMIS metadata of actions taken by agents upon records, and is also part of the administrative policy metadata associated with the OAIS standard.

Click on Preservation Policies.

![SIP Preservation Policies](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-preservationpolicies.jpg)

An individual policy is any single action. This could include running Droid version X on files as part of the submission process. If a new version of Droid comes out, then another policy would be added indicating use of that instead. The old policy would not be edited to reflect the new version of Droid. Instead, it would stand as metadata of what happened to a particular record at a particular moment in time. Individual policies can be marked as approved by management to record their authorization. In the future, if we discover that a particular tool or procedure had less than desirable results, we could run a query of all records that followed the old policy or utilized an older tool, then run new policies against those same records to produce better results and/or metadata extraction. In other words, once a policy action has been added and authorized, it should be set in stone and not edited. The application does not yet prohibit data entry once a policy has been approved. Click OK to save changes or Cancel to edit.

Click on Preservation Policy Groups from the Submission Packages Menu:

![SIP Preservation Policy Groups](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-preservationpolicygroups-link.jpg)

![SIP Preservation Policy Groups](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-preservationpolicygroups.jpg)

A Preservation Policy Group can link together multiple individual action policies together, then the group can be linked to the electronic record at the object group or file level (see option in Notes tab of an Object Group record or File record). An example of a group of policies might include:
* Ran a virus check using Symantec version X on forensic workstation
* Held the records in quarantine on forensic workstation for 30 days
* Copied the SIP to the Processor’s desktop
* Ran Droid validation tool version 6.1.3 on desktop
* Identified missing or incorrect file associations of validated files and edited the file names to use the correct extension.
* Opened samples of records on desktop with a .docx extension, PUID fmt/189, using Microsoft Office 2013.
* Opened samples of records of desktop with a .pdf extension, PUID fmt/14, using Acrobat Reader version DC.

The description of any particular policy should include whether the agent performing the action was a person or software. Maybe that should be recorded as a separate field, to more easily pull out that detail in formal metadata output.

**Electronic Record Structure**

The basic data structure of electronic records is recorded in AXAEM as follows:
1. Object Groups
2. Electronic Records
3. Representations
4. Files

An Object Group is a set of files that can or should be grouped together for descriptive purposes. Often these records are grouped as part of a folder structure, where individual folders are being described. However, it could also be used for a set of files within a folder that for some reason should be described separately. Object groups can be nested just as folder structures are, and described only at the topmost level if needed. Electronic records and files inherit the descriptive metadata contained within the object group, but can also be further refined at the item level.

An Electronic Record is the lowest level for describing an individual record, and an individual record may contain one or more files, and have one or more representations. The metadata is primarily descriptive in nature (human readable and understandable) rather than technical. It’s the type of description that could be found in a catalog record. A unique type of electronic record is a geospatial shapefile, where the shapefile is described once as a whole at the electronic record (or even object group) level, but contains multiple files (up to seven for any single shapefile) that are of distinct format types.

A Representation is a single version of an electronic record. Each representation could be a separate format type, such as the same record in both a .docx format as well as .pdf, or one representation could contain multiple files such as scanned image files in .tiff that together form the same content as individual pages of the .docx or .pdf.

A File record is the actual physical file used to store data. The metadata at this level is primarily technical rather than descriptive. It records the file’s unique properties.

AXAEM does not record metadata related to individual bitstreams within a single File record. If the Archives chooses to capture data at that level, then more system development would be required.

The screens used to record Object Groups, Electronic Records, and File records have a similar design structure such as that found in Series Input, where buttons are labeled to reflect the DACS standard. However, DACS doesn’t work too well at the item level in providing useful metadata categories, so some of the metadata is grouped under topics that may seem to have little relation. This is particularly true for the Acquisition and Appraisal tab, which has morphed to include links to physical containers and original metadata extraction files. The Related Materials category gets a little squishy, too. Perhaps there are better metadata standards that could be used as labels on tabs.

The Object Group screen looks different depending on which way it is accessed. From the Submission Packages Menu, click Object Groups (Direct):

![SIP Object Group](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-objectgroup.jpg)

Note that the fields here are somewhat different than if you had chosen the first option of Object Group Index and drilled down:

![SIP Object Group](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-objectgroup2.jpg)

In the Index version, the object group structural tree is visible by clicking on an item and then choosing View Object Group Tree.

![SIP Object Group](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-objectgroup-table.jpg)

![SIP Object Group Tree](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-objectgroup-tree.jpg)

If you click the Edit Object Group option from the table above, it takes you here:

![SIP Object Group](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-objectgroup2.jpg)

The metadata fields used here generally follow Dublin Core. To add a new Subgroup, click Create New Subgroup.

![SIP Create Subgroup](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-createsubgroup.jpg)

The Object Type field indicates why this group of files is being treated as a unit. More values can be added to the dropdown list as needed. They will display as part of the metadata in the Solr search engine to let the user know what is being described, for filtering purposes. Click OK to view the files in the current folder:

![SIP Select Subgroup](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-createsubgroup-select.jpg)

From this list, identify the files that should be described separately, and select them.

![SIP Select Subgroup](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-createsubgroup-selected.jpg)

Then click Proceed to add them. You will be returned to the main Object Groups screen. Note that you won’t see the subgroup just added until exiting to the table widget that lists all object groups and drilling down, or accessing the object group directly. Here’s the drill-down view:

![SIP Subgroup Tree](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-createsubgroup-tree.jpg)

Select the Object Group just added on the left with your mouse. Then on the Object Group Detail pane, click Edit:

![SIP Subgroup Tree](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-createsubgroup-tree-selected.jpg)

![SIP Edit Subgroup](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-createsubgroup-edit.jpg)

Now you can fully describe the newly added Subgroup.

To run a metadata extraction utility outside of the ingest process, which might be desirable if a new metadata extractor is available, or if the ingest process would take too long by doing it upfront, click Run Extract Utility.

Choose which metadata extractor you want, and then choose a map definition so that the system knows how to handle the resulting XML data that comes from the tools. A Map Definition is a set of instructions that maps an XML tree field to a specific field in AXAEM. Several maps have already been set up for common XML files, and more could be set up to import other XML-based data and apply it to metadata fields. For certain tools, the system will auto-choose a map definition because it knows which mappings go with those tools. If a metadata file already exists for the object group, and the system simply needs to pull the data out and populate the database fields, then the last three options on the list are pertinent. Note that the Dublin Core option reflects a type of output produced by CONTENTdm, and the map definition is expecting only that exact data structure, not something that is similar or related.

![SIP Run Extract Utility](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-runextractionutility.jpg)

Click OK to run the metadata tool. [Bug note: running Droid on above subgroup produced a .pdf with no data]. A .pdf file will tell you the results of the extraction, then bring up a screen with further detail:

![SIP File Migration Setup](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-filemigrationsetup.jpg)

Click Cancel to return to the Object Group screen.

Click on the Content tab:

![SIP Object Group Content](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-objectgroup-content.jpg)

The descriptive metadata continues here, again in Dublin Core. The Genre-Specific options for geospatial metadata could be moved to the Electronic Record level. The FGDC metadata extraction for geospatial records still auto-populates the Object Group descriptive metadata rather than the Electronic Record metadata. For geodatabases, since they do take up an entire folder or object group, metadata here would be appropriate, but for shapefiles, metadata would better reside as an Electronic Record. The FGDC metadata standard is used by the geospatial industry to record important details about the records they produce, which includes both technical and descriptive metadata. If a user has spent time adding that metadata prior to the records being transferred to Archives, it provides many rich details.

Click on the Access and Use tab:

![SIP Object Group Access & Use](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-objectgroup-accessuse.jpg)

The Rights metadata option on this screen is not linked to the Rights Rules associated at the series level or with the transfer documentation, nor is it a place to record GRAMA (records law) access classifications. It is simply a form to collect the Dublin Core elements in this category, primarily about copyright.

The Download Object Group option will take all of the files associated with this object group, bundle them as a .zip file, and send them to your desktop.

Click on the Acquisition & Appraisal tab.

![SIP Object Group Acquisition](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-objectgroup-acquisition.jpg)

This screen shows where the physical files have been uploaded onto the server, and also provides an option to view metadata extraction files associated with the object group.

Click on the Related Materials tab:

![SIP Object Group Related Materials](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-objectgroup-relatedmaterials.jpg)

The Related Objects option has a place to identify other electronic records that have a relationship to this one, which is useful if one is a derivative of another. Generally, however, the database will track direct relationships within an object group or series, so those don’t need to be spelled out individually. A field is provided to hold relationship information as metadata is imported from Dublin Core from external sources.

The Source field is open text to let the user describe where the original source is from. This option could be refined to be far more precise, such as linking directly to a reel of microfilm that has been digitized, but that would require system development.

The Thumbnail Images option will rarely be used at the object group level to represent a single item, but it is there just in case. The thumbnail would represent the entire object group, so it could be used within the catalog to provide a meaningful visual display.

Click on the Notes tab:

![SIP Object Group Notes](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-objectgroup-notes.jpg)

The Alternate Title fields will likely be rarely used to describe electronic records, but it is there to support metadata standards. Migration History shows what happened to the records over time and could be auto-populated when migration actions take place through preservation rules. Generally, however, that metadata would reside at the file level rather than the object group level. Preservation Policies link preservation actions to specific records as described above. Click OK to save the record, or Cancel to return to the menu.

Click on Electronic Objects (Direct) from the Submission Packages Menu:

![SIP Electronic Objects](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobjects.jpg)

Again, Dublin Core descriptive metadata is the level of specificity provided, except in certain circumstances. The Transfer button to the right of the Title field allows the user to associate another electronic record as a representation of this one. If two records were ingested separately, but one is really a derivative of another, using the Transfer option will clean up the data structure and move it so both are described under one Electronic Record.

![SIP Electronic Object Transfer](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-transfer.jpg)

Click Cancel to return to the Electronic Records screen. Then click the Content tab:

![SIP Electronic Object Content](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-content.jpg)

The Folder Paths option shows the folder names as the file was stored prior to ingest. These names constitute important context and descriptive metadata that could be reused in other processes, such as in the Solr search engine. If the Use as Keyword checkbox is checked, that could signal Solr to include the metadata. That feature may not currently be operational, that was its intent. Note that often folders of photo images that were auto-named by a camera may not have meaningful file names, but the folders they are in may very well have nice descriptive information. If a processor changes these folder names, perhaps a link between how it was recorded as a SIP and how it was recorded as an AIP could be maintained and displayed for comparison.

![SIP Electronic Object Folder Path](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-folderpath.jpg)

Click OK to save the record, or Cancel to return to the Electronic Records screen. Then click on the Genre-Specific Metadata option. This metadata goes beyond Dublin Core for selected format types.

![SIP Electronic Genre Specific](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-genrespecific.jpg)

The Email metadata records email header information as contained in ingested .eml files. Geospatial metadata contains information from FGDC metadata. Imaging metadata contains details derived from images such as bit depth, size, and sampling frequency. PDF metadata holds information about the number of objects and layout. Audio/visual metadata includes both technical and descriptive metadata as embedded into the files. These metadata are extracted using specific tools, generally, such as MediaInfo for the audio/visual information. Click Cancel to return to the Electronic Records screen. Then click the Access & Use tab.

![SIP Electronic Access & Use](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-accessuse.jpg)

The Access Classification option is an important one. Rules are in place to limit data entry based upon information inherited from the series. If the series classification does not indicate that any part of the record could be Public, then the classification at the electronic record level will not allow that classification. A record must be Public, and the electronic record must have the Publish checkbox checked before the record is eligible for inclusion in the catalog, and especially for download. The Publish checkbox cannot be checked unless there is an access copy or a redacted copy checkbox set to Y on the Representation level. Note that the Publish option is not available for the SIP record, only for the AIP version of Electronic Records. 

![SIP Electronic Access & Use](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-classification.jpg)

The About dropdown field indicates whether the record is about an adult or a child, which references time limits for Private classifications. At the moment, that field is not being used to regulate actual access. A Rights Rule would be more precise in establishing time limits of when a classification expires and becomes public. Rights Rules are currently not connected to this screen. Click Cancel to return to the Electronic Records screen.

Click on the Acquisition & Appraisal tab:

![SIP Electronic Access & Use](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-acquisition.jpg)

If transfer information was provided at the time of ingest, the link to the documentation will be provided here.

Click on the Related Materials tab:

![SIP Electronic Related Materials](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-relatedmaterials.jpg)

The Digitization Details options link a digitization process to the resulting electronic records. These links can be set during the ingestion process. [Bug note: current server links these to the old digitization order records, but updates have been made in development to link them to the current digitization order workflow.] Related objects and references associated with this record can also be added. See Dublin Core specifications to determine what might constitute a Reference.

Click on the Representations tab:

![SIP Electronic Representations](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-representations.jpg)

The pane on the left shows the hierarchy of individual representations and the files associated with them. Use your mouse to select one of them, which will make panes on the right open up links to view further details.

Click the Representation Edit button:

![SIP Electronic Representations](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-representations-edit.jpg)

Here you may choose what type of copy this representation is. It may be more than one type. Access copies, if created during ingest, will have a copy located on the web server and be connected to Solr. Click OK or Cancel to return to the Representations screen.

Click on a file record on the left-hand pane:

![SIP Electronic Representations File](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-representations-file.jpg)

Then click on the File Detail Edit button on the right-hand pane:

![SIP Electronic Representations File](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-electronicobject-representations-file-edit.jpg)

From here, you can see additional metadata at the file level, or download the file to your desktop by clicking on the Related Materials option, then URL/File Path, then View File. Click Cancel to return to the Representations screen.

To ingest an additional representation to be associated with this Electronic Record, click the Add Representation button and follow the usual steps for ingestion (described elsewhere). To compare two representations side-by-side (especially useful for image files), click View/Compare. That will send both files to the desktop and launch whatever software your desktop has associated with the file types. Metadata from the two files are not compared to assist with the validation process, but that is a feature that could be added. Click Cancel to return to the Submission Packages menu.

Click on the File Records (Direct) option and bring up the first record. Note the metadata for file size and extent. Some of this will auto populate from data derived from metadata extractors. Others would need to be added by hand. The Object Type is metadata that can be reused in the Solr search engine to provide filters and counts of record types. The Dates field usually auto-populates. Note that the Creation date reflect the date the file landed on the particular media source it was stored on prior to transfer, not the date the file was actually created. The Modified date is the date the file was last modified by the user, so its context is a little more reflective of the age of the record. Additional date types may be added as needed.

Click on the Content Tab:

![SIP File Content](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-file-content.jpg)

The technical metadata associated with a physical file is recorded here. Some of it includes descriptive metadata also stored at the Electronic Record level.

Click on the Access & Use tab:

![SIP File Access & Use](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-file-accessuse.jpg)

Identify the hardware and software required to run this record, as well as the specific media instance the file is stored on, unless that detail is recorded at the SIP record on the SIP Accession Workflow screen. The SIP record should be linked to the SIP ingestion process, but currently appears not to be. That is a feature that should be added.

Click on the Acquisition & Appraisal tab:

![SIP File Acquisition](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-file-acquisition.jpg)

Metadata from the various metadata extractors used at ingest are stored on this screen, and the original XML output from those tools is also stored under the XML Source Files option. To run (or rerun Droid) on this file, click the Run Droid option. If new signature files (instructions about how to identify a format) have been added to Droid since the last time it was run on this file, the Droid metadata may include important additional details, or more precise format information.

Click on the Related Materials button:

![SIP File Related Materials](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-file-relatedmaterials.jpg)

If a copy of this file is located elsewhere, identify where in the Location of Copies fields. Click on the URL/File Path option:

![SIP File URL](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-file-url.jpg)

Note the location where the files have been ingested to the server, where they were uploaded from, and the original file name they came with. AXAEM does not rename files upon ingest, since the folder structure used to store the records follows a pattern that would eliminate overlap. The URL field will pre-populate if that information is contained in Dublin Core metadata as coming from CONTENTdm. To download the file back to your desktop, click View File. The AIP version of this screen also includes an option to generate a thumbnail image of the file:

![SIP File Thumbnail](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-file-thumbnail.jpg)

Click Cancel to return to the File screen.

Click on the Notes tab:

![SIP File Thumbnail](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-file-notes.jpg)

On this screen, the checksum values for the file are recorded. A checksum is like an electronic fingerprint. It is unique to every file. AXAEM supports two types of checksums: MD5 and SHA256, although more could be added if needed. The MD5 option is used because it is often recorded by metadata extractors and tools such as BagIt, so for comparison purposes, AXAEM records that here. However, MD5 has been shown to be less secure than other fixity options. That’s why SHA256 is also included, as it is much more security and has not been hacked to date. It takes a bit longer to run SHA256 than MD5. Both are automatically added upon ingest. To recheck a checksum, go into the Checksum option and click Revalidate.

![SIP File Checksum](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-file-checksum.jpg)

The revalidation process does not need to happen manually one-by-one. It can be automated to run as a background process on a cron job at an interval of our choosing. There is a process on the Data Ingest tab of the Submission Packages menu that will rerun the checksums of all files ingested, based upon the date last run and the parameter setting contained in the SYS module (not available for editing by users, only system administrators), which says to run the checksum if it has not been run on that file in the last 90 days:

![SIP Parameters](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-parameters.jpg)

Click Cancel to return to the File screen, Notes tab, then click the Checksum Log, which logs each time the checksum has been rerun for the file:

![SIP File Checksum Log](https://axaemarchives.utah.gov/community/axaem/files/electronic-sip-file-checksum-log.jpg)

Click Cancel to return to the File screen.

Note that the Migration History option has been disabled pending decisions about how migration should be recorded at the file level. If a file is migrated, its old information remains in the database at the file level, and a new File record is added to record the new file information, which should include how it was created (and with what tool.) Preservation policies could be added to describe migration actions.

Click Cancel to return to the Submission Packages menu.

