# setup a professional backend project->
Step 1 -> npm init
Step 2 -> created a git repo and linked it to our backend folder .
Step 3 -> Added assets and added the Project Model Schema png .
Step 4 -> Renamed git master branch to main using `git branch -M main`
Step 5 -> Created a folder{temp} inside a folder {public} , tried pushing it to github but it showed cant push it , because git pushes files , so it is a standard procedure to create a .gitkeep in the subfolder , u can create any file but this is a standard practice . 
Step 6 -> created a .gitignore file and used a gitignore generator template of node from the website mrkandreev.name
Step 7 -> Created a .env file , these environment variables are taken from the system and not files 
to keep it safe during production  
Step 8 -> Created a .env.sample by sir to give us the values .
Step 9 -> Created a `src folder` for all all the directory files , to keep it more organized could have kept them in the main folder too but that is better .
Step 10 -> Added these files in src -> `New-Item app.js, constants.js, index.js -ItemType File`
Step 11 -> I want import to be done by the new way , it is done by two ways 1. Commo.js ,
2. module  , so go to package.json and add `"type": "module"` 
Step 12 -> Nodemon added , to prevent unnecessary restarts to the changes made .
We will be using dev dependencies in it , what it means is that it is a dependency that is used during development and we don't take it to the production side . 
We ran this in terminal 
`npm install -D nodemon`
What Nodemon does is that the index file inside the src it will be reloaded .
Changes made in the package.json 
```js
  "scripts": {

    "dev": "nodemon src/index.js"
	// whenever we do npm run dev this 
	// nodemon src/index.js 
	//will be executed
  },
```

Step 13 -> Solved a huge git push problem , read about it in backend interview and backend doubts folder .

Step 14 -> Integrated WSL into the project for running Linux commands .

Step 15 -> Made these folders inside src , mkdir is used to create a folder .
```
mkdir controllers db middlewares models routes utils
```
There meanings->
controllers -> It will store the functionality 
db -> how to connect database . The connection logic is written here . 
middlewares -> It is the code that u want to run in between . For e.g.-> ek request aayi wo request server fulfill kare uske beech me agar mai koi checking lagana chahta hu usey hi middleware kehte hai . 
utils -> means utility . Any functionality that is being repeated multiple times is stored in a folder . For e.g. file upload is a utility , and we will be doing it many places so why not make a upload utility . Similar can be a mail example.

step 16 -> Note git doesn't track empty folders . 

Step 17 -> Install prettier not from vscode extensions , because for a team they need to be fllowin the same standards of writing code . Run the below line in terminal
`npm i -D prettier` 
This has to be done on per project basis . 

Step 18 -> U need to add some more files manually for prettier to work ->
`.prettierrc` add this file 
```js
{
  "singleQuote": false,     // Uses double quotes (" ") instead of single quotes (' ').

  "bracketSpacing": true,   // Adds spaces inside object braces: { name: "John" }.

  "tabWidth": 2,            // Uses 2 spaces for each indentation level.

  "trailingComma": "es5",   // Adds trailing commas where valid in ES5 (objects, arrays, etc.).

  "semi": true              // Automatically adds semicolons at the end of statements.
}
```

Step 19 -> `prettierignore` -> This is used for telling in which files u want to ignore prettier . 
```js
.vscode
# Ignore the VS Code settings folder.

 /node_modules
# Ignore all installed npm packages. Never format third-party code.

./dist
# Ignore the build/output folder generated after compiling or bundling.

*.env
# Ignore any file ending with ".env" (e.g., config.env, local.env).

.env
# Ignore the main environment variables file.

.env.*
# Ignore all environment-specific files (e.g., .env.local, .env.development, .env.production).
```

Step 20 -> Did WSL SSH integration{ not required now anymore } , Committed everything . Finally over .