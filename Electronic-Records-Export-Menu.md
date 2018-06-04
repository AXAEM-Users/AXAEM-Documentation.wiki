The Export tab of either the Electronic Records (AIP) or Submission Packages (SIP) menu contains options to export metadata from AXAEM, manipulate it in a spreadsheet, and then reimport it. There is also a link to connect to Gmail accounts and harvest data from there.

![SIP Export Menu](https://archives.utah.gov/community/axaem/files/electronic-sip-export-menu.jpg)

To harvest email from a Gmail account, click on the Download Folder(s) from G-mail (new API) option on the Submission Packages Menu, Export tab.

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail.jpg)

Provide an email address that uses Gmail. Note that the extension does not require an @gmail.com address. Then click Authorize. This will bring up a browser where you should authenticate (login) to the account:

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-2.jpg)

Once in, another screen comes up:

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-3.jpg)

Click Allow and it will produce a temporary authorization code:

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-4.jpg)

Copy and paste this code value back into the field provided in AXAEM:

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-5.jpg)

Then click Retrieve Token, which will copy a token value from Gmail for use with this session and make the Gmail account available to AXAEM. Account authorization information is not stored in the database:

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-6.jpg)

From here, the contents can be downloaded or viewed. Here’s a view of one specific folder:

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-7.jpg)

To view header detail belonging to the email, select an email from the list and then click Header Detail:

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-8.jpg)

To view the message text, click Message Text Preview:

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-9.jpg)

Exit back to the previous screen. To view the email in full, click View Email, which will download the .eml file and sent it to an email viewer. The viewer will be installed on the desktop unless it is already there. The viewer does not have the ability to send an email, only to look at it, so it is safer to use than full-featured email viewers. The viewer also makes it easy to access attachments to the email.

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-10.jpg)

Exit out of the viewer, then exit back to this screen and click Download:

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-11.jpg)

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-12.jpg)

Select one or more labels by clicking within the left pane, and then clicking the Select button to move it to the right pane. Be sure to indicate the destination folder on the desktop that the files will be sent to. Clicking OK on this screen will begin the download. The email will be exported as .eml files to the location you chose. The folder directory at that location will reflect the domain name, account name, and thereunder the label name associated with an email. If an email is associated with more than one label, it will be downloaded more than once and placed in its directory structure for that label.

Choose Cancel to exit back to the previous screen. Since your session is connected to the email account, an email can be sent from within the AXAEM interface using that account. Click on the Send Email option:

![SIP Export Gmail](https://archives.utah.gov/community/axaem/files/electronic-export-gmail-13.jpg)

To cancel out of this screen click the red X Cancel button on the toolbar.

Click Cancel to return to the Export Menu.

Click Export Metadata to CSV under the Object Groups Option:



