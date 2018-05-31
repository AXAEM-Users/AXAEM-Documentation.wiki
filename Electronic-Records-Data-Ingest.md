The data ingest process on the Electronic Records (AIP) and Submission Packages (SIP) menus are different. This is what the menu looks like from the AIP point of view:

![Data Ingest](https://archives.utah.gov/community/axaem/files/ingest-aip-dataingest-tab.jpg)

Records are ingested into SIP when they first arrive, documenting the original data structure. The physical files may or may not be chosen to stay on the AXAEM server as a copy to be managed. The AIP files are ingested later into the AIP menu, after Processing has organized them into useable information.
 
There are two options for ingesting files: desktop-based and server based. Desktop ingest is most effective if there are only a small number of files to upload, otherwise the network speed becomes an issue. On the other hand, if there are a large quantity of files, those files could be uploaded to the server outside of the application, then run through the data ingest process. That will eliminate the network speed bottleneck. Depending on how many metadata extraction tools are used on the files, the only delay is the speed with which the tools run.

Click on the Desktop File and Folder Ingest option:

![Data Ingest](https://archives.utah.gov/community/axaem/files/ingest-aip-desktop-link.jpg)

You can choose whether the ingest is for a single file or multiple files. Then indicate where the files are located from the desktop’s point of view.

![Data Ingest Source](https://archives.utah.gov/community/axaem/files/ingest-aip-identifysourse.jpg)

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

