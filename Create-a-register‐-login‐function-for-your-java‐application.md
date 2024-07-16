# Step 1: Creating a index page

1. Create a new html file (index.html) in ./src/main/resources/templates (you can also alredy create a register and a login file if you want to)

2. To make two buttons to choose if you want to login or register use the `form` and the `button` -tag in the body. When you are done, it should look something like this: 

```
<form action="register" method="post">
    <button type="submit">Register</button>
</form>
<form action="login" method="post">
    <button type="submit">Login</button>
</form>
```

Now you are basically done with the functions of index page

# Step 2: Creating a IndexController

1. To create a IndexController you have to make a package in ./src/main/java/com-<yourProjectName> and in this package you have to make a new java class named IndexController (or choose the name you prefere)

    If this was too confusing, here is a picture how it should look like:

    <img width="200" alt="image" src="https://github.com/user-attachments/assets/7a3dc90e-b363-443f-8f24-8cbfb50ed694">

2. Ok now don´t be confused I will explain what you will see now:

    
    <img width="400" alt="image" src="https://github.com/user-attachments/assets/dc8cd5b9-d586-4ae5-8d44-4d47d12fe58c">

    This is the content of the IndexController, but don´t worry, it´s really not that complicated.

    First of all, you need the @Controller annotation (and the import), after that let´s take a look at the different methodes. 

    The first of them is the index() -methode. Basically what it does is, when you are on the first page of the website (or "/") it redirects you to the index html. As you can see there is also an anotation @GetMapping("/"). This annotation says, "Hey if you are on the first page (or "/") come to me".

```
@GetMapping("/")
public String index() {
    return "index";
}
```

Ok now there are the userLogin() and userRegistration() -methods. They are basically equally to the index() -methode exept the annotation. Now we have @RequestMapping, but what´s the difference to @GetMapping?. To make it short: @RequestMapping can have many functions while @GetMapping can only say "Hey if you are there, come to me.", but in this context they both do the same thing.

```
@RequestMapping("/register")
public String userRegistration(){
    return "register";
}

@RequestMapping("/login")
public String userLogin(){
    return "login";
}
```

Before we continue it´s important to know why the methods know where we´re at or where we want to go. Remember the index.html? Our buttons had a `form` tag with `action="register" method="post"` in it. What it does is that it posts the value register / login to our controller where our methods just do the things I explained before and redirect us to the right page.

# Step 3: Register page

1. If you don´t already have a register page, now it´s the time to make one.

2. Now let´s just begin with a simple button looking like this:

```
<form action="registerInput" method="post">
    <button type="submit">Register</button>
</form>
```

3. Now it´s important that you write WITHIN the form tag or your input won´t be commited.

### Adding a text-input field:

Example.: 

```
<label for="fname">First name :</label> <br/>
<input type="text" name="fname" id="fname"/> <br/>
```

> label = small text above your input field

> input = field you can write into

> type = type of the input field

> name = "name" of the input field (important for java class)

> id  = ID of your input field (imoportant for `label` or css)


### Adding a email-input field:

Example: 

```
<label for="email">Email :</label> <br/>
<input type="email" name="email" id="email"/> <br/>

```

> notice the change of the type!

### Adding a date-input field:

Example: 

```
<label for="dob">DoB :</label> <br/>
<input type="date" name="dob" id="dob"/> <br/>
```

> notice the change of the type!

### Adding a password-input field

Example:

```
<label for="passwd">Password :</label> <br/>
<input type="password" name="passwd" id="passwd"/> <br/>
```

> notice the change of the type!

### Adding a select-input field

Example:

```
<label for="gender">Gender :</label> <br/>
<select name="gender" id="gender">
    <option value=""></option>
    <option value="male">Male</option>
    <option value="female">Female</option>
    <option value="other">Other</option>
</select> <br/>
```

> select = you can only select the given options

> option = the options you cna select

> value = the value given by your selected option

### Index & register result

If you did everything correctly, start the webserver and you should be left with something looking like this:

##### The index page:

<img width="330" alt="image" src="https://github.com/user-attachments/assets/934ed7e4-f59d-454c-a69f-331dc8e5b6ec">

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>index</title>
</head>
<body>
<h1>Login or create a new account</h1>

<form action="register" method="post">
    <button type="submit">Register</button>
</form>
<form action="login" method="post">
    <button type="submit">Login</button>
</form>

</body>
</html>
```

##### The register page:

<img width="280" alt="image" src="https://github.com/user-attachments/assets/58efab38-d069-4411-a5a5-87721c71d81e">

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>register</title>
</head>
<body>
    <h1>Welcome to: register.html</h1>

    <form action="registerInput" method="post">
        <label for="fname">First name :</label> <br/>
        <input type="text" name="fname" id="fname"/> <br/>

        <label for="lname">Last name :</label> <br/>
        <input type="text" name="lname" id="lname"/> <br/>

        <label for="email">Email :</label> <br/>
        <input type="email" name="email" id="email"/> <br/>

        <label for="dob">DoB :</label> <br/>
        <input type="date" name="dob" id="dob"/> <br/>

        <label for="passwd">Password :</label> <br/>
        <input type="password" name="passwd" id="passwd"/> <br/>

        <label for="gender">Gender :</label> <br/>
        <select name="gender" id="gender">
            <option value=""></option>
            <option value="male">Male</option>
            <option value="female">Female</option>
            <option value="other">Other</option>
        </select> <br/>

        <button type="submit">Register</button>
    </form>
</body>
</html>
```

##### The IndexController:

```
package com.interns.simpleApp.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class IndexController {

    @GetMapping("/")
    public String index() {
        return "index";
    }

    @RequestMapping("/register")
    public String userRegistration(){
        return "register";
    }

    @RequestMapping("/login")
    public String userLogin(){
        return "login";
    }
}
```

##### The main application:

```
package com.interns.simpleApp;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SimpleAppApplication {
	public static void main(String[] args) {
		SpringApplication.run(SimpleAppApplication.class, args);
	}


}
```

# Step 4: Store the user information in an array

