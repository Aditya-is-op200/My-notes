# How to register a user ?

Steps ->

Step 1-> Design an Algorithm first .

`user.controller.js`
```javascript
const registerUser = asyncHandler(async (req, res) => {
    // get user details from frontend
    // validation - not empty
    // check if user already exists: username, email
    // check for images, check for avatar
    // upload them to cloudinary, avatar
    // create user object - create entry in db
    // remove password and refresh token field from response
    // check for user creation
    // return res
});
```


Steps for registering the user:

Step1: Get data from user
Step2: Validate the data. i.e, email and strong password etc.
Step3: Store that data into DB.

Done!

---

Steps->
// 1. taking fields required for register by req.body
// 2. check if user already exists in the database
// 3. password validation
// 4. hashing the password
// 5. save the avatar and coverimage to local server and then to cloudinary
// 6. save the data to mongodb

----
Steps ->
