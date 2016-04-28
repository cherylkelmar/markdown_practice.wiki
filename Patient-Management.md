There are many things you can do with patients and the below calls should cover most of what you need to get users into our system and manage them. You'll need to be logged in as a clinician or admin with the correct roles in order to use these calls.

##Checking For Patient By E-Mail Address

Before creating a patient or trying to manipulate a patient, it is very helpful to verify that they aren't already in the system. We identify accounts based on the e-mail address they use for login.

To use this endpoint, make a get request to `v2/admin/patients`. Include the query string value  email  with the e-mail address you are checking. If a patient is found, their basic profile information is returned. If the patient does not exist, an error message is returned indicating such.

###Example:

The following is an example of how to check for a patient account with an e-mail address of 'patient@example.com'.

####Request

```
GET https://sandbox.connectedcare.md/api/v2/admin/patients?email=patient@example.com

X-Developer-Id: ****
Authorization: Bearer ****
X-Api-Key: ****
```
####Response (User Found)

```
{
  "data": {
    "firstName": "Example",
    "lastName": "Patient",
    "email": "patient@example.com",
    "dob": "1981-12-10T01:01:01Z",
    "address": "121 W Lexington Dr, Glendale, CA 91203",
    "countryId": 1,
    "timeZoneId": 83,
    "mobileNumberWithCountryCode": "+1-555-555-1212",
    "gender": "M"
  },
  "success": true
}
```
####Response (No User)

```
"Patient user not found."
```
##User Details

For some calls, like making a patient inactive, you'll need more detail than the basic check call returns. For this situation, you can request full detail for a patient's profile.

To use this endpoint, make a get request to  v2/admin/patients/onboardDetail . Include the query string value  email  with the e-mail address you are checking. If a patient is found, extended details are returned for the account associated with the e-mail address. If the patient does not exist, an error message is returned indicating such.

Because this call is more resource intensive, it is highly recommended to only use it when you need the extended detail for your use.

###Example:

The following example shows us looking up the details of the patient account for 'patient@example.com'.

*Note:* The response has been shortened from the actual response you will get back for a valid patient.

####Request

```
GET https://apidocstest.sandbox.connectedcare.md/api/v2/admin/patients/onboardDetail?email=patient@example.com

X-Developer-Id: ****
Authorization: Bearer ****
X-Api-Key: ****
```
####Response (No User)

```
{
  "data": {
    "user": {
      "userId": 25487,
      "userName": "b80fa755123a46d0ac65acad48d450d3",
      "email": "patient@example.com",
      "password": "",
      "userTypeId": 1,
      "hospitalId": 131,
    }
  }
}
```
##Creating a Patient

For a patient to have a consultation on the VCM system, they must have an account on it. If you have confirmed that the patient isn't in our system, you can create an account for them with the following call.

To create a user, you will need to post a JSON request to `/api/v2/admin/patients` with the following parameters:

* firstName - (string) The patient's first name
* lastName - (string) The patient's last (family) name
• email - (string) The e-mail address for the user. This will be their login
* dob - (string) An [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date representing the patient's date of birth
* address - (string) The address of the patient
* countryId - (integer) The ID of the country where the user resides. You can find a list of country IDs with the Utility-Calls#getCountry API call
* timeZoneId - (integer) The ID of the timezone for the user. You can find a list of timezones with the Utility-Calls#getTz API call
* mobileNumberWithCountryCode - (string) The user's mobile number (used for SMS appointment reminders)
* gender - (character) Either M for male or F for female
* preventSendingInvitation - (boolean) Optional. Set to "true" if you want to supress the patient getting an account creation e-mail from the VCM system. Useful for account creation for SSO purposes. Defaults to "false".


[get started](http://www.missionridgeconsulting.com)