As you might saw already: typing in the user information and submitting it doesn´t really do something, so let´s store the user input in an User array.

##### Creating an User class

To do this we have to create a new package named model and a java class User:

<img width="200" alt="image" src="https://github.com/user-attachments/assets/74950f35-cc67-4284-969a-1bbaae4934c7">

Now it´s time to add the variables and it´s IMPORTANT that every variable is called like the NAME of the tag you want to store the value of in it.

After that you sould add a constructor, getter() -/ setter() -methods as well as a toString() -method.

Here is an example of the code we used:

```
package com.interns.simpleApp.model;

public class User {
    private String fname;
    private String lname;
    private String email;
    private String passwd;
    private String dob;
    private String gender;

    public User(String fname, String lname, String email, String passwd, String dob, String gender) {
        this.fname = fname;
        this.lname = lname;
        this.email = email;
        this.passwd = passwd;
        this.dob = dob;
        this.gender = gender;
    }

    public String getFname() {
        return fname;
    }
    public void setFname(String fname) {
        this.fname = fname;
    }
    public String getLname() {
        return lname;
    }
    public void setLname(String lname) {
        this.lname = lname;
    }
    public String getEmail() {
        return email;
    }
    public void setEmail(String email) {
        this.email = email;
    }
    public String getPasswd() {
        return passwd;
    }
    public void setPasswd(String passwd) {
        this.passwd = passwd;
    }
    public String getDob() {
        return dob;
    }
    public void setDob(String dob) {
        this.dob = dob;
    }
    public String getGender() {
        return gender;
    }
    public void setGender(String gender) {
        this.gender = gender;
    }

    @Override
    public String toString() {
        return "User{" +
                "fname='" + fname + '\'' +
                ", lname='" + lname + '\'' +
                ", email='" + email + '\'' +
                ", passwd='" + passwd + '\'' +
                ", dob='" + dob + '\'' +
                ", gender='" + gender + '\'' +
                '}';
    }
}
```

Now let´s head back to the Index Controller


##### Back to the IndexController

First of all create a new html file named "welcome".

Ok now if you remember: we defined a `button` that posts `registerInput` to our IndexController in register.html. As we did before we take this post and do something with it, by using @RequestMapping (or @GetMapping).

```
@RequestMapping("/registerInput")
public String userRegistrationInput(@ModelAttribute User user, Model model) {
    System.out.println(user.toString());
    return "welcome";
}
```

DONT FORGET TO IMPORT USER!

Ok here´s a short explanation of what you just saw:

> We create a User class variable (user) with the given information from register

> Then you can see all the user information on your terminal

> Last but not least you should be redirected to a new page named "welcome"

If you tried to login now you couldn´t because our user will just be deleted after we went through the method, so let´s store it in an array.

To do this create a new array (as big as you want) directly under the beginning of the class `public class IndexController {`.

Here´s an example (with up to 10 users):

```
User[] users = new User[10];
int userNumber = 0;
``` 

> userNumber will help us creating multiple users
    
Now let´s create a user with the register informations:

```
@RequestMapping("/registerInput")
public String userRegistrationInput(@ModelAttribute User user, Model model) {
    users[userNumber] = new User(user.getFname(),
        user.getLname(),
        user.getEmail(),
        user.getPasswd(),
        user.getDob(),
        user.getGender()
    );
    userNumber += 1;
    System.out.println(user.toString());
    return "welcome";
}
```

Now if you register a new user will be created and the user number goes up by +1 so you don´t overwrite user0 when you create a second account.

I have to mention if you want to create 11 users (which is simply not possible when the array length is only 10) you will just get an ArrayIndexOutOfBoundException, but we will fix that later.

##### Bring the user input back to HTML with Thymeleaf

Ok this is more of an optional thing but it´s a really cool feature so I´ll explain it here.

```
@RequestMapping("/registerInput")
    public String userRegistrationInput(@ModelAttribute User user, Model model) {
        System.out.println(user.toString());
        users[userNumber] = new User(user.getFname(),
                                     user.getLname(),
                                     user.getEmail(),
                                     user.getPasswd(),
                                     user.getDob(),
                                     user.getGender()
        );
        model.addAttribute("firstname", user.getFname());
        model.addAttribute("lastname", user.getLname());
        userNumber += 1;
        return "welcome";
    }
```

Thats is why you need the Model class and variable.

What it does is, it takes (in this example) the first and last name of the user and creates two model attributes named firstname and lastname which we will use in welcome.html.

Ok now add the following in your welcome:

```
 <h4>Welcome user:</h4>
 <h4 th:text=${firstname}>firstname</h4>
 <h4 th:text=${lastname}>lastname</h4>
``` 

> Basically it replaces the firstname-title with whatever is in the firstname-module-attribute. Same with lastname.

Now if you didn´t add Thymeleaf to your dependencies when you created the Springboot project it shouldn´t work.

Try using this as your `html-tag`:

```
<html xmln:th=www.thymeleaf.org xmlns:xmln="http://www.w3.org/1999/xhtml" xmlns:th="http://www.w3.org/1999/xhtml" lang="en">
```

Here is how it should look like:

<img width="400" alt="image" src="https://github.com/user-attachments/assets/cfc32fc6-1fa2-4112-8858-b8852bb8534d">

<img width="400" alt="image" src="https://github.com/user-attachments/assets/e82e3f93-dc9c-436f-8c8c-e8f1e53472e5">

And finally, that´s it for the register page.

# STEP 5: Login page

Let´s sum up what we have done already:

1. You can choose if you want to register or login.

2. You can input your data on a register page.

3. You get redirected to a welcome page when you press submit.

4. Your user gets stored in an array.

5. Your data is used to display your name on the welcome page.

***

As you can see there are many things you have to do so you can register a new account, but how can you access your account after it has been created? That´s what leads us to the login.

##### Login

The login page is basically the same as the register page but much more simple. To login your accout you will just need to enter your email and your password. (that´s what your body should look like):

