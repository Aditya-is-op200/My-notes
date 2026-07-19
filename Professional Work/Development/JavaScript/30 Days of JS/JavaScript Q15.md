```js
// ES6

class User {
    constructor(username, email, password){
        this.username = username;
        this.email = email;
        this.password = password
    }

    encryptPassword(){
        return `${this.password}abc`
    }

    changeUsername(){
        return `${this.username.toUpperCase()}`
    }
}

const chai = new User("chai", "chai@gmail.com", "123")

console.log(chai.encryptPassword());
console.log(chai.changeUsername());


// behind the scenes -> 

function User(username, email, password){
    this.username = username;
    this.email = email;
    this.password = password
}

User.prototype.encryptPassword = function(){
    return `${this.password}abc`
}

User.prototype.changeUsername = function(){
    return `${this.username.toUpperCase()}`
}

const tea = new User("tea", "tea@gmail.com", "123")

console.log(tea.encryptPassword());
console.log(tea.changeUsername());
```


# Inheritance in JS->

```js
class User {
    constructor(username){
        this.username = username
    }

    logMe(){
        console.log(`USERNAME is ${this.username}`);
    }
}

class Teacher extends User{

    constructor(username, email, password){

        // super calls parent class constructor
        super(username)
		// THIS IS THE SAME FUNCTIONALITY THAT WE LEARNED WITH CALL AND THIS BUT              NOW WE DON'T NEED TO DO ALL THAT, BUT THAT IS WHAT IS HAPPENING BEHIND             THE SCENES 
        this.email = email
        this.password = password
    }

    addCourse(){
        console.log(`A new course was added by ${this.username}`);
    }
}

const chai = new Teacher("chai", "chai@teacher.com", "123")

chai.logMe()

const masalaChai = new User("masalaChai")

masalaChai.logMe()

console.log(chai instanceof User) //TRUE
console.log(chai instanceof Teacher) //TRUE
```

# STATIC PROPERTIES ->

```js
class User {
    constructor(username){
        this.username = username
    }

    logMe(){
        console.log(`Username: ${this.username}`);
    }

    static createId(){
        return `123` // maan lo ki unique id banri, random use nhi karre(assume)
    }
}

const hitesh = new User("hitesh")

// console.log(hitesh.createId())
//Because static use kiya hai to ye functionality extend hoke iss instance 'hitesh' me nhi aari
class Teacher extends User {

    constructor(username, email){
        super(username)
        this.email = email
    }
}

const iphone = new Teacher("iphone", "i@phone.com")

console.log(iphone.createId());
//Extended class me bhi static static hi rahega . 
```

# Bind

