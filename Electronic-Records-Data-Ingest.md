The data ingest process on the Electronic Records (AIP) and Submission Packages (SIP) menus are different. This is what the menu looks like from the AIP point of view:

![Data Ingest](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-dataingest-tab.jpg)

Records are ingested into SIP when they first arrive, documenting the original data structure. The physical files may or may not be chosen to stay on the AXAEM server as a copy to be managed. The AIP files are ingested later into the AIP menu, after Processing has organized them into useable information.
 
There are two options for ingesting files: desktop-based and server based. Desktop ingest is most effective if there are only a small number of files to upload, otherwise the network speed becomes an issue. On the other hand, if there are a large quantity of files, those files could be uploaded to the server outside of the application, then run through the data ingest process. That will eliminate the network speed bottleneck. Depending on how many metadata extraction tools are used on the files, the only delay is the speed with which the tools run.

Click on the Desktop File and Folder Ingest option:

![Data Ingest](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-desktop-link.jpg)

You can choose whether the ingest is for a single file or multiple files. Then indicate where the files are located from the desktop’s point of view.

![Data Ingest Source](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-identifysource.jpg)

The Pre-select checkbox is for convenience in choosing all associated files, however you can change your mind about what is selected during the next step:

Click OK to continue.

![Data Ingest Select](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-selectfiles.jpg)

To unselect an item or a folder, uncheck the X on the left by double-clicking the row, or single-clicking and then clicking the Exclude button which will appear:

![Data Ingest Select](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-selectfiles2.jpg)

Click OK to continue.

![Data Ingest Extract Metadata](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-metadata.jpg)

On this screen, select the series the ingest should be tied to, and identify any transfer records or associated digitization orders that produced the records. 

In the Pre-Ingest Processing section of this screen, indicate whether the files should be virus scanned or BagIt bags validated prior to ingesting. The virus scan option is optional, and viruses should have been dealt with earlier in the workflow as they made their way through quarantine on the forensic workstation. If a virus was picked up on the Processor’s desktop as the records were being processed, then it might be useful to run an additional virus check here. The virus-checking process does slow down the ingest process considerably. The virus-checking software on our server is called ClamAV. For the software to be effective, it should have current virus definitions updated. These definitions are updated by running the “freshclam” utility during a nightly cron job. 

In the Metadata Extraction Options, you can choose which tools to run to be able to grab technical metadata about the files automatically, and place the results into fields in the Object Group, Electronic Record, and File files. Each tool has different strengths, and more may be added as they become available.