```
<body>
<form action="loginInput" method="post">
    <label for="logEmail">Email :</label> <br/>
    <input type="email" name="logEmail" id="logEmail"/> <br/>

    <label for="logPasswd">Password :</label> <br/>
    <input type="password" name="logPasswd" id="logPasswd"/> <br/>
    <button type="submit">Login</button>
</form>
</body>
```

##### LoginData Class

Before we take a look at the IndexController let´s create a new LoginData class in the model package:

<img width="200" alt="image" src="https://github.com/user-attachments/assets/0eed397a-e775-4046-868c-0a34fb1a6bf6">

The content of this class is pretty similar to the User class except you just need an email and a password:

```
public class LoginData {
    private String logEmail;
    private String logPasswd;

    public LoginData(String logEmail, String logPasswd) {
        this.logEmail = logEmail;
        this.logPasswd = logPasswd;
    }

    public String getLogEmail() {
        return logEmail;
    }
    public void setLogEmail(String logEmail) {
        this.logEmail = logEmail;
    }
    public String getLogPasswd() {
        return logPasswd;
    }
    public void setLogPasswd(String logPasswd) {
        this.logPasswd = logPasswd;
    }
}
```

As you might see most of the methods are not used and you could delete them. I won´t delete them now since we might need them later.

##### IndexController

To login our account wee need a new @RequestMapping looking like this:

```
@RequestMapping("/loginInput")
public String userLoginInput(@ModelAttribute LoginData login, Model model) {
    for (User existingUser : users) {
        if (existingUser.getEmail().equals(login.getLogEmail()) && existingUser.getPasswd().equals(login.getLogPasswd())){
            model.addAttribute("firstname", existingUser.getFname());
            model.addAttribute("lastname", existingUser.getLname());
            return "welcome";
        }
    }
    return "login";
}
```

Let´s take a look at what this method is doing:

1. It waits for a `/loginInput` post.

2. It runs a loop for all of our users.

3. Within the loop it checks if one of the user informations matches with the login data.

4. If there was a matching user you get redirected to the welcome page and your name will be displayed as usual.

***

Ok that´s about it for the beginning, now you have a functional login / register page. 

But were not done yet. Since this was just a short introduction how to make such a application, there are some bug fixes and improvements to be made, so let´s get right into it.

# STEP 6: Bug fixes & improvements

### Double-Check password on register

1. Add password verification to register.html

```
<label for="passwd2">Verify password :</label> <br/>
<input type="password" name="passwd2" id="passwd2"/> <br/>
```

2. Add the verification password to User class

```
package com.interns.simpleApp.model;

public class User {
    private String fname;
    private String lname;
    private String email;
    private String passwd;
    private String passwd2;
    private String dob;
    private String gender;

    public User(String fname, String lname, String email, String passwd, String passwd2, String dob, String gender) {
        this.fname = fname;
        this.lname = lname;
        this.email = email;
        this.passwd = passwd;
        this.passwd2 = passwd2;
        this.dob = dob;
        this.gender = gender;
    }

    public String getFname() {
        return fname;
    }
    public void setFname(String fname) {
        this.fname = fname;
    }
    public String getLname() {
        return lname;
    }
    public void setLname(String lname) {
        this.lname = lname;
    }
    public String getEmail() {
        return email;
    }
    public void setEmail(String email) {
        this.email = email;
    }
    public String getPasswd() {
        return passwd;
    }
    public void setPasswd(String passwd) {
        this.passwd = passwd;
    }
    public String getDob() {
        return dob;
    }
    public void setDob(String dob) {
        this.dob = dob;
    }
    public String getGender() {
        return gender;
    }
    public void setGender(String gender) {
        this.gender = gender;
    }
    public String getPasswd2() {
        return passwd2;
    }
    public void setPasswd2(String passwd2) {
        this.passwd2 = passwd2;
    }

    @Override
    public String toString() {
        return "User{" +
                "fname='" + fname + '\'' +
                ", lname='" + lname + '\'' +
                ", email='" + email + '\'' +
                ", passwd='" + passwd + '\'' +
                ", dob='" + dob + '\'' +
                ", gender='" + gender + '\'' +
                '}';
    }
}

```

3. Add the verification process to IndexController:

```
@RequestMapping("/registerInput")
    public String userRegistrationInput(@ModelAttribute User user, Model model) {
        if (!(user.getPasswd().equals(user.getPasswd2()))){
            //PDM = Passwords Don´t Match
            model.addAttribute("PDM", "Passwords don´t match");
            return "register";
        } else {
            System.out.println(user.toString());
            users[userNumber] = new User(user.getFname(),
                    user.getLname(),
                    user.getEmail(),
                    user.getPasswd(),
                    user.getPasswd2(),
                    user.getDob(),
                    user.getGender()
            );
            model.addAttribute("firstname", user.getFname());
            model.addAttribute("lastname", user.getLname());
            userNumber += 1;
            return "welcome";
        }
    }
```

Let´s take a look at what it does:

    1. The method checks if the two passwords DON´T match.

    2. If the passwords don´t match you stay at the register page and get an error message (which we will implement next).

    3. If none of the statements above are true and everything works you get redirected to welcome as usual.

***

4. Adding the error message to register

Change the html tag to this (same as in welcome):

```
<html xmln:th=www.thymeleaf.org xmlns:xmln="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.w3.org/1999/xhtml" lang="en">
```

Add an error text:

```
<h3 th:text=${PDNM}>Passwords don´t match</h3>
```

Now if you try to register but enter 2 not equal passwords you should get an error message looking like this:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/00a698e3-aab4-4f44-821e-2d2807e2d53b">

### Non optional and optional Data

As you know you can enter your data in the registration form. But what if you don´t enter anything and try to login? Let´s fix it:

##### 1. IndexController (non optional data):

Here´s how it should look like (including password verification):

