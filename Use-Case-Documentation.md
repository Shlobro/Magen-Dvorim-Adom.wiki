## System Actors

1. **Users** – Submits requests

2. **Volunteer** – Accepts tasks and updates swarm statuses.

3. **Coordinator** – Assigns volunteers, manages swarm reports.

4. **Admin** - Can edit the database and add users.

4. **Database** – Stores all information securely.



## Use-Case UML

![](https://github.com/Shlobro/Magen-Dvorim-Adom/blob/main/magen%20dvorim%20adom%20use%20cases%20updated%202.png?raw=true)

# Use-Case Templates

## Global Use Case: User Login
**Name:** User Login
**Brief Description:**
- A system user (Coordinator, Volunteer, or Admin) logs into the platform to access their designated functionalities based on their role.

**Actors:** Coordinator, Volunteer, Admin
**Preconditions:**
- The user is registered in the system.
- The user has valid login credentials (email and password or phone number and code).
- The system is online and accessible.

**Basic Flow:**
1. The user navigates to the login screen.
2. The user enters their credentials.
3. The system validates the credentials.
4. The system authenticates the user and redirects them to their role-specific dashboard.

**Alternate Flows:**
- User uses two-factor authentication (2FA) via SMS or email.
- User logs in via social account or OTP (if supported).

**Exception Flows:**
- Incorrect credentials are provided (system prompts for retry).
- User account is locked (system displays relevant message).
- Network/server error during login (system suggests trying again later).

**Postconditions:**
- The user is logged into the system with access to features permitted by their role.

## User Use cases:

### Use Case 1: Accessing the Website
**Name:** Access Website  
**Brief Description:** A user accesses the website to interact with the system.  
**Actors:** User  
**Preconditions:**  
- The website is live and operational.  
- The user has an internet connection.  
**Basic Flow:**  
- The user clicks on the provided website link.  
- The system redirects the user to the homepage.  
- The user navigates to different sections as needed.  
**Alternate Flows:**  
- The user accesses the website from a mobile device.  
**Exception Flows:**  
- The website is down or inaccessible.  
- The user has a poor internet connection.  
**Post Conditions:**  
- The user successfully reaches the website.

### Use Case 2: Access and Submit Inquiry with Photo Attachment

**Name:**  
Access and Submit Inquiry with Photo Attachment

**Brief Description:**  
A user accesses the website, fills out the inquiry form, and attaches a required photo as part of the submission process.

**Actors:**  
- User

**Preconditions:**  
- The website is accessible.  
- The inquiry form is available within the website.  
- The system supports photo uploads, and attaching a photo is mandatory.

**Basic Flow:**  
- The user accesses the website.  
- The user navigates to the inquiry submission form.  
- The user fills in all the required fields on the form.  
- The user selects the option to upload a photo.  
- The user chooses a photo from their device.  
- The system validates the form fields and the attached photo.  
- The user submits the inquiry form.  
- The system stores the submitted inquiry and the attached photo.

**Alternate Flows:**  
- **Save as Draft:**  
  The user opts to save the inquiry form as a draft to complete or modify it later.  
- **Multiple Photo Uploads:**  
  Although a photo is required, if the system allows, the user may attach additional photos.

**Exception Flows:**  
- **Incomplete Form Submission:**  
  If the user submits the form without filling all required fields, the system displays an error and prevents submission.  
- **Missing Photo Attachment:**  
  If the user attempts to submit the inquiry without attaching the required photo, the system displays an error message and rejects the submission.  
- **Photo Upload Issues:**  
  If the photo format is unsupported or the file size exceeds the allowed limit, the system rejects the photo upload and prompts the user to resolve the issue.  
- **System Error:**  
  If the system encounters an error during the submission process, the inquiry (and any attached photo) is not processed, and the user is informed of the error.

**Post Conditions:**  
- The inquiry is successfully submitted and recorded in the system along with the attached photo.  
- In the case of errors, the inquiry is not submitted, and the user receives an appropriate error message.

### Use Case 3: Submitting Feedback
**Name:** Provide Feedback  
**Brief Description:** The user submits feedback about their experience with the system.  
**Actors:** User  
**Preconditions:**  
- The feedback form is available to the user.  
**Basic Flow:**  
- The user navigates to the feedback section.  
- The user enters comments and ratings.  
- The user submits the feedback.  
- The system stores the feedback for review.  
**Alternate Flows:**  
- The user submits feedback via an alternate channel (e.g., email).  
**Exception Flows:**  
- The feedback submission fails due to a system error.  
**Post Conditions:**  
- The feedback is recorded and available for analysis.

# Coordinators Use Cases:

### Use Case 1: Coordinator Login
**Name:** Login  
**Brief Description:** The coordinator logs into the system to manage inquiries and volunteers.  
**Actors:** Coordinator  
**Preconditions:**  
- The system is online and accessible.  
**Basic Flow:**  
- The coordinator enters login credentials.  
- The system verifies the credentials.  
- The coordinator gains access to the system.  
**Alternate Flows:**  
- The coordinator logs in using a saved session.  
**Exception Flows:**  
- Incorrect credentials prevent login.  
- The system is temporarily unavailable.  
**Post Conditions:**  
- The coordinator is authenticated and can manage inquiries and volunteers.

### Use Case 2: Receiving an Inquiry from a User
**Name:** Receive Inquiry from User  
**Brief Description:** The coordinator receives an inquiry that has been submitted by a user.  
**Actors:** Coordinator  
**Preconditions:**  
- The inquiry system is operational.  
- Users have submitted inquiries.  
**Basic Flow:**  
- The system notifies the coordinator of a new inquiry.  
- The coordinator reviews the inquiry details.  
- The inquiry is processed or assigned to a volunteer.  
**Alternate Flows:**  
- The coordinator manually searches for inquiries.  
**Exception Flows:**  
- The inquiry submission is incomplete.  
- System errors prevent the inquiry from being accessed.  
**Post Conditions:**  
- The inquiry is acknowledged and ready for processing.

### Use Case 3: Assign and Send Inquiry to Volunteer
**Name:** Assign and Notify Volunteer
**Brief Description:**
- The coordinator selects an available volunteer to handle a bee swarm inquiry and ensures that the volunteer receives all necessary details to take action.
**Actors:** Coordinator
**Preconditions:**
- Volunteers are registered and available in the system.
- The inquiry has not yet been assigned.
- Volunteer contact information is available.

**Basic Flow:**
1. The coordinator searches for available volunteers based on location, experience, and availability.
2. The coordinator selects a suitable volunteer.
3. The system assigns the inquiry to the chosen volunteer.
4.The system automatically sends the inquiry details to the volunteer via SMS/email/notification.
5. The volunteer acknowledges receipt of the inquiry.
**Alternate Flows:**
- The coordinator chooses to auto-assign the volunteer using the system's recommendation algorithm.
- The system automatically sends the notification without manual confirmation.
**Exception Flows:**
- No volunteers are available to handle the inquiry.
- The selected volunteer declines or does not respond.
- The notification fails to deliver.
**Postconditions:**
- The inquiry is successfully assigned and delivered to a volunteer who is ready to handle it.

### Use Case 4: Managing Inquiries and Volunteers
**Name:** Manage Inquiries and Volunteers  
**Brief Description:** The coordinator oversees both inquiries and volunteer assignments.  
**Actors:** Coordinator  
**Preconditions:**  
- The system provides access to inquiry and volunteer data.  
**Basic Flow:**  
- The coordinator accesses the inquiry management system.  
- The coordinator updates inquiry statuses.  
- The coordinator assigns or reassigns volunteers.  
- The system saves all updates.  
**Alternate Flows:**  
- The coordinator reviews historical inquiry records.  
**Exception Flows:**  
- The system does not allow modifications due to an error.  
**Post Conditions:**  
- Inquiries and volunteer assignments are successfully updated.

### Use Case 5: Receiving an Inquiry Summary from a Volunteer
**Name:** Receive Inquiry Summary from Volunteer  
**Brief Description:** The coordinator receives a summary report from a volunteer after they have handled an inquiry.  
**Actors:** Coordinator  
**Preconditions:**  
- The volunteer has completed their task.  
**Basic Flow:**  
- The volunteer submits a summary report.  
- The coordinator reviews the submitted summary.  
- The system logs the completion status.  
**Alternate Flows:**  
- The coordinator requests additional details from the volunteer.  
**Exception Flows:**  
- The volunteer does not submit the summary on time.  
**Post Conditions:**  
- The inquiry status is updated with the final report.

### Use Case 6: Register as a Coordinator
**Name:** Coordinator Registration  
**Brief Description:** A prospective coordinator creates their own account within the system, providing the necessary information to gain access to inquiry and volunteer management functionalities.  
**Actors:**Coordinator  
**Preconditions:**  
- The system is online and accessible.  
- The coordinator has permission or is allowed by policy to self-register. (For instance, there might be an “invite code,” a link provided by an admin, or an open registration portal.)  
**Basic Flow:**  
- The coordinator visits the registration page or portal designated for coordinators.  
- The coordinator enters required information (e.g., name, email, desired credentials, any unique registration code if applicable).  
- The system validates the submitted data (checks for duplicates, validates email, etc.).  
- The system either immediately creates the coordinator account or places it into a “pending approval” state, depending on organizational policies.  
- The coordinator receives confirmation (e.g., a notification on-screen or an email) that the registration has been completed or is pending review.  
**Alternate Flows:**  
- **Editing Registration Information Before Final Submission:**  
  - The coordinator realizes some details need correction (e.g., name spelling).  
  - The coordinator edits and updates the form.  
  - The system proceeds with validation once the coordinator resubmits.  
- **Admin Approval Needed:**  
  - The coordinator’s registration is placed into a pending state.  
  - An admin reviews the registration request.  
  - Upon approval, the system notifies the coordinator that the account is active.  
**Exception Flows:**  
- Incomplete Registration Data: The coordinator omits required fields; the system highlights missing information and prompts for completion.  
- Duplicate or Invalid Credentials: The email or username is already in use, or fails validation; the system rejects the submission and requests a valid alternative.  
- System Error: A technical error prevents the account from being created. The coordinator may be asked to retry after some time or contact support.  
**Post Conditions:**  
- The coordinator either has an active account ready for login or awaits admin approval.  
- The system reflects the updated list of coordinators, with the newly registered coordinator visible (or pending approval if required).

# Volunteer use cases:

### Use Case 1: Volunteer Login
**Name:** Login  
**Brief Description:** The volunteer logs into the system to receive and manage inquiries.  
**Actors:** Volunteer  
**Preconditions:**  
- The volunteer has valid login credentials.  
- The system is online and accessible.  
**Basic Flow:**  
- The volunteer enters their login credentials.  
- The system verifies the credentials.  
- The volunteer gains access to the system.  
**Alternate Flows:**  
- The volunteer logs in using a saved session.  
**Exception Flows:**  
- Incorrect credentials prevent login.  
- The system is temporarily unavailable.  
**Post Conditions:**  
- The volunteer is authenticated and can access assigned inquiries.

### Use Case 2: Volunteer Registration
**Name:** Register as a Volunteer  
**Brief Description:** A new volunteer registers in the system to receive and handle inquiries.  
**Actors:** Volunteer  
**Preconditions:**  
- The registration system is operational.  
**Basic Flow:**  
- The volunteer fills out the registration form.  
- The system validates and stores the information.  
- The volunteer receives a confirmation of successful registration.  
**Alternate Flows:**  
- The volunteer edits the registration details before submission.  
**Exception Flows:**  
- The volunteer provides incomplete or invalid details.  
- The system fails to process the registration.  
**Post Conditions:**  
- The volunteer is successfully registered and can log in.

### Use Case 3: Receiving an Inquiry from the Coordinator
**Name:** Receive Inquiry from Center  
**Brief Description:** A volunteer receives an inquiry that has been assigned by a coordinator.  
**Actors:** Volunteer  
**Preconditions:**  
- The volunteer is logged into the system.  
- The coordinator has assigned an inquiry.  
**Basic Flow:**  
- The system notifies the volunteer of a new inquiry.  
- The volunteer reviews the inquiry details.  
**Alternate Flows:**  
- The volunteer manually searches for available inquiries.  
**Exception Flows:**  
- No inquiries are assigned.  
- System errors prevent the inquiry from being accessed.  
**Post Conditions:**  
- The inquiry is acknowledged and ready for processing.

### Use Case 4: Receiving Additional Inquiry Forms from the Coordinator
**Name:** Receive Additional Inquiry Forms  
**Brief Description:** The volunteer receives additional forms submitted by the coordinator.  
**Actors:** Volunteer  
**Preconditions:**  
- The coordinator has submitted additional information regarding an inquiry.  
- The system is operational.  
**Basic Flow:**  
- The volunteer receives a notification about an additional form.  
- The volunteer reviews the submitted details.  
**Alternate Flows:**  
- The volunteer requests further clarification from the coordinator.  
**Exception Flows:**  
- The form submission is incomplete or unclear.  
**Post Conditions:**  
- The volunteer has access to all necessary information to proceed.

### Use Case 5: Handling an Inquiry & Communicating with the User
**Name:** Handle Inquiry & Communicate with User  
**Brief Description:** The volunteer processes the inquiry and contacts the user if necessary.  
**Actors:** Volunteer  
**Preconditions:**  
- The volunteer has received an assigned inquiry.  
- The system provides contact information if user communication is required.  
**Basic Flow:**  
- The volunteer reviews the inquiry details.  
- The volunteer performs necessary actions to address the inquiry.  
- If needed, the volunteer contacts the user for clarification.  
**Alternate Flows:**  
- The volunteer refers the inquiry to another volunteer or coordinator.  
**Exception Flows:**  
- The user does not respond to communication attempts.  
**Post Conditions:**  
- The inquiry has been processed or is pending further user input.  
- The system reflects the updated status, and the volunteer’s response is documented for future reference.

### Use Case 6: Completing and Submitting an Inquiry Summary
**Name:** Complete & Submit Inquiry Summary  
**Brief Description:** After handling an inquiry, the volunteer submits a summary of their actions and resolution.  
**Actors:** Volunteer  
**Preconditions:**  
- The volunteer has completed their task related to the inquiry.  
**Basic Flow:**  
- The volunteer accesses the summary submission section.  
- The volunteer fills in the required details about the resolution.  
- The system stores and logs the summary.  
**Alternate Flows:**  
- The volunteer requests a review before submission.  
**Exception Flows:**  
- The system rejects the summary due to missing information.  
**Post Conditions:**  
- The inquiry resolution is documented and ready for review.

### Use Case 7: Respond to Inquiry
**Name:** Respond to Inquiry  
**Brief Description:** A volunteer reviews and responds to a received inquiry, providing necessary assistance or information to the inquiring party.  
**Actors:** Volunteer  
**Preconditions:**  
- A valid inquiry has been assigned to the volunteer (the volunteer is logged in and has access to the system).  
- The inquiry is in a state that requires volunteer response.  
**Basic Flow:**  
- The volunteer opens the assigned inquiry in the system.  
- The system displays all relevant inquiry details (e.g., user information, inquiry description, attached files).  
- The volunteer drafts a response or takes the required action to address the inquiry.  
- The volunteer submits the response through the system.  
- The system logs the response and updates the inquiry status accordingly.  
**Alternate Flows:**  
- **Requesting Clarification:**  
  - The volunteer determines that the inquiry lacks sufficient details.  
  - The volunteer requests additional information from the user or a coordinator before finalizing the response.  
- **Redirecting to Another Volunteer:**  
  - The volunteer realizes that the inquiry is outside their expertise or jurisdiction.  
  - The volunteer forwards the inquiry to a qualified volunteer or coordinator.  
**Exception Flows:**  
- System Unavailable: The volunteer cannot access the inquiry due to technical issues; the system notifies the volunteer to try again later.  
- User Non-Responsive: The volunteer attempts to reach the user for clarification or confirmation but receives no response within a set timeframe.  
**Post Conditions:**  
- The inquiry has been responded to, or is pending further input (e.g., awaiting user clarification).  
- The system reflects the updated status, and the volunteer’s response is documented for future reference.

# Admin use cases:

### Use Case 1: System Management
**Name:** Manage System  
**Brief Description:** The admin manages system settings, configurations, and overall functionality to ensure smooth operations.  
**Actors:** Admin  
**Preconditions:**  
- The admin has logged into the system with the necessary permissions.  
- The system is online and operational.  
**Basic Flow:**  
- The admin accesses the system management panel.  
- The admin reviews system settings and configurations.  
- The admin makes necessary updates or adjustments.  
- The system saves and applies changes.  
**Alternate Flows:**  
- The admin schedules maintenance tasks for future execution.  
**Exception Flows:**  
- System changes fail due to incorrect configurations.  
- Unauthorized access prevents changes.  
**Post Conditions:**  
- The system is updated and operates according to the latest configurations.

### Use Case 2: Managing Coordinators
**Name:** Manage Coordinators  
**Brief Description:** The admin manages the coordinators responsible for handling inquiries and volunteers.  
**Actors:** Admin  
**Preconditions:**  
- The admin has access to coordinator management functionalities.  
**Basic Flow:**  
- The admin navigates to the coordinator management section.  
- The admin reviews the list of coordinators.  
- The admin adds, updates, or removes coordinators as needed.  
- The system stores and applies changes.  
**Alternate Flows:**  
- The admin reassigns roles or permissions for coordinators.  
**Exception Flows:**  
- The system prevents changes due to insufficient permissions.  
- A coordinator removal is blocked if they have active assignments.  
**Post Conditions:**  
- The coordinator list is updated and reflects the latest organizational structure.
