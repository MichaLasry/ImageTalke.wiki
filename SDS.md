# SDS - Software Design Specification
## Introduction Document Goals
This document will outline in detail the software architecture and design for the Project 'Image Talk' web application. This document will provide several views of the system's design in order to facilitate communication and understanding of the system. It intends to capture and convey the significant architectural and design decisions that have been made for this project.

### Main Product Features & Capabilities
* **Chat system** - Another primary requirement made by the client is the ability to send instant messages between Therapist and Patient.

 **The risk is answered**: There is a difference between the therapist's relationship with the patient and between the patient and the therapist.
Both parties will use with WhatsApp, and messages get pushed to the top when new messages come in.
When the patient wants to send a message to the therapist he creates a sentence and sends to the appropriate contact, the sentence is sent when it is written (after conversion of the images) by WhatsApp.
When the contact wants to send a message to the patient, they will send the message via a recording in WhatsApp.

this risk is **Critical**.

* **user interface** - present all the user's relevant data in a concise and easy to understand manner.

 **The risk is answered**: the risk of making the user experience too cumbersome. the patients are not "professionals" so they simply want to sent the needed information as fast as possible. The user interface will be centralized and easy to understand.

this risk is **Medium**.

* **Inserting a new picture** - When a contact adds a picture to the patient to the database, the system may not recognize the image and there will be a problem converting the sentence.

**The risk is answered**: When a contact inserts a picture into the application repository it will be forced to insert a caption or soundtrack describing the image.

this risk is **Low**.

* **Inability to express** - when the patient can not express himself by the given images.

**The risk is answered**: The application will have an SOS button to read the desired contact.

this risk is **Critical**.

# UML Modeling

### Deployment Diagrams
![dd (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/ImageTalke/blob/master/2.png)

### CRC Cards & Class Diagrams

![crc (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/ImageTalke/blob/master/1.png)

### Behaviour : Sequence and/or State Diagrams

![bh (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/ImageTalke/blob/master/3.png)

### Persistence
All data will be saved on a **Firebase** database. Database structure:

 **Users**- will include all connections between patient and therapist.

 **WhatsApp**- Messages passed between the patient and the handler will be stored automatically.

 **Contacts**- All the contacts of that patient will be stored.

 **Images**- patient's patient database in order to assemble a sentence.

 **Firebase Auth**- will store the databases of the user name necessary to register.

### Non-functional Requirements

* Firebase and WhatsApp response time will be quick.
* The system will integrate with Firebase database.
* The user interface will be simple and intuitive for use.
* The user will not need to register to the system.

###  Risk Management
<table>
<thead>
<tr>
<th>Risk</th>
<th>Explanation</th>
<th>Severity</th>
<th>Probability</th>
<th>Lowering the risk</th>
<th>Competing</th>
</tr>
</thead>
<tbody>
<tr>
<td>Changing customer requirements.</td>
<td>Customer changes his requirements endangering the project's end date, or the project is carried out not comply with the customer.</td>
<td>1</td>
<td>3</td>
<td>Increase cooperation and coordination with customer expectations. In addition, the development team will work flexibly so that any changes to the customer will be easy to carry out.</td>
<td>Changing the program according to the new requirements, rewriting of some parts.</td>
</tr>
<tr>
<td>Team turnover</td>
<td>Central personality can leave the project which may be a significant risk project’s ending time.</td>
<td>2</td>
<td>2</td>
<td>Share information with crew.</td>
<td>Redistribution of roles in the group.</td>
</tr>
<tr>
<td>Wrong estimation of system's size.</td>
<td>The system is more complex and bigger than we thought initially.</td>
<td>1</td>
<td>3</td>
<td>Requirements document, detailed design.</td>
<td>Reducing customer requirements.</td>
</tr>
<tr>
<td>Development tools do not meet expectations.</td>
<td>System that should help develop not fulfill all our expectations of them. For examples:  Firebase.</td>
<td>1</td>
<td>3</td>
<td>Depth overview about the development tools.</td>
<td>Setting alternative development tools.</td>
</tr>
<tr>
<td>Standing the test of time.</td>
<td>It will cause a delay in the project completion date.</td>
<td>1</td>
<td>2</td>
<td>Prioritizing the customer requirements. Appoint one team member whose job was to analyze the progress.</td>
<td>Reducing customer requirements.</td>
</tr>
<tr>
<td>Team is unfamiliar with development tools.</td>
<td>Lack of familiarity with Firebase and with Angular programming language, may cause a delay at the end of the project.</td>
<td>1</td>
<td>1</td>
<td>Selecting a variety team.</td>
<td>Division to a few teams, where each team member knows to perform the work and is aware to tools he is going to use them. Cooperative learning.</td>
</tr>
</tbody>
</table>

### Product documentation
For starters, we want to edit log in for the user -at the first time that we download the app. the log in will be ask by E-mail address and a code .

An option to enter a new contact:
 we would like to introduce relevant contacts application as teacher, therapist, parents, Etc.
To enter this data entry , go to the Contacts button and click Add/ Remove Contact.

![crc (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/ImageTalke/blob/master/pic2.PNG)



To put together a sentence and send: Go to the main screen and select a contact you want to talk to. select a category, Then select at the beginning of an optional sentence and build a sentence, and then click Send !.

![crc (this one for is taken from basecamp - a project management service)](https://github.com/MichaLasry/ImageTalke/blob/master/pic1.PNG)


All of the screen buttons and app behaviors will be represented by relevant images.

To see recent calls with a contact, tap the contact on the main screen briefly.