```
@RequestMapping("/registerInput")
public String userRegistrationInput(@ModelAttribute User user, Model model) {
    if(user.getFname().equals(null) ||
            user.getLname().equals("") ||
            user.getEmail().equals("") ||
            user.getPasswd().equals("") ||
            user.getPasswd2().equals("") ||
            user.getDob().equals("")
    ) {
        //NOI = Non Optional Input
        model.addAttribute("NOI", "Please fill all required fields!");
        return "register";
    } else if (!(user.getPasswd().equals(user.getPasswd2()))){
        //PDM = Passwords Don´t Match
        model.addAttribute("PDM", "Passwords don´t match!");
        return "register";
    } else {
        System.out.println(user.toString());
        users[userNumber] = new User(user.getFname(),
                user.getLname(),
                user.getEmail(),
                user.getPasswd(),
                user.getPassed2(),
                user.getDob(),
                user.getGender()
        );
        model.addAttribute("firstname", user.getFname());
        model.addAttribute("lastname", user.getLname());
        userNumber += 1;
        return "welcome";
    }
}
```
Let´s take a look at what it does:

> Basicallly it checks if any of the required information is null (so no input) and gives you an error if that´s the case.

I chose gender to be an optional thing since we won´t really need it and also comes after password in the input form.

##### 2. User class

And don´t forget the message in register: 

```
<h3 th:text=${NOI}>Please fill all non-optional boxes</h3>
```

##### 3. IndexController (optional data)

```
@RequestMapping("/registerInput")
public String userRegistrationInput(@ModelAttribute User user, Model model) {
    if(user.getFname().equals("") ||
            user.getLname().equals("") ||
            user.getEmail().equals("") ||
            user.getPasswd().equals("") ||
            user.getPasswd2().equals("") ||
            user.getDob().equals("")
    ) {
        //NOI = Non Optional Input
        model.addAttribute("NOI", "Please fill all required fields!");
        return "register";
    } else if (!(user.getPasswd().equals(user.getPasswd2()))){
        //PDM = Passwords Don´t Match
        model.addAttribute("PDM", "Passwords don´t match!");
        return "register";
    } else {
        if (user.getGender().equals("")){
            users[userNumber] = new User(user.getFname(),
                    user.getLname(),
                    user.getEmail(),
                    user.getPasswd(),
                    user.getPasswd2(),
                    user.getDob(),
                    "Not given"
            );
        } else {
            users[userNumber] = new User(user.getFname(),
                    user.getLname(),
                    user.getEmail(),
                    user.getPasswd(),
                    user.getPasswd2(),
                    user.getDob(),
                    user.getGender()
            );
        }
        System.out.println(users[userNumber].toString());
        model.addAttribute("firstname", user.getFname());
        model.addAttribute("lastname", user.getLname());
        userNumber += 1;
        return "welcome";
    }
}
```

Let´s take a look at what it does:

1. With our addittions it checks if you entered a gender

2. If you did it calls our first constructor

3. If you didn´t it calls our second constructor (which calls our first constructor)


##### 4. Register

Let your users know what information is optional by a small change in register html.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/1ac878c4-0156-44db-9445-e98a8a561681">

And add a message so they know what´s the error:

<h3 th:text=${NOI}>Please fill all non-optional boxes!</h3>

##### 5. Result
If you don´t enter all the non-optional data it should look like this:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/04b58da4-1b7e-4005-b89a-070d091a916a">

And if you don´t enter a gender your terminal should look like this:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/c95570ee-4923-4daa-80ce-3268290d513a">

<img width="800" alt="image" src="https://github.com/user-attachments/assets/9b525b23-89ff-4c66-b6df-dff6d66d6151">

### Unique users

Our next problem is about creating the exact account twice. The problem is that if you created the exact account more often and you tried to login you would just login the first account in our array. The solution is quite simple since there can´t be two equal emails.

##### 1. IndexController

Just add this to userRegistrationInput():

```
for (int a = 0; a < userNumber; a++){
    if (users[a].getEmail().equals(user.getEmail())){
        //EAU = Email Already Used
        model.addAttribute("EAU", "An account with this  email already exists!");
        return "register";
    }
}
```
!ATTENTION: You don´t need an if because when there is no user yet, `userNumber` is 0, and 0 is not smaller than 0 and the statement is false. 

##### 2. Register

Don´t forget the message:

```
<h3 th:text=${EAU}>Email already used.</h3>
```

### User limit

As I already mentioned before there´s the problem that if you want to make more users than the users array long is, there will just be an error.

##### 1. IndexController

Just add this to userRegistrationInput():

```
} else if (userNumber > users.length) {
    //ULR = User Limit Reache
    model.addAttribute("ULR", "User limit reached!");
    return "register";
}
```

##### 2. Register

Don´t forget the message:

```
<h3 th:text=${ULR}>User limit reached</h3>
```

### Login error for wrong input

##### 1. IndexController

Just add an error message to your loginInput()

```
    //NSA = No Such Account
    model.addAttribute("NSA", "There is no such account!");
```

##### 2. Login

Don´t forget the message:

```
<h3 th:text=${NSA}>No such account</h3>
```

### Upgrade to List

All the time we used an array to store our users into. But now it´s time for an upgrade. Let´s delete our User array and replace it with an User LIST.

