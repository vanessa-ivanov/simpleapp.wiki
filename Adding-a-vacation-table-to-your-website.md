# Step 1: Adding a Vacation class

```
package com.interns.simpleApp.model;

import java.time.LocalDate;
import java.time.Period;
import java.util.List;

public class Vacation {
    private LocalDate startDate;
    private LocalDate endDate;
    private int id;

    private static int vacationID = 0;

    public Vacation (LocalDate startDate, LocalDate endDate) {
        this.startDate = startDate;
        this.endDate = endDate;
        id = ++vacationID;
    }

    public int durationInDays() {
        Period period = Period.between(startDate, endDate);
        return period.getDays() +1;
    }

    public void setStartDate(LocalDate startDate) {
        this.startDate = startDate;
    }
    public LocalDate getStartDate() {
        return startDate;
    }

    public void setEndDate(LocalDate endDate) {
        this.endDate = endDate;
    }
    public LocalDate getEndDate() {
        return endDate;
    }

    public int getId() {
        return id;
    }

    public boolean vacationInputImpossible() {
        if (startDate.isAfter(endDate)){
            return true;
        }
        if (startDate.isBefore(LocalDate.now())){
            return true;
        }
        return false;
    }

    public static boolean notEnoughVacationDays(List<Vacation> vacations, Vacation vacation) {
        return (vacationDaysLeft(vacations) - vacation.durationInDays() < 0);
    }

    public static int vacationDaysLeft(List<Vacation> vacations) {
        int vacationDaysLeft = 30;
        for (Vacation vacation : vacations) {
            vacationDaysLeft -= (Period.between(vacation.startDate, vacation.getEndDate()).getDays() +1);
        }
        return vacationDaysLeft;
    }

    public static void reduceId(List<Vacation> vacations, int deletedId){
        for (Vacation vacation : vacations) {
            if (vacation.id > deletedId) {
                vacation.id -= 1;
            }
        }
        reduceVacationID();
    }

    public static void reduceVacationID() {
        vacationID -= 1;
    }
}
```

Ok now let´s brake it into smaller pieces:

### Variables & constructor

```
private LocalDate startDate;
private LocalDate endDate;
private int id;

private static int vacationID = 0;

public Vacation (LocalDate startDate, LocalDate endDate) {
    this.startDate = startDate;
    this.endDate = endDate;
    id = ++vacationID;
}

public int durationInDays() {
    Period period = Period.between(startDate, endDate);
    return period.getDays() +1;
}
```

> startDate = the Date when the vacation starts

> endDate = the Date when the vacation ends

> id = the id of the vacation, so it´s easier to identify

> vacationID = it increases the id of the vacation if a new vacation is created

### getter(), setter() and durationInDays()

```
public int durationInDays() {
    Period period = Period.between(startDate, endDate);
    return period.getDays() +1;
}

public void setStartDate(LocalDate startDate) {
    this.startDate = startDate;
}
public LocalDate getStartDate() {
    return startDate;
}

public void setEndDate(LocalDate endDate) {
    this.endDate = endDate;
}
public LocalDate getEndDate() {
    return endDate;
}

public int getId() {
    return id;
}
```

> durationInDays() = duration of the vacation in days

> getter() = get the value of a variable

> setter() = change / set the value of the value

### Additional methods

```
public boolean vacationInputImpossible() {
    if (startDate.isAfter(endDate)){
        return true;
    }
    if (startDate.isBefore(LocalDate.now())){
        return true;
    }
    return false;
}

public static boolean notEnoughVacationDays(List<Vacation> vacations, Vacation vacation) {
    return (vacationDaysLeft(vacations) - vacation.durationInDays() < 0);
}

public static int vacationDaysLeft(List<Vacation> vacations) {
    int vacationDaysLeft = 30;
    for (Vacation vacation : vacations) {
        vacationDaysLeft -= (Period.between(vacation.startDate, vacation.getEndDate()).getDays() +1);
    }
    return vacationDaysLeft;
}

public static void reduceId(List<Vacation> vacations, int deletedId){
    for (Vacation vacation : vacations) {
        if (vacation.id > deletedId) {
            vacation.id -= 1;
        }
    }
    reduceVacationID();
}

public static void reduceVacationID() {
    vacationID -= 1;
}
```

> vacationInputImpossible() = checks if the vacation is even possible

> notEnoughVacationDays() = checks if the user ran out of vacation days

> vacationDaysLeft() = returns how many vacation days the user has left (total: 30 days)

