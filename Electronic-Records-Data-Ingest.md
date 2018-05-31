The data ingest process on the Electronic Records (AIP) and Submission Packages (SIP) menus are different. This is what the menu looks like from the AIP point of view:

![Data Ingest](https://archives.utah.gov/community/axaem/files/ingest-aip-dataingest-tab.jpg)

Records are ingested into SIP when they first arrive, documenting the original data structure. The physical files may or may not be chosen to stay on the AXAEM server as a copy to be managed. The AIP files are ingested later into the AIP menu, after Processing has organized them into useable information.
 
There are two options for ingesting files: desktop-based and server based. Desktop ingest is most effective if there are only a small number of files to upload, otherwise the network speed becomes an issue. On the other hand, if there are a large quantity of files, those files could be uploaded to the server outside of the application, then run through the data ingest process. That will eliminate the network speed bottleneck. Depending on how many metadata extraction tools are used on the files, the only delay is the speed with which the tools run.

Click on the Desktop File and Folder Ingest option:

![Data Ingest](https://archives.utah.gov/community/axaem/files/ingest-aip-desktop-link.jpg)

You can choose whether the ingest is for a single file or multiple files. Then indicate where the files are located from the desktop’s point of view.

![Data Ingest Source](https://archives.utah.gov/community/axaem/files/ingest-aip-identifysource.jpg)

The Pre-select checkbox is for convenience in choosing all associated files, however you can change your mind about what is selected during the next step:

Click OK to continue.

![Data Ingest Select](https://archives.utah.gov/community/axaem/files/ingest-aip-selectfiles.jpg)

To unselect an item or a folder, uncheck the X on the left by double-clicking the row, or single-clicking and then clicking the Exclude button which will appear:

![Data Ingest Select](https://archives.utah.gov/community/axaem/files/ingest-aip-selectfiles2.jpg)

Click OK to continue.

![Data Ingest Extract Metadata](https://archives.utah.gov/community/axaem/files/ingest-aip-metadata.jpg)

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

![Data Ingest Upload](https://archives.utah.gov/community/axaem/files/ingest-aip-upload.jpg)

After the ingest, a PDF report will be generated giving you a list of all files imported and what was done with them. If anything failed the virus check, it will be noted in red. The same goes for any BagIt bag that failed validation. 

![Data Ingest Upload](https://archives.utah.gov/community/axaem/files/ingest-aip-ingestreport.jpg)

Note that the ingest screen as seen from the AIP menu is different from that of the SIP:

![AIP Metadata Extraction](https://archives.utah.gov/community/axaem/files/ingest-aip-metadata2.jpg)

In this case, the system recognized the existence of a .zip file and asked about what should happen to that .zip file:

![AIP Metadata Extraction](https://archives.utah.gov/community/axaem/files/ingest-aip-metadata3.jpg)

It also asks about the creation of access copies, and whether this ingest is serving as a different copy type:

![AIP Metadata Extraction](https://archives.utah.gov/community/axaem/files/ingest-aip-metadata4.jpg)

If an access copy (DIP) is to be generated, and it requires a migration to another format type, then the Create Duplicate Access Copy checkbox should be checked as well as the Apply Standard Migration checkbox. [Bug report: the system should be able to run a migration of an AIP ingest based upon format migration rules without it creating an access copy. The feature should be adjusted to support that.] [Bug report: The Create Thumbnail Image checkbox does not appear to do anything, although it can be created manually at the file level if needed. Maybe certain options need to be set before it will run? There is code that creates the thumbnail that references this checkbox.]

Click Cancel to return to the Data Ingest menu. Select Server File and Folder Ingest:

![AIP Server Ingest](https://archives.utah.gov/community/axaem/files/ingest-aip-serverfile-link.jpg)

If files are to be uploaded to the AXAEM server prior to the ingest process being run, then they should be uploaded to the /mnt/archstg1/upload folder, and ingested from there.

![AIP Server Identify](https://archives.utah.gov/community/axaem/files/ingest-aip-server-identify.jpg)

Click OK to continue:

![AIP Server Select](https://archives.utah.gov/community/axaem/files/ingest-aip-select.jpg)

Again, click OK, and continue on through the ingest screens as normal. Click Continue after the PDF report comes up to exit back to the menu. Note that ingesting files on the server side does not delete them from the Upload folder. That should be done manually after verification of a successful ingest.
 
From the Data Ingest menu, select the View/Process Batches option:

![AIP Batches](https://archives.utah.gov/community/axaem/files/ingest-aip-batches-link.jpg)

![AIP Batches Table](https://archives.utah.gov/community/axaem/files/ingest-aip-batches-table.jpg)

This list identifies everything that has been ingested, and by whom, including the number of files uploaded and the metadata extraction tools used. Select a row to access more detail.

![AIP Batches Table](https://archives.utah.gov/community/axaem/files/ingest-aip-batches-table2.jpg)

If you choose the Delete Batch option, all of the electronic records ingested as part of the batch will be deleted and the metadata records removed. The View Batch Detail option provides a summary of the choices made during ingest, as well as the resulting server location:

![AIP Batch Detail](https://archives.utah.gov/community/axaem/files/ingest-aip-batches-detail.jpg)

Click on the Files button to see the associated file information, and where their metadata is now located in the database:

![AIP Batch Files](https://archives.utah.gov/community/axaem/files/ingest-aip-batches-files.jpg)

Cancel until you return to the Ingest Batches screen. You can view the above list of files by clicking on the Contained Files button on the Ingest Batches screen. If you choose to, you may run FITS or JHOVE2 on the batches after they have been ingested by selecting the buttons available on that screen as well. It might take a few minutes with a message of “Accessing Server” to get the tool to run, depending on how many files are attached to the batch.

Click Cancel to return to the Data Ingest menu. Select the Upload Metadata and Import from XML option:





