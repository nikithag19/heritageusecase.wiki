### Use case 1: Login
| Use case name     | Login        
| ------------- |:-------------:
| Actors      | User, Administrator 
| Description      | Email shall be used in login operations along with the strong password
| Basic flow      | when a system user is not logged in, goes to the login page. The system prompts the                      user for a username and password or register new account The user enters his/her username and password.The system validates the entered username and password, making sure that the entered username is a valid username in the System, and that the required password is entered for the entered username.The user is signed in and returned to the home page as a Logged In User.
|Alternate Flows      | If the User entered an invalid username and/or password, the following occurs: The system describes the reasons why the User failed authentication.The system presents the User with suggestions for changes necessary to allow the User to pass authentication.The system prompts the User to re-enter the valid information.The Basic Flow continues where the User enters new information (see step 2 of the Basic Flow).
|Post condition |
|Success | The User is authenticated and the system displays a home page based on the user type.
|Failure | User is unable to log in for one or more reasons.


![Login] (https://ibin.co/2gmFcgzAq2hS.png)


### Use case 2: Forgot password
| Use case name     | Forgot password
| ------------- |:-------------:
| Actors      | User, Administrator
| Description      | User shall enter email address and if any user record matches that information then a new password will be send to the found user’s email address.

### Use case 3: Register


| Use case name     | Register
| ------------- |:-------------:
| Actors      | Guest, Logged in User, Administrator
| Description      | A user of the System creates an account. 
| Basic flow      | When a system user is not logged in to the system and goes to the login page. The System prompts the user for a username and password or register new account. The user selects register option. The System prompts user for registration information, Username, password, etc. The user enters in their information. System verifies information and creates account.
| Alternate flows      |
|Cancel Registration | The user selects the cancel option. The system returns the user to the home page without the user being logged in and any information entered has been erased.
|Invalid Information Entered | User clicks submit after entering information system asked for. System displays information with appropriate message to correct invalid information. User re-enters information.
|Post condition |
|Success |The user entered successful information and is returned to the home page as a Logged In User showing the message Registration saved!Please check your email for confirmation.
|Failure |User is unable to log in for one or more reasons and is returned to the home page as a Guest.

![Register] (https://ibin.co/2gmDBZwkYOLe.png)
### Use case 3: Add media- Image
| Use case name     | Add image
| ------------- |:-------------:
| Actors      | Logged in User, Administrator
| Description      | A user of the System uploads media- Image. 
| Basic flow      |  The System prompts user for Title, Description, Category, language, and group. The user enters in the information and when he click on "KEEP THIS" button image is stored for upload.
![Add media- Image] ( https://ibin.co/2gmGEmbRiRHp.png)

### Use case 3: Add media- Image
| Use case name     | Add image
| ------------- |:-------------:
| Actors      | Logged in User, Administrator
| Description      | A user of the System uploads media- Image. 
| Basic flow      |  The System prompts user for Title, Description, Category, language, and group. The user enters in the information . User can take the picture from a camera by clicking on "TAKE PHOTO" or he can browse and select and existing image for upload . When he click on "KEEP THIS" button image is stored for upload.
![Add media- Image] ( https://ibin.co/2gmOp7Al2LgR.png)

### Use case 4: Add media- Video
| Use case name     | Add Video
| ------------- |:-------------:
| Actors      | Logged in User, Administrator
| Description      | A user of the System uploads media- Video. 
| Basic flow      |  The System prompts user for Title, Description, Category, language, and group. The user enters in the information and then the user has two options to either record video or upload existing video. The user has to click on Stop to end recording and he can have a preview look by clicking in Play button. When user clicks on "KEEP THIS" button video is stored for upload.
![Add media- Video] ( https://ibin.co/2gmNL0hjsIWo.png)

### Use case 5: Add media- Audio
| Use case name     | Add Audio
| ------------- |:-------------:
| Actors      | Logged in User, Administrator
| Description      | A user of the System uploads media- Audio. 
| Basic flow      |  The System prompts user for Title, Description, Category, language, and group. The user enters in the information and when he click on "KEEP THIS" button image is stored for upload.
![Add media- Audio] ( https://ibin.co/2gmGEmbRiRHp.png)






