> reduceId() = reduces the id of every vacation greater than the deleted vacation

> reduceVacationID() = reduces the id counter so the next id after a deletion beginns where the last vacation ends

# Step 3: Additions to User class

```
package com.interns.simpleApp.model;

import java.util.ArrayList;
import java.util.List;
import java.time.format.DateTimeFormatter;

public class User {
    private String fname;
    private String lname;
    private String email;
    private String passwd;
    private String passwd2;
    private String dob;
    private String gender;
    private List<Vacation> vacations = new ArrayList<>();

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
    public String getLname() {
        return lname;
    }
    public String getEmail() {
        return email;
    }
    public String getPasswd() {
        return passwd;
    }
    public String getDob() {
        return dob;
    }
    public String getGender() {
        return gender;
    }
    public String getPasswd2() {
        return passwd2;
    }
    public List<Vacation> getVacations() {
        return vacations;
    }

    public void addVacation(Vacation vacation) {
        vacations.add(vacation);
    }

    public void printUserVacations() {
        if (vacations.size() == 0){
            System.out.println("no vacations");
        } else {
            DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd.MM.yyyy");
            for (Vacation vacation : vacations){
                System.out.println("Start: " + vacation.getStartDate().format(formatter)
                        + "| End: " + vacation.getEndDate().format(formatter)
                        + "| Duration in Days: " + vacation.durationInDays());
            }
        }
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

The same thing again.

### Add Vacation list

```
private String fname;
    private String lname;
    private String email;
    private String passwd;
    private String passwd2;
    private String dob;
    private String gender;
    private List<Vacation> vacations = new ArrayList<>();
```

>  private List<Vacation> vacations = new ArrayList<>() = added Vacation list for every user

### getter / adder for Vacation list

```
public List<Vacation> getVacations() {
    return vacations;
}

public void addVacation(Vacation vacation) {
    vacations.add(vacation);
}