The FITS  metadata extractor (see http://projects.iq.harvard.edu/fits/fits-xml for full documentation), runs a variety of tools and concatenates the results into a single XML output. The tools it runs are:
* ADL Tool
* Apache Tika
* Droid
* ExifTool
* Ffident
* File utility
* Jhove (original version)
* MediaInfo
* National Library of New Zealand Metadata Extractor
* OIS Audio Information
* OIS File Information
* OIS XML Information

Several data elements from the FITS output have been mapped to fields in AXAEM, but it’s possible that more could be mapped if needed. Explore the original XML output from a variety of file formats to determine which data should be imported and where it should be stored in AXAEM.

The JHOVE2 metadata extractor (see https://bitbucket.org/jhove2/main/wiki/Home) is limited in the number of format types that it supports (ARC, GZIP, ICC color profile, NetCDF, SGML, Shapefiles, TIFF, UTF-8, WARC, WAVE, and XML). It also produces an output that is very busy and difficult to read. The shapefile metadata is useful if run at the object group level rather than the file level, but doesn’t contain much more than that found in the FGDC metadata that usually comes with the files. While JHOVE2 is available here because it exists, it is also the least likely to be helpful.
The Droid metadata extractor should always be run. It is the best option for determining format types, and it will self-update if new signature files are available. Note that the update process will slow down the ingest, so if you are aware that a new set of signature files has been released from PRONOM, run a simple ingest to get those files in place before trying to run a very large ingest.

The MediaInfo (see https://en.wikipedia.org/wiki/MediaInfo), FFMpeg (see https://ffmpeg.org/), and FGDC (see https://www.fgdc.gov/) options are only relevant if the ingest contains audio files, video files, or geospatial files, respectively. If not, then omit these options.

If metadata is available as exported from CONTENTdm for the records, that metadata file can also be uploaded.
As the ingest process is running, it will show you what step you are on:

![Data Ingest Upload](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-upload.jpg)

After the ingest, a PDF report will be generated giving you a list of all files imported and what was done with them. If anything failed the virus check, it will be noted in red. The same goes for any BagIt bag that failed validation. 

![Data Ingest Upload](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-ingestreport.jpg)

Note that the ingest screen as seen from the AIP menu is different from that of the SIP:

![AIP Metadata Extraction](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-metadata2.jpg)

In this case, the system recognized the existence of a .zip file and asked about what should happen to that .zip file:

![AIP Metadata Extraction](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-metadata3.jpg)

It also asks about the creation of access copies, and whether this ingest is serving as a different copy type:

![AIP Metadata Extraction](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-metadata4.jpg)

If an access copy (DIP) is to be generated, and it requires a migration to another format type, then the Create Duplicate Access Copy checkbox should be checked as well as the Apply Standard Migration checkbox. [Bug report: the system should be able to run a migration of an AIP ingest based upon format migration rules without it creating an access copy. The feature should be adjusted to support that.] [Bug report: The Create Thumbnail Image checkbox does not appear to do anything, although it can be created manually at the file level if needed. Maybe certain options need to be set before it will run? There is code that creates the thumbnail that references this checkbox.]

Click Cancel to return to the Data Ingest menu. Select Server File and Folder Ingest:

![AIP Server Ingest](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-serverfile-link.jpg)

If files are to be uploaded to the AXAEM server prior to the ingest process being run, then they should be uploaded to the /mnt/archstg1/upload folder, and ingested from there.

![AIP Server Identify](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-server-identify.jpg)

Click OK to continue:

![AIP Server Select](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-select.jpg)

Again, click OK, and continue on through the ingest screens as normal. Click Continue after the PDF report comes up to exit back to the menu. Note that ingesting files on the server side does not delete them from the Upload folder. That should be done manually after verification of a successful ingest.
 
From the Data Ingest menu, select the View/Process Batches option:

![AIP Batches](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-batches-link.jpg)

![AIP Batches Table](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-batches-table.jpg)

This list identifies everything that has been ingested, and by whom, including the number of files uploaded and the metadata extraction tools used. Select a row to access more detail.

![AIP Batches Table](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-batches-table2.jpg)

If you choose the Delete Batch option, all of the electronic records ingested as part of the batch will be deleted and the metadata records removed. The View Batch Detail option provides a summary of the choices made during ingest, as well as the resulting server location:

![AIP Batch Detail](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-batches-detail.jpg)

Click on the Files button to see the associated file information, and where their metadata is now located in the database:

![AIP Batch Files](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-batches-files.jpg)

Cancel until you return to the Ingest Batches screen. You can view the above list of files by clicking on the Contained Files button on the Ingest Batches screen. If you choose to, you may run FITS or JHOVE2 on the batches after they have been ingested by selecting the buttons available on that screen as well. It might take a few minutes with a message of “Accessing Server” to get the tool to run, depending on how many files are attached to the batch.

Click Cancel to return to the Data Ingest menu. Select the Upload Metadata and Import from XML option:

![AIP Upload Metadata](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-uploadmetadata-link.jpg)

This feature was designed to create electronic record metadata without actually associating it with a physical file that has been ingested. Or rather, a physical file could be attached later as a representation of the electronic record.

![AIP Upload Metadata](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-uploadmetadata.jpg)

The export-metadata.xml file looks like this:
`<pre>
<?xml version="1.0"?>
<!DOCTYPE rdf:RDF SYSTEM "http://purl.org/dc/schemas/dcmes-xml-20000714.dtd">
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns:dc="http://purl.org/dc/elements/1.1/">
  <rdf:Description about="">
    <dc:title>Doris Duke Oral History Interview (A0001 #398, Side 1)</dc:title>
    <dc:creator>Interview conducted by American West Center. Digitized in 2006 as part of NEH grant</dc:creator>
    <dc:subject></dc:subject>
    <dc:description>Native American Oral History interview with Albert L. Lyman. Interviewed and recorded by Gary Shumway in Blanding, Utah as part of the Doris  Duke Oral History Project.</dc:description>
    <dc:publisher>J. Willard Marriott Library, University of Utah</dc:publisher>
    <dc:contributor></dc:contributor>
    <dc:date>7/31/1968</dc:date>
    <dc:type></dc:type>
    <dc:format>aiff</dc:format>
    <dc:identifier>A0001_398_01.aif</dc:identifier>
    <dc:source>reel-to-reel audio tape</dc:source>
    <dc:language>eng</dc:language>
    <dc:relation>
</dc:relation>
    <dc:coverage>
</dc:coverage>
    <dc:rights></dc:rights>
  </rdf:Description>
    <rdf:Description about="">
    <dc:title>Al Brain Collection (A0354 #79)</dc:title>
    <dc:creator>Brain, Al</dc:creator>
    <dc:subject></dc:subject>
    <dc:description>News film footage of fire at Saltair in Novembr of 1970.</dc:description>
    <dc:publisher>J. Willard Marriott Library, University of Utah</dc:publisher>
    <dc:contributor></dc:contributor>
    <dc:date>1970</dc:date>
    <dc:type></dc:type>
    <dc:format>mov</dc:format>
    <dc:identifier>A0354_79_Saltair.mov</dc:identifier>
    <dc:source>16mm; black and white; silent</dc:source>
    <dc:language>eng</dc:language>
    <dc:relation>
</dc:relation>
    <dc:coverage>
</dc:coverage>
    <dc:rights></dc:rights>
  </rdf:Description>
    <rdf:Description about="">
    <dc:title>Western Soundscape Archive (AmericanBittern)</dc:title>
    <dc:creator>Colver, Kevin J.</dc:creator>
    <dc:subject></dc:subject>
    <dc:description>Recording of American Bittern </dc:description>
    <dc:publisher>Western Soundscape Archive, University of Utah</dc:publisher>
    <dc:contributor></dc:contributor>
    <dc:date>2006</dc:date>
    <dc:type></dc:type>
    <dc:format>wave</dc:format>
    <dc:identifier>AmericanBittern.wav</dc:identifier>
    <dc:source>digital audio</dc:source>
    <dc:language>eng</dc:language>
    <dc:relation>
</dc:relation>
    <dc:coverage>
</dc:coverage>
    <dc:rights></dc:rights>
  </rdf:Description>
    <rdf:Description about="">
    <dc:title>Lennox and Catherine Tierney Collection (P0479 #56)</dc:title>
    <dc:creator>Tierney, Lennox</dc:creator>
    <dc:subject></dc:subject>
    <dc:description>Photo with caption: Tea pickers, Japan</dc:description>
    <dc:publisher>J. Willard Marriott Library, University of Utah</dc:publisher>
    <dc:contributor></dc:contributor>
    <dc:date>2010</dc:date>
    <dc:type></dc:type>
    <dc:format>tiff</dc:format>
    <dc:identifier>customs_056.tif</dc:identifier>
    <dc:source>color photo slide</dc:source>
    <dc:language>eng</dc:language>
    <dc:relation>
</dc:relation>
    <dc:coverage>
</dc:coverage>
    <dc:rights></dc:rights>
  </rdf:Description>
      <rdf:Description about="">
    <dc:title>Doris Duke Oral History Transcripts (Conner Chapoose Interview)</dc:title>
    <dc:creator>Boyden, John</dc:creator>
    <dc:subject></dc:subject>
    <dc:description>Native American Oral History interview of Connor Chapoose. Interviewed and recorded by John Boyden in Salt Lake City, Utah.</dc:description>
    <dc:publisher>J. Willard Marriott Library, University of Utah</dc:publisher>
    <dc:contributor></dc:contributor>
    <dc:date>1960</dc:date>
    <dc:type></dc:type>
    <dc:format>pdf</dc:format>
    <dc:identifier>Interview2.pdf</dc:identifier>
    <dc:source>text</dc:source>
    <dc:language>eng</dc:language>
    <dc:relation>
</dc:relation>
    <dc:coverage>
</dc:coverage>
    <dc:rights></dc:rights>
  </rdf:Description>
</rdf:RDF>
</pre>`

[Bug report: running the above process produced an overflow error]

The metadata file did upload, however, but only for the first instance of metadata contained in the XML file:

![AIP Upload Metadata](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-uploadmetadata-report.jpg)

And metadata fields were populated:

![AIP Upload Metadata](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-uploadmetadata-metadata.jpg)

[Bug report: drilling down through Representations and Files, there is file metadata but instead of linking to File record 101942, it went to 101940 instead, which is unrelated:]

It appears that the metadata file upload process still needs a fair amount of debugging to work properly.

Click Cancel to return to the Data Ingest menu. Then click Create BagIt Bag on Desktop:

![AIP Create Bag](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-bagit-link.jpg)

BagIt is a utility created by the Library of Congress (see https://github.com/LibraryOfCongress). The utility must be installed on the user’s desktop for the link on the AXAEM menu to run. It requires a version of the BagIt-Java library that is compatible with use of the command line, such as version 4. Newer versions of BagIt or graphical-based versions such as Bagger are not directly supported through this interface. The reason this interface was created was because when the BagIt specification was first released, it was only a command-line interface, making it harder for users to interact with. Now that graphical tools are available, the BagIt options on this menu are likely obsolete, although the instructions to run the tool (sent to the desktop from AXAEM) could be updated to support newer command-line interfaces, such as the Python option.

To run the utility, click on the Create BagIt Bag on Desktop option.

![AIP Create Bag](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-bagit.jpg)

Specify where on the desktop the BagIt bag.bat file is located, then find the folders you want to bag, then identify where the new bag will be placed, and the name of the bag (ending with _Bag). Click OK to run the process.

When it has completed, the results will show on screen:

![AIP Create Bag](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-bagit2.jpg)

Click Cancel to return to the Data Ingest menu. Then click Verify BagIt Bag on Desktop:

![AIP Verify Bag](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-verify-link.jpg)

This process is similar to creating a bag, except it validates an existing bag.

![AIP Verify Bag](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-verify.jpg)

![AIP Verify Bag](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-verify2.jpg)

If a BagIt bag fails validation, this message will appear:

![AIP Verify Bag](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-verify3.jpg)

Click Cancel to return to the Data Ingest menu.

Click on the Checksum Validation option:

![AIP Checksum Validation](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-checksumaudit-link.jpg)

This process keeps track of the last time a full validation was run on ingested files. It follows a parameter setting (currently 90 days) that identifies files that have not had their checksum checked since before that time unit, and then runs the checksum for the files. At the end of the checksum process, a report is generated that lets the user know which files, if any, have failed their checksum audit. If a file does fail, then another copy of the file should be found and a checksum run on it to see if it is clean or corrupted. Compare checksum values as originally recorded in the database during the ingest process. If a clean copy is available, that file should replace the old one on the server, and any other copy that might also be corrupted. To find a clean copy, you may have to investigate the original SIP, or additional copies of the AIP. Note that server backup copies have likely just backed up the corrupted version of the file, so they are less likely to be helpful when trying to maintain fixity.

![AIP Checksum Validation](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-checksumaudit-query.jpg)

![AIP Checksum Validation](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-checksumaudit-query2.jpg)

![AIP Checksum Validation](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-checksumaudit-report.jpg)

Click the Continue button to exit back to the menu.

Click the Reset Publish Flags on Electronic Objects.

![AIP Publish Flags](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-resetflags-link.jpg)

This option is used when a series is ready to be published online and the access copies made available to web searchers. It will batch update a set of records so that the Publish flag is set. If Publish is not set, then the Solr search engine will not index the metadata or make the file available for downloading.

![AIP Publish Flags](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-resetflags.jpg)

When run, a report will pop up explaining the action just taken:

![AIP Publish Flags](https://axaemarchives.utah.gov/community/axaem/files/ingest-aip-resetflags-report.jpg)

Click Continue to return to the Menu.

