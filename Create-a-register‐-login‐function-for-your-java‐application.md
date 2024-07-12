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


##### Back to the IdexController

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

I have to mention if you want to create 11 users which is simply not possible when the array length is only 10 you will just get an ArrayOutOfBoundException but we will fix it later.

#### Bringing the user input back to HTML with Thymeleaf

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

DONT FORGET TO IMPORT THE NEEDED THINGS!



REST COMING SOON ... (How should it look like ... )