But what exactly is a [list](https://www.ionos.at/digitalguide/websites/web-entwicklung/java-list/)? It´s basically an array but WAY more dynamic.

##### 1. Initializing a list

###### Here´s how you initialize it:

```
List<User> users2;
users2 = new ArrayList<>();
```

> the user limit is locked to 2 for testing, feel free to change it

###### Important Code:

```
for (User u : users) {

}
```

> u gets the values of every list-item in a loop

```
if (users.size() +1 > maxUsers) {

}
```

> users.size() = the size of the list

> users.size() +1 because the size counts from 0 so you could create user0, 1, 2 and have 3 users even if you want just 2

```
users.add(new User(
     user.getFname(),
     user.getLname(),
     user.getEmail(),
     user.getPasswd(),
     user.getPasswd2(),
     user.getDob(),
     user.getGender()
));
```
> users.add(new User (...)) = add a new list-item (User)

```
System.out.println(users.get(users.size() -1).toString());
```

> users.get(users.size() -1) = get the last list-item (User)

> users.size() -1 = a.e.: the list contains 5 users and it´s size is 5, but user5 is stored at index 4 since the list starts to count from 0.

Here the full code:

```
package com.interns.simpleApp.controller;

import com.interns.simpleApp.model.LoginData;
import com.interns.simpleApp.model.User;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.RequestMapping;

import java.util.ArrayList;
import java.util.List;

@Controller
public class IndexController {

    int maxUsers = 2;
    List<User> users = new ArrayList<>();

    @GetMapping("/")
    public String index() {
        return "index";
    }

    @RequestMapping("/register")
    public String userRegistration(){
        return "register";
    }

    @RequestMapping("/registerInput")
    public String userRegistrationInput(@ModelAttribute User user, Model model) {
        if(user.getFname().isEmpty() ||
                user.getLname().isEmpty()  ||
                user.getEmail().isEmpty()  ||
                user.getPasswd().isEmpty()  ||
                user.getPasswd2().isEmpty()  ||
                user.getDob().isEmpty()
        ) {
            //NOI = Non-Optional Input
            model.addAttribute("NOI", "Please fill all non-optional boxes!");
            return "register";
        } else if (!(user.getPasswd().equals(user.getPasswd2()))) {
            //PDM = Passwords Don´t Match
            model.addAttribute("PDM", "Passwords don´t match!");
            return "register";
        }
        for (User userEmail : users) {
            if (userEmail.getEmail().equals(user.getEmail())) {
                // EAU = Email Already Used
                model.addAttribute("EAU", "An account with this email already exists!");
                return "register";
            }
        }
        if (users.size() +1 > maxUsers) {
            //ULR = User Limit Reached
            model.addAttribute("ULR", "User limit reached!");
            return "register";
        } else {
            if (user.getGender().equals("")) {
                users.add(new User(
                        user.getFname(),
                        user.getLname(),
                        user.getEmail(),
                        user.getPasswd(),
                        user.getPasswd2(),
                        user.getDob(),
                        "Not given"
                ));
            } else {
                users.add(new User(
                        user.getFname(),
                        user.getLname(),
                        user.getEmail(),
                        user.getPasswd(),
                        user.getPasswd2(),
                        user.getDob(),
                        user.getGender()
                ));
            }
        }
        System.out.println(users.get(users.size() -1).toString());
        model.addAttribute("firstname", user.getFname());
        model.addAttribute("lastname", user.getLname());
        return "welcome";
    }


    @RequestMapping("/loginInput")
    public String userLoginInput(@ModelAttribute LoginData login, Model model) {
        for (User userLogin : users) {
            if (userLogin.getEmail().equals(login.getLogEmail()) && userLogin.getPasswd().equals(login.getLogPasswd())){
                model.addAttribute("firstname", userLogin.getFname());
                model.addAttribute("lastname", userLogin.getLname());
                return "welcome";
            }
        }
        //NSA = No Such Account
        model.addAttribute("NSA", "No such account!");
        return "login";
    }

    @RequestMapping("/login")
    public String userLogin(){
        return "login";
    }
}

```

### Upgrade to methods

Let´s take a look at the userRegistrationInput() -method. Pretty long isn´t it? How about we take the method and brake it into smaller methods which we just have to call them from our big method?

```
@RequestMapping("/registerInput")
public String userRegistrationInput(@ModelAttribute User user, Model model) {
    if (nonOptionalInputMissing(user)) {
        //NOI = Non-Optional Input
        model.addAttribute("NOI", "Please fill all non-optional boxes!");
        return "register";
    }
    if  (passwordsDontMatch(user)){
        //PDM = Passwords Don´t Match
        model.addAttribute("PDM", "Passwords don´t match!");
        return "register";
    }
    if (emailAlreadyUsed(user)) {
        // EAU = Email Already Used
        model.addAttribute("EAU", "An account with this email already exists!");
        return "register";
    }
    if (userLimitReached()) {
        //ULR = User Limit Reached
        model.addAttribute("ULR", "User limit reached!");
        return "register";
    }
    
    addUser(user);
    System.out.println(users.get(users.size() -1).toString());
    model.addAttribute("firstname", user.getFname());
    model.addAttribute("lastname", user.getLname());
    return "welcome";
}

public boolean nonOptionalInputMissing(User user) {
    return user.getFname().isEmpty() ||
            user.getLname().isEmpty()  ||
            user.getEmail().isEmpty()  ||
            user.getPasswd().isEmpty()  ||
            user.getPasswd2().isEmpty()  ||
            user.getDob().isEmpty();
}

public boolean passwordsDontMatch(User user){
    return (!(user.getPasswd().equals(user.getPasswd2())));
}

public boolean emailAlreadyUsed(User user){
    for (User userEmail : users) {
        return userEmail.getEmail().equals(user.getEmail());
    }
    return false;
}

public boolean userLimitReached(){
    return users.size() +1 > maxUsers;
}

public boolean noGenderGiven(User user){
    return user.getGender().isEmpty();
}

public void addUser(User user) {
    if (noGenderGiven(user)) {
        users.add(new User(user.getFname(), user.getLname(), user.getEmail(), user.getPasswd(), user.getPasswd2(), user.getDob(), "Not given"));
    } else {
        users.add(new User(user.getFname(), user.getLname(), user.getEmail(), user.getPasswd(), user.getPasswd2(), user.getDob(), user.getGender()));
    }
}
```

Well, now we have our code sorted (more or less), so let´s do the other methods as well.

This is how the result should look like: 

```
package com.interns.simpleApp.controller;

import com.interns.simpleApp.model.LoginData;
import com.interns.simpleApp.model.User;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.RequestMapping;

import java.util.ArrayList;
import java.util.List;

@Controller
public class IndexController {

    int maxUsers = 2;
    List<User> users = new ArrayList<>();

    @GetMapping("/")
    public String index() {
        return "index";
    }

    @RequestMapping("/register")
    public String userRegistration(){
        return "register";
    }

    @RequestMapping("/registerInput")
    public String userRegistrationInput(@ModelAttribute User user, Model model) {
        if (nonOptionalInputMissing(user)) {
            //NOI = Non-Optional Input
            model.addAttribute("NOI", "Please fill all non-optional boxes!");
            return "register";
        }
        if  (passwordsDontMatch(user)){
            //PDM = Passwords Don´t Match
            model.addAttribute("PDM", "Passwords don´t match!");
            return "register";
        }
        if (emailAlreadyUsed(user)) {
            // EAU = Email Already Used
            model.addAttribute("EAU", "An account with this email already exists!");
            return "register";
        }
        if (userLimitReached()) {
            //ULR = User Limit Reached
            model.addAttribute("ULR", "User limit reached!");
            return "register";
        }

        addUser(user);
        System.out.println(users.get(users.size() -1).toString());
        model.addAttribute("firstname", user.getFname());
        model.addAttribute("lastname", user.getLname());
        return "welcome";
    }

    public boolean nonOptionalInputMissing(User user) {
        return user.getFname().isEmpty() ||
                user.getLname().isEmpty()  ||
                user.getEmail().isEmpty()  ||
                user.getPasswd().isEmpty()  ||
                user.getPasswd2().isEmpty()  ||
                user.getDob().isEmpty();
    }

    public boolean passwordsDontMatch(User user){
        return (!(user.getPasswd().equals(user.getPasswd2())));
    }

    public boolean emailAlreadyUsed(User user){
        for (User userEmail : users) {
            return userEmail.getEmail().equals(user.getEmail());
        }
        return false;
    }

    public boolean userLimitReached(){
        return users.size() +1 > maxUsers;
    }

    public boolean noGenderGiven(User user){
        return user.getGender().isEmpty();
    }

    public void addUser(User user) {
        if (noGenderGiven(user)) {
            users.add(new User(user.getFname(), user.getLname(), user.getEmail(), user.getPasswd(), user.getPasswd2(), user.getDob(), "Not given"));
        } else {
            users.add(new User(user.getFname(), user.getLname(), user.getEmail(), user.getPasswd(), user.getPasswd2(), user.getDob(), user.getGender()));
        }
    }

    @RequestMapping("/loginInput")
    public String userLoginInput(@ModelAttribute LoginData login, Model model) {
        for (User userLogin : users) {
            if (successfulLogin(login, userLogin)){
                model.addAttribute("firstname", userLogin.getFname());
                model.addAttribute("lastname", userLogin.getLname());
                return "welcome";
            }
        }
        //NSA = No Such Account
        model.addAttribute("NSA", "No such account!");
        return "login";
    }

    public boolean successfulLogin(LoginData login, User userLogin){
        return userLogin.getEmail().equals(login.getLogEmail()) && userLogin.getPasswd().equals(login.getLogPasswd());
    }

    @RequestMapping("/login")
    public String userLogin(){
        return "login";
    }
}
```

### Delete existing account

Ok we can crate accounts which is totally fine, but what if we don´t want / need an account anymore and want to delete it?

##### 1. IndexController

To delete an existing account we have to create a new method:

```
@RequestMapping("/deleteAccount")
public String deleteAccount(String passwd, Model model){
    System.out.println(activeUser);
    if (passwd.equals(activeUser.getPasswd())){
        users.remove(activeUser);
        model.addAttribute("DS", "Deletion successful!");
        return "register";
    }
    model.addAttribute("firstname", activeUser.getFname());
    model.addAttribute("lastname", activeUser.getLname());
    model.addAttribute("DF", "Check password!");
    return "welcome";
}
```

I also added a new static variable called `activeUser` so the programm actually remembers which user is logged in.

You have to inizialize it at the very top of the controller (right under our list) and it´s value is set at the end of userRegistrationInput() and loginInput():

```
@RequestMapping("/registerInput")
public String userRegistrationInput(@ModelAttribute User user, Model model) {
    if (nonOptionalInputMissing(user)) {
        //NOI = Non-Optional Input
        model.addAttribute("NOI", "Please fill all non-optional boxes!");
        return "register";
    }
    if  (passwordsDontMatch(user)){
        //PDM = Passwords Don´t Match
        model.addAttribute("PDM", "Passwords don´t match!");
        return "register";
    }
    if (emailAlreadyUsed(user)) {
        // EAU = Email Already Used
        model.addAttribute("EAU", "An account with this email already exists!");
        return "register";
    }
    if (userLimitReached()) {
        //ULR = User Limit Reached
        model.addAttribute("ULR", "User limit reached!");
        return "register";
    }

    addUser(user);
    System.out.println(users.get(users.size() -1).toString());
    model.addAttribute("firstname", user.getFname());
    model.addAttribute("lastname", user.getLname());
    activeUser = user;
    return "welcome";
}
``` 

```
@RequestMapping("/loginInput")
public String userLoginInput(@ModelAttribute LoginData login, Model model) {
    for (User userLogin : users) {
        if (successfulLogin(login, userLogin)){
            model.addAttribute("firstname", userLogin.getFname());
            model.addAttribute("lastname", userLogin.getLname());
            activeUser = userLogin;
            return "welcome";
        }
    }
    //NSA = No Such Account
    model.addAttribute("NSA", "No such account!");
    return "login";
}
```

!ATTENTION: Now it´s important that you don´t just click the arrow in your browser to go back since this also undos the deletion. We will handle it in the next Step.

### Adding navigation buttons

##### 1. IndexController

Well that´s quiet simple. Just add this method:

```
@RequestMapping("/index")
public String navigateToIndex() {
    return "index";
}
```

"But what about navigating to login and register, don´t we need a method for them as well?". Yes, but no. We NEED a method for each of them, but remember the starting page where you can choose from wether you want to login or register? Let´s use those methods.

##### 2. Adding buttons to html

To register:

```
<form action="register" method="post">
    <button type="submit">Register</button>
</form>
```

To login:

```
<form action="login" method="post">
    <button type="submit">Login</button>
<form>
```

To start:

```
<form action="index" method="post">
    <button type="submit">Back to start</button>
</form>
```

### Adding clear buttons

##### 1. IndexController

We don´t actually need a new method for clearing the input. We can just use the login / register -method from the beginning since this simply reloads the page and the input will be deleted.

##### 2. Adding buttons to html

Clear Register:

```
<form action="register" method="post">
    <button type="submit">Clear</button>
</form>
```

Clear Login:

```
<form action="login" method="post">
    <button type="submit">Clear</button>
</form>
```

### Min user age 

###### 1. IndexController

Add a new requirement and method:

```
if (userToYoung(user)){
    model.addAttribute("TY", "You have to be at least 18 years old!");
    return "register";
}
```

```
public boolean toYoung(User user){
    String[] DMY = user.getDob().split("-");
    Date dob = new Date(Integer.parseInt(DMY[0]), Integer.parseInt(DMY[1]), Integer.parseInt(DMY[2]));
    return (LocalDate.now().getYear() - dob.getYear() < 18);
}
```

##### 2. Register

Don´t forget the message:

```
<h3 th:text=${TY}>You have to be at least 18 years old!</h3>
```

***

### The end

Well, that´s about it. Now we have a fully functional login / register page. There are indeed some additions you could make but we will ignore them for now.

Additions:

> (min password length)

> (non-optional input for login)

> (change email after login)

Here´s the final code:

#### IndexController:

```
package com.interns.simpleApp.controller;

import com.interns.simpleApp.model.LoginData;
import com.interns.simpleApp.model.User;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.RequestMapping;

import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Date;
import java.util.List;

@Controller
public class IndexController {

    int maxUsers = 2;
    List<User> users = new ArrayList<>();
    User activeUser;

    @GetMapping("/")
    public String index() {
        return "index";
    }

    @RequestMapping("/register")
    public String userRegistration() {
        return "register";
    }

    @RequestMapping("/registerInput")
    public String userRegistrationInput(@ModelAttribute User user, Model model) {
        if (nonOptionalInputMissing(user)) {
            //NOI = Non-Optional Input
            model.addAttribute("NOI", "Please fill all non-optional boxes!");
            return "register";
        }
        if  (passwordsDontMatch(user)) {
            //PDM = Passwords Don´t Match
            model.addAttribute("PDM", "Passwords don´t match!");
            return "register";
        }
        if (emailAlreadyUsed(user)) {
            // EAU = Email Already Used
            model.addAttribute("EAU", "An account with this email already exists!");
            return "register";
        }
        if (userToYoung(user)){
            model.addAttribute("TY", "You have to be at least 18 years old!");
            return "register";
        }
        if (userLimitReached()) {
            //ULR = User Limit Reached
            model.addAttribute("ULR", "User limit reached!");
            return "register";
        }

        addUser(user);
        System.out.println(users.get(users.size() -1).toString());
        model.addAttribute("firstname", user.getFname());
        model.addAttribute("lastname", user.getLname());
        activeUser = user;
        return "welcome";
    }

    public boolean nonOptionalInputMissing(User user) {
        return user.getFname().isEmpty() ||
                user.getLname().isEmpty()  ||
                user.getEmail().isEmpty()  ||
                user.getPasswd().isEmpty()  ||
                user.getPasswd2().isEmpty()  ||
                user.getDob().isEmpty();
    }

    public boolean passwordsDontMatch(User user) {
        return (!(user.getPasswd().equals(user.getPasswd2())));
    }

    public boolean emailAlreadyUsed(User user) {
        for (User userEmail : users) {
            return userEmail.getEmail().equals(user.getEmail());
        }
        return false;
    }

    public boolean userLimitReached() {
        return users.size() +1 > maxUsers;
    }

    public boolean userToYoung(User user){
        String[] YDM = user.getDob().split("-");
        Date dob = new Date(Integer.parseInt(YDM[0]), Integer.parseInt(YDM[1]), Integer.parseInt(YDM[2]));
        return (LocalDate.now().getYear() - dob.getYear() < 18);
    }

    public boolean noGenderGiven(User user) {
        return user.getGender().isEmpty();
    }

    public void addUser(User user) {
        if (noGenderGiven(user)) {
            users.add(new User(user.getFname(), user.getLname(), user.getEmail(), user.getPasswd(), user.getPasswd2(), user.getDob(), "Not given"));
        } else {
            users.add(new User(user.getFname(), user.getLname(), user.getEmail(), user.getPasswd(), user.getPasswd2(), user.getDob(), user.getGender()));
        }
    }

    @RequestMapping("/loginInput")
    public String userLoginInput(@ModelAttribute LoginData login, Model model) {
        for (User userLogin : users) {
            if (successfulLogin(login, userLogin)) {
                model.addAttribute("firstname", userLogin.getFname());
                model.addAttribute("lastname", userLogin.getLname());
                activeUser = userLogin;
                return "welcome";
            }
        }
        //NSA = No Such Account
        model.addAttribute("NSA", "No such account!");
        return "login";
    }

    public boolean successfulLogin(LoginData login, User userLogin) {
        return userLogin.getEmail().equals(login.getLogEmail()) && userLogin.getPasswd().equals(login.getLogPasswd());
    }

    @RequestMapping("/login")
    public String userLogin() {
        return "login";
    }

    @RequestMapping("/deleteAccount")
    public String deleteAccount(String passwd, Model model) {
        System.out.println(activeUser);
        if (passwd.equals(activeUser.getPasswd())) {
            users.remove(activeUser);
            model.addAttribute("DS", "Account deleted successfully");
            return "register";
        }
        model.addAttribute("firstname", activeUser.getFname());
        model.addAttribute("lastname", activeUser.getLname());
        model.addAttribute("DF", "Check password!");
        return "welcome";
    }

    @RequestMapping("/index")
    public String navigateToIndex() {
        return "index";
    }
}
```

#### LoginData:

```
package com.interns.simpleApp.model;

public class LoginData {
    private String logEmail;
    private String logPasswd;

    public LoginData(String logEmail, String logPasswd) {
        this.logEmail = logEmail;
        this.logPasswd = logPasswd;
    }

    public String getLogEmail() {
        return logEmail;
    }
    public void setLogEmail(String logEmail) {
        this.logEmail = logEmail;
    }
    public String getLogPasswd() {
        return logPasswd;
    }
    public void setLogPasswd(String logPasswd) {
        this.logPasswd = logPasswd;
    }
}
```

User:

```
package com.interns.simpleApp.model;

#### public class User {
    private String fname;
    private String lname;
    private String email;
    private String passwd;
    private String passwd2;
    private String dob;
    private String gender;

    public User(String fname, String lname, String email, String passwd, String passwd2, String dob, String gender) {
        this.fname = fname;
        this.lname = lname;
        this.email = email;
        this.passwd = passwd;
        this.passwd2 = passwd2;
        this.dob = dob;
        this.gender = gender;
    }

    public String getFname() {
        return fname;
    }
    public void setFname(String fname) {
        this.fname = fname;
    }
    public String getLname() {
        return lname;
    }
    public void setLname(String lname) {
        this.lname = lname;
    }
    public String getEmail() {
        return email;
    }
    public void setEmail(String email) {
        this.email = email;
    }
    public String getPasswd() {
        return passwd;
    }
    public void setPasswd(String passwd) {
        this.passwd = passwd;
    }
    public String getDob() {
        return dob;
    }
    public void setDob(String dob) {
        this.dob = dob;
    }
    public String getGender() {
        return gender;
    }
    public void setGender(String gender) {
        this.gender = gender;
    }
    public String getPasswd2() {
        return passwd2;
    }
    public void setPasswd2(String passwd2) {
        this.passwd2 = passwd2;
    }

    @Override
    public String toString() {
        return "User{" +
                "fname='" + fname + '\'' +
                ", lname='" + lname + '\'' +
                ", email='" + email + '\'' +
                ", passwd='" + passwd + '\'' +
                ", dob='" + dob + '\'' +
                ", gender='" + gender + '\'' +
                '}';
    }
}
```

SimpleAppApplication:

```
#### package com.interns.simpleApp;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SimpleAppApplication {
	public static void main(String[] args) {
		SpringApplication.run(SimpleAppApplication.class, args);
	}


}
```

#### index.html:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>index</title>
</head>
<body>
<h1>Login or create a new account</h1>

<form action="register" method="post">
    <button type="submit">Register</button>
</form>
<form action="login" method="post">
    <button type="submit">Login</button>
</form>

</body>
</html>
```

#### login.html:

```
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.w3.org/1999/xhtml">
<head>
    <meta charset="UTF-8">
    <title>login</title>
</head>
<body>
<h1>Login an existing account</h1>
<form action="loginInput" method="post">
    <label for="logEmail">Email :</label> <br/>
    <input type="email" name="logEmail" id="logEmail"/> <br/>

    <label for="logPasswd">Password :</label> <br/>
    <input type="password" name="logPasswd" id="logPasswd"/> <br/>
    <button type="submit">Login</button>
</form>
<form action="login" method="post">
    <button type="submit">Clear</button>
</form>
    <h3 th:text=${NSA}>No such account</h3>
    <p/>
    <h3>Don´t have an account?</h3>
    <form action="register" method="post">
        <button type="submit">Register</button>
    </form>
    <h3>or</h3>
    <form action="index" method="post">
        <button type="submit">Back to start</button>
    </form>
</body>
</html>
```

#### register.html:

```
<!DOCTYPE html>
<html xmln:th=www.thymeleaf.org xmlns:xmln="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.w3.org/1999/xhtml" lang="en">
<head>
    <meta charset="UTF-8">
    <title>register</title>
</head>
<body>
    <h1>Create a new account</h1>
    <form action="registerInput" method="post">
        <label for="fname">First name :</label> <br/>
        <input type="text" name="fname" id="fname"/> <br/>

        <label for="lname">Last name :</label> <br/>
        <input type="text" name="lname" id="lname"/> <br/>

        <label for="email">Email :</label> <br/>
        <input type="email" name="email" id="email"/> <br/>

        <label for="dob">DoB :</label> <br/>
        <input type="date" name="dob" id="dob"/> <br/>

        <label for="passwd">Password :</label> <br/>
        <input type="password" name="passwd" id="passwd"/> <br/>

        <label for="passwd2">Verify password :</label> <br/>
        <input type="password" name="passwd2" id="passwd2"/> <br/>

        <label for="gender">Gender (OPTIONAL):</label> <br/>
        <select name="gender" id="gender">
            <option value=""></option>
            <option value="male">Male</option>
            <option value="female">Female</option>
            <option value="other">Other</option>
        </select> <br/>
        <button type="submit">Register</button>
    </form>
    <form action="register" method="post">
        <button type="submit">Clear</button>
    </form>
    <h3 th:text=${PDM}>Passwords don´t match</h3>
    <h3 th:text=${NOI}>Non-optional input</h3>
    <h3 th:text=${EAU}>Email already used</h3>
    <h3 th:text=${ULR}>User limit reached</h3>
    <h3 th:text=${DS}>Account deleted successfully</h3>
    <h3 th:text=${TY}>You have to be at least 18 years old!</h3>
    <p/>
    <h3>Already have an account?</h3>
    <form action="login" method="post">
        <button type="submit">Login</button>
    </form>
    <h3>or</h3>
    <form action="index" method="post">
        <button type="submit">Back to start</button>
    </form>
</body>
</html>
```

#### welcome.html:

```
<!DOCTYPE html>
<html xmln:th=www.thymeleaf.org xmlns:xmln="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.w3.org/1999/xhtml" lang="en">
<head>
    <meta charset="UTF-8">
    <title>welcome</title>
</head>
<body>
    <h4>Welcome user:</h4>
    <h4 th:text=${firstname}>firstname</h4>
    <h4 th:text=${lastname}>lastname</h4>

    <form action="deleteAccount" method="post">
        <label for="passwd">Password :</label> <br/>
        <input type="password" name="passwd" id="passwd"/> <br/>

        <button type="submit">Delete Account</button>
    </form>
    <h3 th:text=${DF}>Check password!</h3>
    <p/>
    <form action="register" method="post">
        <button type="submit">Back to registration</button>
    </form>
    <form action="login" method="post">
        <button type="submit">Back to login</button>
    </form>
</body>
</html>
```
