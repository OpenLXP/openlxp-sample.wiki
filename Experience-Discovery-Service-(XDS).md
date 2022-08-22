## About 

The Experience Discovery Service (XDS) is split into 2 parts; the backend APIs (known as XDS Backend), and the User Interface (known as XDS UI).  XDS allows users to search for experiences, collect and share them in Interest Lists, allows admins to highlight specific experiences, and specify what metadata about an experience to display.  

## [XDS Backend](https://github.com/OpenLXP/openlxp-xds)
### Installation

1. Clone the Github repository:

    https://github.com/OpenLXP/openlxp-xds.git

2. Open terminal at the root directory of the project.
    
    example: ~/PycharmProjects/openlxp-xds 

3. Run command to install all the requirements from requirements.txt 
    
    docker-compose build .

4. Once the installation and build are done, run the below command to start the server.
    
    docker-compose up

5. Once the server is up, go to the admin page:
    
    http://localhost:8100/admin (replace localhost with server IP)


### Configuration

1. On the Admin page, log in with the admin credentials 


2. `Add xds configuration`: Configure Experience Discovery Service (XDS):
    
    `Default user group`: Select a group for new users to be assigned to automatically.

    `Target xis metadata api`: Metadata API Endpoint to connect to on an XIS instance.

    `Target xse host`: Hostname and port of XSE instance to use.

    `Target xse index`: Index of data to use on XSE instance.


3. `Add xdsui configuration`: Configure Experience Discovery Service - User Interface (XDS-UI): 

    `Search results per page`: Number of results that should be displayed on a search page on the UI.

    `Xds configuration`: Select the XDS Configuration to use.

    `Course img fallback`: Image to use if no image is supplied in the experience


4. `Add Course information mappings`: Configure Course Information Mapping:
    
    `Course title`: The mapping of the field to use as a title within XSE.

    `Course description`: The mapping of the field to use as a description within XSE.

    `Course url`: The mapping of the field to use as a URL within XSE.

    `Course code`: The mapping of the field to use as a code within XSE.

    `Course startDate`: The mapping of the field to use as a start date within XSE.

    `Course endDate`: The mapping of the field to use as an end date within XSE.

    `Course provider`: The mapping of the field to use as a provider within XSE.

    `Course instructor`: The mapping of the field to use as an instructor within XSE.

    `Course deliveryMode`: The mapping of the field to use as a delivery mode within XSE.

    `Course thumbnail`: The mapping of the field to retrieve a thumbnail from within XSE.


5. `Add course spotlight`: Configure Spotlight Courses in XDS-UI:

    `Course id`: The ID of the course to add.

    `Active`: Whether this course should be shown in the Spotlight Courses section.


6. `Add search filter`: Configure Search Filters in XDS-UI:

    `Display name`: The name to use to label the filter in the UI.

    `Field name`: The name of the field in ElasticSearch.

    `Xds ui configuration`: Select the XDS UI Configuration to use.

    `Filter type`: The type of filter to use.

    `Active`: Whether this filter should be shown in the search results page.


7. `Add sender email configuration`: Configure the sender email address from which conformance alerts are sent.


8. `Add receiver email configuration`: 
Add an email list to send conformance alerts. When the email gets added, an email verification email will get sent out. In addition, conformance alerts will get sent to only verified email IDs.


9. `Add email configuration`: To create customized email notifications content.
    
    `Subject`:  Add the subject line for the email. The default subject line is "OpenLXP Conformance Alerts."

    `Email Content`: Add the email content here. The  Email Content is an optional field. 	
        Note: When the log type is Message, Message goes in this field. 

    `Signature`: Add Signature here.

    `Email Us`: Add contact us email address here.

    `FAQ URL`: Add FAQ URL here.

    `Unsubscribe Email ID`: Add email ID to which Unsubscriber will send the emails.

    `Logs Type`: Choose how logs will get sent to the Owners/Managers. Logs can be sent in two ways Attachment or Message.

    For Experience Index Agents, and Experience Index Services, choose Attachment as a log type.

    For Experience Management Service and Experience discovery services, choose Message as a log type. 

    `HTML File`: Upload the HTML file here, this HTML file helps to beautify the email body.

    Please take the reference HTML file from the below path.

    https://github.com/OpenLXP/openlxp-notifications/blob/main/Email_Body.html

    In the above reference HTML file, feel free to add your HTML design for the email body.

        Note: Do not change the variables below as they display specific components in the email body.

        <p>{paragraph:}</p>
        {signature:}
        <a href="mailto: {email_us:}">
        <a href="{faq_url:}" >
        <a href="mailto: {unsubscribe:}">

## [XDS UI](https://github.com/OpenLXP/openlxp-xds-ui)
### Installation
### [Configuration](https://github.com/OpenLXP/openlxp-xds-ui#readme)