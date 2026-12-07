# The Planet's Prestige - Forensic Investigation  
## Ransom Email and Attachment Report  
*Note this is a fictional demonstration from blueteamlabs.online* 

### Findings  
- The Army Major On Earth received an email message. 
- Sender email and reply-to email are different which potentially may be an attempt to conceal the true sender’s identity. 
- SPF failure was found logged in the .eml file which indicates the sender attempted to impersonate sending from an email server that they were not authorized to send from.
- Email message, ‘Don't Trust Your Eyes’ might indicate a puzzle hiding more information from the email that is not yet obvious.
- Attachment using the PDF file type which needs further investigation

### Investigation Summary  
The email’s sender and reply-to address are not matching, which can be an artifact of the spoofing email service called emkei.cz.
The threat actor's email was sent by the Emkei email service using the IP address 93.99.104.210.  

This IP address was not authorized in the SPF policy of the claimed senders for the domain microapple.com. 
When the receiver’s email service, Google received the email, it ran a SPF authentication check, by comparing the IP address of the connecting sending server with the claimed sender domain’s SPF record.  

In this case the sending server's IP address was not authorized by the domain's SPF policy. Then Google marked the SPF authentication result as a fail recorded in the headers. 
Know that this SPF failure does not immediately mean a malicious sender because even legitimate emails can have SPF failures due to configuration issues.
Examining the message in  the email gave clues to reconsider that the PDF may not be as it seems. After converting the base64 to Hex of the attachment, 
A hex editor revealed the file’s signature was not PDF but a zipped folder. The file extension was changed to match the .ZIP extension. The folder unzipped to show three files. 
The excel file contained a cell with a base64 encoding of the location which the threat actor wished to provide. Files within the folder also contained metadata with the Author's name who is assumed to be the threat actor because their last name matches a pattern in the reply-to email address. 

### Who   
Recipient: themajoronearth@gmail.com  
Spoofed sender email address: billjobs@microapple.com   
Threat actor email from Reply-To field: negeja3921@pashter.com  
Threat actor name from metadata: Pestero Negeja  

### What  
- An email sent to TheArmyMajorOnEarth.  
- Extortion messaging in the body of the email.   
- Attachment with metadata clue to threat actor’s real name.  
- Attachment with encoded message to location of the captives. 

### When    
Email received at Mon, 25 Jan 2021 22:41:18 -0800 (PST)

### Where  
Sent from email service emkei.cz   
Received by email service mx.google.com  
Received-SPF - fail   
Authentication-Results - fail  
Delivered-To address - themajoronearth@gmail.com  

### Why  
The intention was for the threat actor to gather 1 Billion CoCanDs of currency in exchange for the kidnapped CoCanDian citizens.  

### How  
Evidence shows:
- The threat actor sent an email message using the email spoofing service emkei.cz.  
- The email had an attachment appearing to be a PDF but was actually a ZIP.  
- Files that were in the extracted folder contained base64 formatted text that revealed the captive’s location.  
- Metadata from the files revealed the actual name of the threat actor.  

### Recommendations  
- Determine if the recipient opened the email attachment.  
- Escalate this Investigation to an incident.  
- Scan email for malware, and quarantine email if necessary.  
- Search within the organization for other recipients from this email from the sender.  
