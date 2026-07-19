React is of 2 types 
	React DOM used for Web Applications .
	React Native for Mobile Applications .
	
When we download **Node.js**, **npm (Node Package Manager)** is installed along with it. npm helps us install and manage libraries/packages. If I want to run a package directly without installing it globally, I can use **npx**.

iTS A VERY BULKY UTILITY BOHOT SAARI CHEEZE AISI DETI HAI JO SHAYAD APKO CHAHIYE NHI , PACKAGES KA SIZE BHI BOHOT HOTA HAI ISILIYE AAJKAL VITE OR PARCEL . aLTHOUGH CREATE UTILITY APP AB USE NHI HOTA 


---
# Understanding Package.json 

It is the main entry point in your for your project . 

```json
{
  "name": "01basicreact",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "@testing-library/jest-dom": "^5.17.0",
    "@testing-library/react": "^13.4.0",
    "@testing-library/user-event": "^13.5.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-scripts": "5.0.1",
    "web-vitals": "^2.1.4"
    // used for tracking the performance of the website , if u want to track or record the performance . 
  },
  //Scripts are the things that run the projects or ready them for production.
  "scripts": {
    "start": "react-scripts start",
    //Start is used to run your projects in development environment 
    "build": "react-scripts build",
    //Brower ko react samjh nhi aata to jab build hum karte hai for the code to be understood by the browser to vha kaam aata hai kyuki browser only understands html , css and js 
    //Jab build karte hai to source folder hi use hota hai production me naaki source folder 
    "test": "react-scripts test",
    //Used to run all the test cases 
    "eject": "react-scripts eject"
    //Used to eject react from your project ki matlab itna hi kaam tha react ka ab kuch aur use karunga mai . 
  },
  //Ye liniting process jo hai ye jo red squigly lines aati hai jo code me error nhi hai but aur better likh sakte ho wala
  "eslintConfig": {
    "extends": [
      "react-app",
      "react-app/jest"
    ]
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
    // browser list hai ki kha tak support karega humara app. Yha pe below 3 tak karta hai
    // "last 1 chrome version",
    //  "last 1 firefox version",
    //  "last 1 safari version"
  }
}
```

# Method -> Create react app-> 
```
node -v
npm -v
npx create-react-app 01basicreact
cd 01basicreact
npm run start
npm run build
npm test
npm run eject
```

---

# Method -> Using vite + react + js to build project ->

### Setup the vite project.

## Package.json
```json
{

  "name": "01vitereact",

  "private": true,

  "version": "0.0.0",

  "type": "module",
//Scripts slighlty different from the above way .    
  "scripts": {

    "dev": "vite",

    "build": "vite build",

    "lint": "eslint .",

    "preview": "vite preview"

  },

  "dependencies": {

    "react": "^19.2.7",

    "react-dom": "^19.2.7"

  },

  "devDependencies": {

    "@eslint/js": "^10.0.1",

    "@types/react": "^19.2.17",

    "@types/react-dom": "^19.2.3",

    "@vitejs/plugin-react": "^6.0.2",

    "eslint": "^10.5.0",

    "eslint-plugin-react-hooks": "^7.1.1",

    "eslint-plugin-react-refresh": "^0.5.3",

    "globals": "^17.6.0",

    "vite": "^8.1.0"

  }

}

```

In the end we cleared some of the unused part of the code . That was not required like deleting certain files like app.css , index.css , testing files , some dependency files . 