```

> getVacations() = returns Vacation List

> addVacation() = adds vacation to Vacation list

### printUserVacations() & toString()

```
public void printUserVacations() {
    if (vacations.size() == 0){
        System.out.println("no vacations");
    } else {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd.MM.yyyy");
        for (Vacation vacation : vacations){
            System.out.println("Start: " + vacation.getStartDate().format(formatter)
                    + "| End: " + vacation.getEndDate().format(formatter)
                    + "| Duration in Days: " + vacation.durationInDays());
        }
    }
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
```

> printUserVacations() = prints every user-vacation on the terminal 

> toString() = prints user informations on the terminal

# Step 4: Additions to IndexController

```
package com.interns.simpleApp.controller;

import com.interns.simpleApp.model.LoginData;
import com.interns.simpleApp.model.User;
import com.interns.simpleApp.model.Vacation;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import java.io.IOException;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Date;
import java.util.List;
import java.util.logging.Level;
import java.util.logging.Logger;

@Controller
public class IndexController {

    int maxUsers = 2;
    List<User> users = new ArrayList<>();
    User activeUser;

    Logger logger = Logger.getLogger(Logger.GLOBAL_LOGGER_NAME);


    @GetMapping("/")
    public String index() {
        logger.setLevel(Level.ALL);
        logger.info("USER ENTERED START PAGE");

        return "index";
    }

    @RequestMapping("/register")
    public String userRegistration() {
        return "register";
    }

    @RequestMapping("/registerInput")
    public String userRegistrationInput(User user, Model model) {
        logger.setLevel(Level.ALL);
        logger.info("USER TRYING TO REGISTER");
        if (nonOptionalInputMissing(user)) {
            //NOI = Non-Optional Input
            model.addAttribute("NOI", "Please fill all non-optional boxes!");
            logger.warning("REGISTER FAILED!");
            return "register";
        }
        if  (passwordsDontMatch(user)) {
            //PDM = Passwords Don´t Match
            model.addAttribute("PDM", "Passwords don´t match!");
            logger.warning("REGISTER FAILED!");
            return "register";
        }
        if (emailAlreadyUsed(user)) {
            // EAU = Email Already Used
            model.addAttribute("EAU", "An account with this email already exists!");
            logger.warning("REGISTER FAILED!");
            return "register";
        }
        if (userToYoung(user)){
            model.addAttribute("TY", "You have to be at least 18 years old!");
            logger.warning("REGISTER FAILED!");
            return "register";
        }
        if (userLimitReached()) {
            //ULR = User Limit Reached
            model.addAttribute("ULR", "User limit reached!");
            logger.warning("REGISTER FAILED!");
            return "register";
        }

        logger.info("REGISTER COMPLETE!");
        addUser(user);
        System.out.println(users.get(users.size() -1).toString());
        model.addAttribute("firstname", user.getFname());
        model.addAttribute("lastname", user.getLname());
        activeUser = user;
        model.addAttribute("vacations", getActiveUser().getVacations());
        model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations()));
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
        return false;
        //For Testing false
        // (LocalDate.now().getYear() - dob.getYear() < 18);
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
    public String userLoginInput(LoginData login, Model model) {
        logger.setLevel(Level.ALL);
        logger.info("USER TRYING TO LOGIN");
        for (User userLogin : users) {
            if (successfulLogin(login, userLogin)) {
                model.addAttribute("firstname", userLogin.getFname());
                model.addAttribute("lastname", userLogin.getLname());
                activeUser = userLogin;
                logger.info("LOGIN COMPLETE");
                // Adding vacations to the model
                List<Vacation> vacations = activeUser.getVacations();
                if (vacations != null && !vacations.isEmpty()) {
                    logger.info("Vacations found: " + vacations.size());
                } else {
                    logger.info("No vacations found for the user.");
                }
                model.addAttribute("vacations", getActiveUser().getVacations());
                model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations()));
                return "welcome";
            }
        }
        // NSA = No Such Account
        model.addAttribute("NSA", "No such account!");
        logger.warning("LOGIN FAILED");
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
        logger.setLevel(Level.ALL);
        logger.info("USER TRYING TO DELETE ACCOUNT");
        System.out.println(activeUser);
        if (passwd.equals(activeUser.getPasswd())) {
            users.remove(activeUser);
            model.addAttribute("DS", "Account deleted successfully");
            logger.info("ACCOUNT DELETED");
            return "register";
        }
        model.addAttribute("firstname", activeUser.getFname());
        model.addAttribute("lastname", activeUser.getLname());
        model.addAttribute("DF", "Check password!");
        logger.warning("DELETION FAILED");
        model.addAttribute("vacations", getActiveUser().getVacations());
        model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations()));
        return "welcome";
    }

    @RequestMapping("/index")
    public String navigateToIndex() {
        return "index";
    }

    @RequestMapping("/addVacation")
    public String addVacation(String start, String end, Model model) throws IOException {
        if (vacationInputEmpty(start, end)) {
            model.addAttribute("VIE", "Fill in all data!");
        } else {
            Vacation vacation = vacationFormat(start, end);
            if (Vacation.notEnoughVacationDays(getActiveUser().getVacations(), vacation)) {
                model.addAttribute("NEVD", "Not enough vacation days!");
            } else if (vacation.vacationInputImpossible()) {
                model.addAttribute("CI", "Check input!");
            } else if (overlappingVacations(vacation)) {
                model.addAttribute("VO", "Vacations overlapping!");
            } else {
                getActiveUser().addVacation(vacation);
            }
        }
        model.addAttribute("vacations", getActiveUser().getVacations());
        //VDL = Vacation Days Left
        model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations()));
        model.addAttribute("firstname", activeUser.getFname());
        model.addAttribute("lastname", activeUser.getLname());
        return "welcome";
    }

    public static Vacation vacationFormat(String start, String end) {
        String[] sd = start.split("-");
        LocalDate startDate = LocalDate.of(Integer.parseInt(sd[0]), Integer.parseInt(sd[1]), Integer.parseInt(sd[2]));
        String[] ed = end.split("-");
        LocalDate endDate = LocalDate.of(Integer.parseInt(ed[0]), Integer.parseInt(ed[1]), Integer.parseInt(ed[2]));
        return new Vacation(startDate, endDate);
    }

    @RequestMapping("/deleteVacation")
    public String deleteVacation(int id, Model model) {
        for (Vacation vacation : getActiveUser().getVacations()){
            if (vacation.getId() == id) {
                getActiveUser().getVacations().remove(vacation);
                Vacation.reduceId(getActiveUser().getVacations(), id);
                break;
            }
        }
        model.addAttribute("vacations", getActiveUser().getVacations());
        model.addAttribute("firstname", getActiveUser().getFname());
        model.addAttribute("lastname", getActiveUser().getLname());
        model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations()));
        return "welcome";
    }

    public boolean overlappingVacations(Vacation vacation) {
        //Check all vacations. How do you know which ones are free?
        //for (User user : users) {
            for (Vacation other : getActiveUser().getVacations()) {
                if ((vacation.getStartDate().isBefore(other.getEndDate())
                        && vacation.getStartDate().isAfter(other.getStartDate()))
                        || (vacation.getEndDate().isBefore(other.getEndDate())
                        && vacation.getEndDate().isAfter(other.getStartDate()))
                        || vacation.getStartDate().equals(other.getStartDate())
                        || vacation.getStartDate().equals(other.getEndDate())
                        || vacation.getEndDate().equals(other.getStartDate())
                        || vacation.getEndDate().equals(other.getEndDate())) {
                    return true;
                }
            }
        }
        return false;
    }

    public boolean vacationInputEmpty(String start, String end) {
        return (start.isEmpty() || end.isEmpty());
    }

    public User getActiveUser(){
        for (User user : users) {
            if (userEqual(user, activeUser)) {
                return user;
            }
        }
        System.out.println("No active user set");
        return null;
    }

    public boolean userEqual(User user, User other){
        if (user.getEmail().equals(other.getEmail())) {
            return true;
        }
        return false;
    }
}
```

And the same thing again.

### RegisterInput

```
@RequestMapping("/registerInput")
public String userRegistrationInput(User user, Model model) {
    logger.setLevel(Level.ALL);
    logger.info("USER TRYING TO REGISTER");
    if (nonOptionalInputMissing(user)) {
        //NOI = Non-Optional Input
        model.addAttribute("NOI", "Please fill all non-optional boxes!");
        logger.warning("REGISTER FAILED!");
        return "register";
    }
    if  (passwordsDontMatch(user)) {
        //PDM = Passwords Don´t Match
        model.addAttribute("PDM", "Passwords don´t match!");
        logger.warning("REGISTER FAILED!");
        return "register";
    }
    if (emailAlreadyUsed(user)) {
        // EAU = Email Already Used
        model.addAttribute("EAU", "An account with this email already exists!");
        logger.warning("REGISTER FAILED!");
        return "register";
    }
    if (userToYoung(user)){
        model.addAttribute("TY", "You have to be at least 18 years old!");
        logger.warning("REGISTER FAILED!");
        return "register";
    }
    if (userLimitReached()) {
        //ULR = User Limit Reached
        model.addAttribute("ULR", "User limit reached!");
        logger.warning("REGISTER FAILED!");
        return "register";
    }

    logger.info("REGISTER COMPLETE!");
    addUser(user);
    System.out.println(users.get(users.size() -1).toString());
    model.addAttribute("firstname", user.getFname());
    model.addAttribute("lastname", user.getLname());
    activeUser = user;
    model.addAttribute("vacations", getActiveUser().getVacations());
    model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations()));
    return "welcome";
}
```

> model.addAttribute("vacations", getActiveUser().getVacations()) = creates a model attribute with all user vacations

> model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations())) = creates a model attribute with the remaining user vacation days

### LoginInput 

```
@RequestMapping("/loginInput")
public String userLoginInput(LoginData login, Model model) {
    logger.setLevel(Level.ALL);
    logger.info("USER TRYING TO LOGIN");
    for (User userLogin : users) {
        if (successfulLogin(login, userLogin)) {
            model.addAttribute("firstname", userLogin.getFname());
            model.addAttribute("lastname", userLogin.getLname());
            activeUser = userLogin;
            logger.info("LOGIN COMPLETE");
            model.addAttribute("vacations", getActiveUser().getVacations());
            model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations()));
            return "welcome";
        }
    }
    // NSA = No Such Account
    model.addAttribute("NSA", "No such account!");
    logger.warning("LOGIN FAILED");
    return "login";
}
```

> model.addAttribute("vacations", getActiveUser().getVacations()) = -//-

> model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations())) = -//-

### DeleteAccount()

```
@RequestMapping("/deleteAccount")
public String deleteAccount(String passwd, Model model) {
    logger.setLevel(Level.ALL);
    logger.info("USER TRYING TO DELETE ACCOUNT");
    System.out.println(activeUser);
    if (passwd.equals(activeUser.getPasswd())) {
        users.remove(activeUser);
        model.addAttribute("DS", "Account deleted successfully");
        logger.info("ACCOUNT DELETED");
        return "register";
    }
    model.addAttribute("firstname", activeUser.getFname());
    model.addAttribute("lastname", activeUser.getLname());
    model.addAttribute("DF", "Check password!");
    logger.warning("DELETION FAILED");
    model.addAttribute("vacations", getActiveUser().getVacations());
    model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations()));
    return "welcome";
}
```

> model.addAttribute("vacations", getActiveUser().getVacations()) = -//-

> model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations())) = -//-

### addVacation()

```
@RequestMapping("/addVacation")
public String addVacation(String start, String end, Model model) throws IOException {
    if (vacationInputEmpty(start, end)) {
        model.addAttribute("VIE", "Fill in all data!");
    } else {
        Vacation vacation = vacationFormat(start, end);
        if (Vacation.notEnoughVacationDays(getActiveUser().getVacations(), vacation)) {
            model.addAttribute("NEVD", "Not enough vacation days!");
        } else if (vacation.vacationInputImpossible()) {
            model.addAttribute("CI", "Check input!")
        } else if (overlappingVacations(vacation)) {
            model.addAttribute("VO", "Vacations overlapping!");
        } else {
            getActiveUser().addVacation(vacation);
        }
    }
    model.addAttribute("vacations", getActiveUser().getVacations());
    //VDL = Vacation Days Left
    model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations()));
    model.addAttribute("firstname", activeUser.getFname());
    model.addAttribute("lastname", activeUser.getLname());
    return "welcome";
}
```

> checks if there is any input missing

> formats start and end date into a vacation

> checks if the user has enough vacation days

> checks if the vacation is even possible

> checks if the vacations are overlaping

> adds the vacation to active user vacation list

> model.addAttribute("vacations", getActiveUser().getVacations()) = -//-

> model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations())) = -//-

### VacationFormat()

```
public static Vacation vacationFormat(String start, String end) {
    String[] sd = start.split("-");
    LocalDate startDate = LocalDate.of(Integer.parseInt(sd[0]), Integer.parseInt(sd[1]), Integer.parseInt(sd[2]));
    String[] ed = end.split("-");
    LocalDate endDate = LocalDate.of(Integer.parseInt(ed[0]), Integer.parseInt(ed[1]), Integer.parseInt(ed[2]));
    return new Vacation(startDate, endDate);
}
```

> takes the date-String from the html input, splits it and makes a LocalDate out of it

> takes start and end date and makes a vacation out of it

### DeleteVacation()

``` 
@RequestMapping("/deleteVacation")
public String deleteVacation(int id, Model model) {
    for (Vacation vacation : getActiveUser().getVacations()){
        if (vacation.getId() == id) {
            getActiveUser().getVacations().remove(vacation);
            Vacation.reduceId(getActiveUser().getVacations(), id);
            break;
        }
    }
    model.addAttribute("vacations", getActiveUser().getVacations());
    model.addAttribute("firstname", getActiveUser().getFname());
    model.addAttribute("lastname", getActiveUser().getLname());
    model.addAttribute("VDL", Vacation.vacationDaysLeft(getActiveUser().getVacations()));
    return "welcome";
}
```

> checks if ids are matching and deletes the vacation with the matching id

### OverlappingVacations()

```
public boolean overlappingVacations(Vacation vacation) {
    //Check all vacations. How do you know which ones are free?
    //for (User user : users) {
        for (Vacation other : getActiveUser().getVacations()) {
            if ((vacation.getStartDate().isBefore(other.getEndDate())
                    && vacation.getStartDate().isAfter(other.getStartDate()))
                    || (vacation.getEndDate().isBefore(other.getEndDate())
                    && vacation.getEndDate().isAfter(other.getStartDate()))
                    || vacation.getStartDate().equals(other.getStartDate())
                    || vacation.getStartDate().equals(other.getEndDate())
                    || vacation.getEndDate().equals(other.getStartDate())
                    || vacation.getEndDate().equals(other.getEndDate())) {
                return true;
            }
        }
    }
    return false;
}
```

> checks if new vacation is overlapping with existing ones

### Additional methods

```
public boolean vacationInputEmpty(String start, String end) {
    return (start.isEmpty() || end.isEmpty());
}

public User getActiveUser(){
    for (User user : users) {
        if (userEqual(user, activeUser)) {
            return user;
        }
    }
    System.out.println("No active user set");
    return null;
}

public boolean userEqual(User user, User other){
    if (user.getEmail().equals(other.getEmail())) {
        return true;
    }
    return false;
}
```

> vacationInputEmpty() = checks if any of the input is empty

> getActiveUser() = returns activeUser ... why? With existing activeUser variable the vacations won´t be safed.

> userEqual() = checks if user equal -> only checks email because every email has to be unique

# Step 5: HTML

// Rest coming soon