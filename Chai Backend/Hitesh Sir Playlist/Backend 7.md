Learning Multiple ways of database connection . 
The problems which we face while doing so and how we resolve them . 
Hence we will learn production level database connection and it's features . 
mongodb+srv://Aditya:<db_password>@cluster0.kxgdon7.mongodb.net/
Steps->

Step 1 -> Create MongoDB atlas account , create new project and create cluster , choose free machine , provider is aws , setup the IP address , setup a db user , Remeber allow all access is **DANGEROUS** .

Step 2 -> Setup environment variables . 
```
PORT=8000
MONGODB_URI=mongodb+srv://Aditya:xxxxx@cluster0.kxgdon7.mongodb.net

```
Remove the / in the end . 

Step 3 -> Added `export const DB_NAME = "videotube"` in 
`constants.js`
but could have kept in .env but sir said it is not that sensitive to keep there and is totally on me.

Step 4 -> We will be needing mongoose , dotenv and express . 
`npm i mongoose express dotenv` 
do this in terminal .

# Note ->

### For DB connection there are 2 major ways -> 

#### Method 1 -> Since we are going to execute the index file through node or Nodemon so i keep the whole code in the index file , and as soon as the index file loads i firstly execute the db connection code i have written . 

#### Method 2 -> We create a folder db , write all my functions there and then import all the functions in the index file and get it executed . 

#### Both have there pros and cons -> If db kept seperate then the code is modular , clean and distributed .

#### We wont be using the first approach in proffessional setting but we will still learn it .



Step 5 -> If u look into the docs , the db connection is done in 1 line but that is not he proffesional approach . 
So the proffessional approach->

### Note -> db is in other continent , and there can always be some errors while playing with the db. Hence , wrap it always in try/catch or promise/fetch and also use async await since another continent .

![[Pasted image 20260706100102.png]]
##### the above is the genral way of connecting code to db but it can be made better.

# SUPER IMPORTANT NOTE-> 
### require('dotenv').config({path:'./env'}); // proper syntax
![[Pasted image 20260706111557.png]]
because hum chahte hai ki humare jitne bhi environment variables hai wo har jagah present rhe for use toh isko sabse upar constants.js file me likh liya karo . Because if they are available in the main file then toh khi bhi bula sakte unhe 
# Professional method :

# M1-> More professional 
Make a separate file in Db and export it and import in index.js of utils 

`require('dotenv').config({path:'./env'}); // proper syntax`
Changed inside too , just not in screenshots .
![[Pasted image 20260706110015.png]]

![[Pasted image 20260706160329.png]]

Proper way of env connectionis given above.
![[Pasted image 20260706110048.png]]

# Method 2 ->

Directly write in the index file.

![[Pasted image 20260706112126.png]]


# Debugging Problem -> Future Db password creation notes too->

## Why it happened

Your password was:

```
aDITYA@123
```

Connection string:

```
mongodb+srv://Aditya:aDITYA@123@cluster0.mongodb.net
```

Node interprets it as:

```
Username : AdityaPassword : aDITYAHost     : 123@cluster0.mongodb.net ❌
```

because `@` marks the **end of the password**.
![[Pasted image 20260706120012.png]]

# Note: 
	#### When the db conncects it returns since it is asynchorous in nature and wrpped in async await too , it retuirns a promise so we use app inside .then because till now our app is connected to mongodb and now we start listening on the port and also add a backup port 8000 so that it saves u in production.
```js
connectDB().then(() => {

    app.listen(process.env.PORT || 8000, () => {

        console.log(`Server is running at port ${process.env.PORT || 8000}`)

    })

}).catch((err) => {

    console.log("MONGODB connection failed !!! ", err);

})
```