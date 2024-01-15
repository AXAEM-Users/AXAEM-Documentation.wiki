Retention schedules in AXAEM can be tightly linked with bibliographic records, using Series Input for data entry, or they can be more general, applicable to all record creators or just specific entities. The Schedules module provides a space for versioning schedule changes, as well as combining or splitting schedules, and discontinuing those no longer in use. In addition, it automates the approval process, and any associated workflows.

![Schedules Menu](https://axaemarchives.utah.gov/community/axaem/files/schedules-tab1.jpg)

General schedules can be maintained two different ways. The traditional option is to create a schedule category such as Financial Records, and then create individual items and sub-items within that schedule. A newer way of thinking about schedules is to just create items without being inside of a larger schedule framework, then tag each item with one or more categories, which then become filter options in a search engine. AXAEM supports both approaches. Utah uses the latter option.

Click Maintain Individual General Schedule Items

![Schedules Items](https://axaemarchives.utah.gov/community/axaem/files/schedules-individualitems-link.jpg)

![Individual Items](https://axaemarchives.utah.gov/community/axaem/files/schedules-grsitems.jpg)

Each version of each item is listed separately. The amendment number identifies which is the latest. Filters can be set to only display active items. Click once on an item for buttons below to become enabled.

![Amend Item](https://axaemarchives.utah.gov/community/axaem/files/schedules-amenditem.jpg)

Click Amend Item. To change data, discontinue an item, or consolidate it with another item, an amendment must be created first.

![Amend Item](https://axaemarchives.utah.gov/community/axaem/files/schedules-amenditem-detail.jpg)

Edit any details that need to be changed. While an item is in Draft status, everything is editable. A new item or amendment may also be deleted while in draft status. By default, this screen is in Inquire Mode. Click Edit to make changes to the item title, effective dates (which impact an item's Active state after being finalized), and identifiers. Click Save to save your changes. 

![Edit Item](https://axaemarchives.utah.gov/community/axaem/files/schedules-individualitem-edit.jpg)

Return to the Detail screen and click Item Description, and then Edit to be in Change Mode.

![Edit Description](https://axaemarchives.utah.gov/community/axaem/files/schedules-individualitem-description.jpg)

Make changes to the description, or copy text from another location and click OK to save your changes.

Click the Retention & Disp button to edit the retention, and click Edit to be in Change Mode.

![Retention](https://axaemarchives.utah.gov/community/axaem/files/schedules-individualitem-retention.jpg)

The retention elements are divided into two sections for situations when you need to express "Retain for 7 years, or 3 years after case is closed." Most times, only the first retention section is used. In the Retention dropdown field, note the options available:

![Retention](https://axaemarchives.utah.gov/community/axaem/files/schedules-individualitem-retdropdown.jpg)

Retention statements will not publish correctly unless the appropriate choice is made here. If a conditional statement should display, choose "time plus event." If only time units should display, choose "time unit." Then indicate the actual time units and events. The Event field will not be enabled unless the retention field indicates one should exist. Event is also a data-lookup field, so that statements are standardized.

Click the dropdown field for Disposition:

![Disposition](https://axaemarchives.utah.gov/community/axaem/files/schedules-individualitem-disposition.jpg)

The options here include "destroy", "transfer to Archives", or "may transfer". The "may transfer" option refers to conditions where the record is permanent, but the creating entity may choose to keep and preserve them, or transfer the records (or a specific media format) to the Archives for those services. Click OK to save your changes.

Several different types of notes can be added to the item, and work similarly to editing an item's description. Click Record Tags.

![Record Tags](https://axaemarchives.utah.gov/community/axaem/files/schedules-individualitems-recordtags.jpg)

Click Add.

![Record Tags](https://axaemarchives.utah.gov/community/axaem/files/schedules-individualitems-addtags.jpg)

Pick a tag from the data lookup list. An authority file of these terms exists to support efficient filtering and avoid synonyms. Click the magnifying glass to the right of the Tag field to access the list. Note that removing a tag from one amendment does not remove it from all amendments. Save your changes, then click Cancel to return to the Detail screen.

![Record Tags](https://axaemarchives.utah.gov/community/axaem/files/schedules-individualitems-recordtags-list.jpg)

Click Indexing Terms, and then click New to add a new term. Indexing terms are free-form and could be submitted by external users through a web form. They may also be associated with a particular vocabulary. They are there to provide keywords to a search engine so that users can more easily find the items they are looking for. AXAEM uses Solr as its search engine. Click OK to save your changes, and Cancel when your terms are complete.

![Indexing Terms](https://axaemarchives.utah.gov/community/axaem/files/schedules-individualitems-indexing.jpg)

After editing an amendment, click OK to go back to the previous screen (the table displaying all items), and notice which other buttons have now become enabled (Discontinue, Consolidate, etc.).

![Amend Item](https://axaemarchives.utah.gov/community/axaem/files/schedules-amenditem2.jpg)

To merge or split items, click Consolidate Item.

![Amend Item](https://axaemarchives.utah.gov/community/axaem/files/schedules-consolidate.jpg)

In the bottom pane, it is displaying all eligible items available for consolidating into, meaning those with an amendment that has not yet been finalized. Both the "from" and "to" sides of the consolidation must have an amendment created first before the consolidation action takes place. If a schedule is being split between one or more other schedules, all of them must have a new amendment first, even if other content is not changing. The item or items that you want to consolidate an item into must be a general retention schedule (GRS) item and must have a status of Draft, Ready to Submit, or Approved. So, the only items that should be listed in the bottom pane are GRS items that are in the process of being amended. When you consolidate an item into another item, the status of the target item is changed back to Draft if it is not already Draft. The reasoning here is that by consolidating an item into it you may have broadened the scope of the item to include additional records and the updated item should be reviewed and approved. Select a row from the bottom pane and click Add Item. If an item is being consolidated into more than one item (i.e. being split into two new or otherwise existing items), add more.

![Consolidate Item](https://axaemarchives.utah.gov/community/axaem/files/schedules-consolidate2.jpg)

A popup will display a warning:

![Consolidate Item](https://axaemarchives.utah.gov/community/axaem/files/schedules-consolidate3.jpg)

Click Yes, and the item will be displayed in the top pane. The actual consolidation of items will not be finished until the status of both amendments becomes finalized, although approval can be sent through simple workflows instead of more complex ones. Click OK to return to the previous screen.

Double-click a row (or click View) to return to the item detail page, then click Item Status:

![Item Status](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemstatus.jpg)

The default mode is Inquire. Click Edit to make changes.

![Item Status](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemstatus-editdraft.jpg)

When an item in is Draft status, the only status update that can be made is to change it to Ready to Submit. This status indicates that necessary changes have been made, but the schedule has not yet been submitted to approving authorities. Click Save to save the change. 

![Item Status](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemstatus-readytosubmit.jpg)

If you click on Item Status again, more options are available on the Item Status dropdown field: Draft, Ready to Submit, and Submitted. If saved back to Draft, the schedule can be edited again or deleted. If Submitted is selected, other fields immediately open up for editing, to include an approval workflow.

![Item Status](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemstatus-submitted.jpg)

Select who the schedule should be submitted to. A default workflow will automatically appear, or it can be edited by clicking the Assign a Workflow button.

![Item Status](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemstatus-submittedto.jpg)

Save the Submitted status and go back into the Status screen. If any approval workflow steps have started, click the row for that step and indicate Item Started, Item Approved, or Item Denied by clicking the associated button:

![Item Status](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemstatus-workflows.jpg)

Workflow steps can also be edited through the State Records Committee menu and associated screens, which handles approvals as a batch. When an item has been approved at all points in the workflow, the status can be changed to Approved. Be sure that all approval dates have been entered. The Decision Date field is for marking a local approval that updates the item but does not change the retention approval date received from an official governing body. After the approval status has been saved, the next status available is Finalized. Until an item is finalized, it is not complete. State Records Committee actions will Approve and Finalize in a single step for efficiency, but they can be done separately in this window.

Underneath the workflow steps in the Item Status screen are a set of buttons:

![Workflow Buttons](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemstatus-workflow-buttons.jpg)

The first one that looks like a plus sign allows you to add additional workflow steps. The button with the minus sign allows you to delete a workflow step. The button with the pencil allows you to edit one. Click a row in the workflow table and then click the pencil button:

![Workflow Detail](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemstatus-workflow-detail.jpg)

This screen allows you to indicate how email notifications should be sent out when the status of a schedule changes, as well as upload documentation associated with approvals. Click the Plus sign button under the Email section.

![Email](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemstatus-workflow-email.jpg)

The Event Type corresponds with the status category, such as Submitted or Approved. Email addresses can come from an existing mailing list record, or be added directly here. Click OK to save your changes or Exit to cancel.

Click on the Plus sign button under Related Documents section.

![Email](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemstatus-workflow-upload.jpg)

Attach any documents you like and click Upload.

Workflow steps appear in an order that has been pre-established. The level numbers that appear will group steps so that all steps with a Level 1 must take place before before steps with a Level 2. You may rearrange the order of these steps by using the button with the Down Arrow. (If the row you pick isn't the first one, an Up Arrow will appear for your use as well.)

Click Cancel until you return to the Schedules Menu.

Click Maintain Schedule Items (Access by Key).

![Schedules Items](https://axaemarchives.utah.gov/community/axaem/files/schedules-maintainbykey-link.jpg)

![Schedules Items](https://axaemarchives.utah.gov/community/axaem/files/schedules-maintainbykey.jpg)

The default key being used here is the Item ID, which is a local identifier. It might be populated with a series number, if using the Schedules module to edit record-specific schedules, or an old general schedule number, such as SG-1-34. To change the lookup key or sort order, click Change Key on the toolbar (or press F3). This will bring up a list of alternative keys to use instead. Click Disposition Authority.

![Change Key](https://axaemarchives.utah.gov/community/axaem/files/schedules-maintainbykey-selectpath.jpg)

![Disposition Authority](https://axaemarchives.utah.gov/community/axaem/files/schedules-maintainbykey-dispauth.jpg)

Type a disposition authority identifier, in this example GRS-1721 and click OK.

![Disposition Authority](https://axaemarchives.utah.gov/community/axaem/files/schedules-maintainbykey-grs-1721.jpg)

Click OK again, and you will be taken to the detail page for that item.

![GRS-1721](https://axaemarchives.utah.gov/community/axaem/files/schedules-grs-1721-detail.jpg)

Click Cancel and return to the Schedules Menu.

Click Schedule Items Revision Status Table.

![Status Table](https://axaemarchives.utah.gov/community/axaem/files/schedules-statustable-link.jpg)

![Status Table](https://axaemarchives.utah.gov/community/axaem/files/schedules-statustable.jpg)

Click a row and the buttons below will become enabled, depending on the status of the item.

Click Exit and return to the Schedules Menu.

![Update](https://axaemarchives.utah.gov/community/axaem/files/schedules-update-link.jpg)

This update process will change the value of the Active checkbox on an item based upon the effective dates placed on the item. The update runs automatically every day, but can be launched by users if there is a need. It takes a few minutes to run.

To create subject/function-based categories for schedules, click Maintain Schedule / Item Tags.

![Item Tags](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemtags-link.jpg)

![Item Tags](https://axaemarchives.utah.gov/community/axaem/files/schedules-itemtags.jpg)

These tags will be used as facets in the [online search engine](https://axaemarchives.utah.gov/solr/axaem/GRSItem) for schedules.

![Search Engine](https://axaemarchives.utah.gov/community/axaem/files/schedules-solr.jpg)

Click Maintain Schedule / Item Approval Entities.

![Approval Entities](https://axaemarchives.utah.gov/community/axaem/files/schedules-approvalentities-link.jpg)

![Approval Entities](https://axaemarchives.utah.gov/community/axaem/files/schedules-approvalentities.jpg)

List each approval body that can make official decisions about retention schedules. The Applicable Revision Types field accepts values of "All Revision Types" and "Edited Items Only." The Approval Requirements field accepts values of "Workflow Required", "Workflow Optional", "Entity Approval", and "Entity Auto-Approval." These options influence the steps that are automatically assigned when a user chooses the approval body to send an item to. Click Close to return to the Schedule Menu.

Click Maintain Approval Signature Blocks.

![Signature Blocks](https://axaemarchives.utah.gov/community/axaem/files/schedules-signatureblocks-link.jpg)

![Signature Blocks](https://axaemarchives.utah.gov/community/axaem/files/schedules-signatureblocks.jpg)

This input process provides options to print signature blocks on selected reports, and determine where on the page they will appear. These decisions can be called within a report's query:

![Signature Blocks](https://axaemarchives.utah.gov/community/axaem/files/schedules-signatureblocks-print.jpg)

Click Cancel and return to the Schedules menu. Click State Records Committee Meetings.

![SRC Meetings](https://axaemarchives.utah.gov/community/axaem/files/schedules-srcmeetings-link.jpg)

![SRC Meetings](https://axaemarchives.utah.gov/community/axaem/files/schedules-srcmeetings.jpg)

This option is also available from the State Records Committee Menu and is described in a separate document. It is linked here for convenience in viewing where schedules are in the approval workflow.

Click Cancel and return to the Schedules menu. Click Maintain Workflow Templates.

![Workflow Templates](https://axaemarchives.utah.gov/community/axaem/files/schedules-workflowtemplates-link.jpg)

![Workflow Templates](https://axaemarchives.utah.gov/community/axaem/files/schedules-workflowtemplates.jpg)

Click Edit to go into Change Mode.

![Workflow Templates](https://axaemarchives.utah.gov/community/axaem/files/schedules-workflowtemplates-change.jpg)

Workflows for any approval process can be simple or elaborate. If multiple signatures need to be gathered, and in a particular sequence, then it is a little more elaborate. Provide a descriptive name for the workflow, which will display on certain screens that reference it. You can make a template active or inactive through the checkbox. If an approval body always follows a particular workflow, then you can set one up as the default, and also set up other workflows as alternates for special circumstances. Identify which approval body should use this workflow. Within the table, there are buttons below that allow you to add or delete steps, or move them around in the list, as well as determine the level that a step should be. Levels are used to control sequence. Every item with the same level can happen in any order, and lower numbers must always be completed before higher level numbers can begin. The Approval Type is the manner in which approval is received. The Rcpt column stands for Receipt Required, meaning a signature is required to be received. The Sched checkbox stands for Scheduled, meaning the approval body schedules meetings to determine approval.

Click Cancel and return to the Schedules Menu.

Click Maintain Workflow Approval Steps.

![Approval Steps](https://axaemarchives.utah.gov/community/axaem/files/schedules-approvalsteps-link.jpg)

![Approval Steps](https://axaemarchives.utah.gov/community/axaem/files/schedules-approvalsteps.jpg)

Select a record, or add new.

![Approval Steps](https://axaemarchives.utah.gov/community/axaem/files/schedules-approvalsteps-select.jpg)

Click on the Edit button below the Approval Step Detail section. Edit any metadata needed, which serve as default settings for this approval step. To include sending an email as part of the approval process, click the + button in the email section.

![Approval Steps](https://axaemarchives.utah.gov/community/axaem/files/schedules-approvalsteps-email.jpg)

The Specify Event Type field offers these options:
* Submission
* Approval
* Denial

The Position within Entity field offers these options:
* Records Officer
* Records Contact
* State Records Committee
* Chief Admin Officer
* Chief Exec Officer
* Records Center Contact
* Director
* Responsible Authority
* Micrographics Contact
* GRAMA Officer
* Rec Officer Training
* Contact is Entity
* Transfer Agent
* Donor
* Agency Portal User

You may either identify people by position above, or an individual contact already identified in the Mailing List, or simply provide an email address without adding them to the Mailing List. An email will be sent when the event (submission, approval, denial) has happened. 

Click OK to save your changes or Exit to Cancel.

The email text is contained in email template files found in the Schedules Menu, File Maintenance tab.

Click E-Mail Message Templates.

![Email Templates](https://axaemarchives.utah.gov/community/axaem/files/schedules-emailtemplates-link.jpg)

![Email Templates](https://axaemarchives.utah.gov/community/axaem/files/schedules-emailtemplates.jpg)

Click Add in the Email Template Name section.

![Email Templates](https://axaemarchives.utah.gov/community/axaem/files/schedules-emailtemplates-add.jpg)

Click OK to save your template name. Select the template you just added, and then click Add in the Email Template in Each Repository section.

Provide an email address that this email will be sent from. Gmail accounts need to have their authentication tokens already stored in AXAEM. Provide a subject and body of the message. Click Save to save the information.

Return to the Schedules Menu, Manage tab.

Click Maintain Workflow Approval Reviewers.

![Approval Reviewers](https://axaemarchives.utah.gov/community/axaem/files/schedules-approvalreviewers-link.jpg)

![Approval Reviewers](https://axaemarchives.utah.gov/community/axaem/files/schedules-approvalreviewers.jpg)

This provides a list of approval bodies, and indicates whether or not that body's decision should always stand as the "approval date" for retention even if minor changes to other data elements are approved by a different approval body, such as an internal committee. If the Update Approval Data checkbox is checked, then subsequent decisions and approvals by this body will update the retention approval date. If the approval body is associated with regularly scheduled meetings, then you may select the record and drill down to see meeting times.

![Approval Meetings](https://axaemarchives.utah.gov/community/axaem/files/schedules-approvalreviewers-meetings.jpg)
