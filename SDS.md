# SDS - Software Design Specification
### [Main Page](https://github.com/MichaLasry/ImageTalke/wiki/Main-Page)
Introduction Document Goals

Main Product Features & Capabilities
# Diagram:
# UML Modeling

### [Deployment Diagrams](https://github.com/MichaLasry/ImageTalke/wiki/Deployment-Diagrams)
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



