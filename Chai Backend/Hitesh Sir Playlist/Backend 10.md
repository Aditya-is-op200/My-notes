Note 1-> Setup cloudinary and uploaded my first picture 
![[Pasted image 20260708103928.png]]
https://res.cloudinary.com/irtticph/image/upload/f_auto,q_auto/WhatsApp_Image_2026-05-17_at_13.07.36_-_Edited_skyyas

![[Pasted image 20260708104023.png]]

Step 2->
`npm i cloudinary` in terminal .

Step 3 ->
Set them up in env ->
![[Pasted image 20260708104454.png]]

Below is how we upload our images 
![[Pasted image 20260708104601.png]]

Step 4 ->
# Strategy ->

We will make the users upload files through MULTER , directly it is not possible , it is just a services. It's a sdk just like amazon sdk . 
We will take the file from the user using MULTER and temporarily store it in the local server .
Then in the next step USING CLOUDINARY we will take the file from the local storage and UPLOAD it on the server . 

# Why don't we upload files directly from the client to Cloudinary (or another cloud storage service)?

**Answer:**
In production-grade applications, files are usually uploaded **to the backend server first**, not directly from the client.

This is done for several reasons:

1. **Validation & Security**
    - The backend verifies the user's authentication and authorization.
    - It validates the file type, size, and content before uploading.
    - This prevents malicious or invalid files from reaching cloud storage.
2. **Retry & Reliability**
    - If the upload to Cloudinary fails due to a network issue or temporary outage, the backend still has a local copy (or temporary copy) of the file.
    - The server can retry the upload without asking the user to upload the file again, improving reliability.
3. **Business Logic**
    - The backend may need to resize images, compress them, generate thumbnails, scan for viruses, or rename files before uploading.
4. **Protecting Cloud Credentials**
    - Cloudinary API secrets should never be exposed to the client.
    - The backend securely communicates with Cloudinary using these credentials.
5. **Database Consistency**
    - The backend uploads the file to Cloudinary, receives the URL/public ID, and only then stores the URL in the database.
    - This ensures the database never points to a file that wasn't uploaded successfully.

**Note:** Some modern applications **do** upload directly to Cloudinary using **signed upload URLs** or **upload presets** for better scalability. Even in those cases, the backend is still involved in generating secure signatures, validating requests, and storing the uploaded file metadata. Both approaches are used in production depending on the application's requirements.

---
	STEP 5 -> How do u want to keep your cloudinary ? as a utility or as a service ?
	Many people create a service folder and keep it there but we will be keeping it in the utility folder itself . 

---
Step 6 -> Cretae a cloudinary.js file u can also create cloudinary.services 

It is a very reusable code , can be used in other projects too. 

---
Step 7 ->
Now consider that the file has been uploaded to your local server . How it is done we will see that later , but now what we are doing is ->

We will get the path of the file that has been uploaded to the local server and then we will upload it to the cloudinary server .
Now after uploading on the server there is no need to keep it on the local server , so we will remove it from there . 

---
Step 7 ->

this you don't need to import it comes automatically with node js . We use it to read , write , append etc on a file . filesystem handling is done by fs 

`fsPromises.unlink(path)` : if path refers to a symbolic link , then the link is removed without affecting the file or directory to which that link refers . 
Basically file delete karne pe system se usey unlink kardena .

Step 8 ->
make the configs in env file . 

---
Write the code for file upload ->

```js
import { v2 as Adityacloudinary } from "cloudinary";

import fs from "fs";

  

Adityacloudinary.config({

    cloud_name: process.env.CLOUDINARY_CLOUD_NAME,

    api_key: process.env.CLOUDINARY_API_KEY,

    api_secret: process.env.CLOUDINARY_API_SECRET,

});

  

const uploadOnCloudinary = async (localfilePath) => {

    try {

        if(!localfilePath) throw new Error("Local file path is required");

        //upload the file to cloudinary

        const response = await Adityacloudinary.uploader.upload(localfilePath , {

            resource_type : "auto", //it will automatically detect the type of file and upload it accordingly. It can be image, video, pdf, etc.

        })

        //file successfully uploaded on cloudinary

        console.log("File successfully uploaded on cloudinary" , response.url);

        return response;

    }

    catch (error) {

        fs.unlinkSync(localfilePath); //delete the file from local storage if there is an error while uploading on cloudinary

        console.log("Error while uploading on cloudinary : ", error);

        return null;

    }

}

  

export default uploadOnCloudinary;
```

---
We can use memoryStorage too but it may have problem when storing large amount of data .
![[Pasted image 20260708123500.png]]
cb is callback
file is coming from multer itself , we don't give it .
`cb(null, '/tmp/my-uploads')` -> We giving null , its sued when there is an error , we doing nothing hence gave null . 
`/tmp/my-uploads` : Used for where we will keeping all our files and folders and we will keep it in temp inside the public file 



Wrote `multer.middleware.js` :  How to upload filename 
```js
import path from "path";
filename: function (req, file, cb) {
    const uniqueSuffix = Date.now() + "-" + Math.round(Math.random() * 1E9);
    cb(
        null,
        path.parse(file.originalname).name +
        "-" +
        uniqueSuffix +
        path.extname(file.originalname)
    );
}
export const upload = multer({ storage: storage })
```