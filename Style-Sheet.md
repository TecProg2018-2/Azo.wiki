## 0. Summary

[1. Naming](#1-naming)

[2. Formatting](#2-formatting)

[3. Commenting](#3-commenting)
* [3.1 General](#31-general)
* [3.2 Classes](#32-classes)
* [3.3 Routines](#33-routines)
* [3.4 Variables](#34-variables)
* [3.5 Paragraphs](#35-paragraphs)
* [3.6 Control Structures](#36-control-structures)
* [3.7 Individual Lines](#37-individual-lines)
* [3.8 Files](#38-files)

[4. Best Practices](#4-best-practices)

[5. Assertions](#5-assertions)

[6. Logging System](#6-logging-system)
* [6.1 Info](#61-info)
* [6.2 Warn](#62-warn)
* [6.3 Error](#63-error)
* [6.4 Debug](#64-debug)
* [6.5 Assert](#65-assert)





-----

## 1. Naming

**1.1.** Use camelCase to name attributes.

``` C++

    // Good example
    string studentName;
  

    // Bad example
    string studentname;

```

**1.2.** Use camelCase to name methods and parameters.

``` C++

    // Good example
    void setStudentName(int studentName) {
        this.studentName = studentName;
    }

    // Bad example
    void setstudentname(int studentname) {
        this.studentname = studentname;
    }
```

**1.3.** Every method name must express verbally what it does.

``` C++

    // Good example
    void registerUser(User user) {
        UserDAO userDAO = new UserDAO();

        userDAO.saveUser(user);
    }

    // Bad example
    void userRegistration(User user) {
        UserDAO userDAO = new UserDAO();
        userDAO.saveUser(user);
    }

```

**1.4.** Use PascalCase to name classes and interfaces.

``` Java

    // Good example
    class EventException : public Exception {
        ...

    }

    // Bad example
    class eventexception : public Exception {
        ...

    }
```

**1.5.** Use significative names on attributes. Abbreviations must not be used.

``` C++

    // Good example
    string playButtonText;

    // Bad example
    Button pbt;

```

**1.6.**  There must not be attributes named with a single character, like `a`, `b`, `c`. The only exception is iterator`(ex: i)` on loops.

``` C++

    // Good example
    Button playButton;

    // Bad example
    Button b;

```

**1.7.** Constants must be written on SCREAMING_SNAKE_CASE.

``` C++

    // Good example
    const int MINIMUM_PASSWORD_HEIGHT = 6;

    // Bad example
    const int MINIMUMPASSWORDHEIGHT = 6;

```

**1.8.** Treat acronyms as words.

``` C++

    // Good example
    string urlPost = https://google/api/save;

    // Bad example
    string URLPost = https://google/api/save;

```

**[[Back to top|Style-Sheet]]**

-----
## 2. Formatting 

**2.1.** Use size 4 TAB to indent.

``` C++
    
    // Good example
    string getStudentName() {
        return studentName;
    }

    // Bad example
    string getStudentName() {
    return studentName;
    }
```

**2.2.** Skip a line to separate logical groups.

``` C++

    // Good example
    int imgFlags = IMG_INIT_PNG;

    if (SDL_Init(SDL_INIT_VIDEO|SDL_INIT_AUDIO) < 0) {
        throwError("SDL_Init");
    }

    if (!(IMG_Init(IMG_INIT_PNG) & imgFlags)) {
        throwError("IMG_Init");
    } else {
        doLikeThis();
    }

    // Bad example
    int imgFlags = IMG_INIT_PNG;
    if (SDL_Init(SDL_INIT_VIDEO|SDL_INIT_AUDIO) < 0) {
        throwError("SDL_Init");
    }
    if (!(IMG_Init(IMG_INIT_PNG) & img_flags)) {
        throwError("IMG_Init");
    }

```

**2.3.** Single line expressions must not have more than 80 characters.

``` C++

    // Good example
    string convertStudentToJson(Student studentToSave) {
        JSONStringer studentJson = new JSONStringer();
        try {
            studentJson.object()
               .key("id").value(studentToSave.getId())
               .key("name").value(studentToSave.getName())
               .key("institution").value(studentToSave.getInstitution())
               .key("rate").value(studentToSave.getRate())
               .key("group").value(studentToSave.getGroup())
               .key("class").value(studentToSave.getClass())
               .key("photoPath").value(studentToSave.getPhotoPath())
               .endObject();
        }catch (JSONException e) {
            e.printStackTrace();
        }
        return studentJson.toString();
    }

    // Bad example
    string convertStudentToJson(Student studentToSave) {
        JSONStringer studentJson = new JSONStringer();
        try {
            studentJson.object().key("id").value(studentToSave.getId()).key("name").value(studentToSave.getName()).key("institution").value(studentToSave.getInstitution()).key("rate").value(studentToSave.getRate()).key("group").value(studentToSave.getGroup()).key("class").value(studentToSave.getClass()).key("photoPath").value(studentToSave.getPhotoPath()).endObject();
        } catch (JSONException e) {
            e.printStackTrace();
        }
        return studentJson.toString();
    }

```

**2.4.** Do not skip a line to open a bracket that belongs to a method, loop or conditional structure. Instead, give it a single space. The closing bracket must have the same indentation level as its own structure.

``` C++

    // Good example
    std::list<Group> getClassGroups() {
        return groups;
    }

    // Bad example
    std::list<Group> getClassGroups()
    {
        return groups;
    }

```

**2.5.** There must be a space between operators.

``` C++
    
    // Good example
    void setClassIdOwner(int idOwner) {
        this.idOwner = idOwner;
    }

    // Bad example
    void setClassIdOwner(int idOwner) {
        this.idOwner=idOwner;
    }

```

**2.6.** There must not be any space after `(`, `[` and before `)`, `]`.

``` C++

    // Good example
    void setRate(int rate) {
        this.rate = rate;
    }

    // Bad example
    void setRate  ( int rate ) {
        this.rate = rate;
    }

``` 

**2.7.** In loops. there must be a space after `;`.

``` C++

    // Good example
    for (i = 0; i < players.size(); i++) {
        for (int j = 0; j < players.size() - 1; j++) {
            if (player.get(j) > player.get(j + 1)) {
	        Player auxiliarPlayer = player.get(j);
                players.set(j, players.get(j+1));
		players.set(j+1, auxiliarPlayer);
	    }
	}
    }

    // Bad example
    for (i = 0;i < players.size();i++) {
        for (int j = 0; j < players.size() - 1; j++) {
            if (player.get(j) > player.get(j + 1)) {
	        Player auxiliarPlayer = player.get(j);
                players.set(j, players.get(j+1));
		players.set(j+1, auxiliarPlayer);
	    }
	}
    }
```
**2.8.** There must be a space after a method name, `for`, `if`, `else if` and `switch`.

``` C++

    // Good example
    bool getUserLoginStatus() {
       bool isUserLoggedIn = false;
       LoginUtility loginUtility.getIntance();

       if (loginUtility.hasUserLoggedIn()) {
           isUserLoggedIn = true;
       } else {
           isUserLoggedIn = false;
       }
        
       return isUserLoggedIn;
    }

    // Bad example
    bool getUserLoginStatus(){
       bool isUserLoggedIn = false;
       LoginUtility loginUtility.getInstance();

       if(loginUtility.hasUserLoggedIn()){
            isUserLoggedIn = true;
       } else{
            isUserLoggedIn = false;
       }
        
       return isUserLoggedIn;
    }

```


**[[Back to top|Style-Sheet]]**

-----
## 3. Commenting


### 3.1 General

**3.1.1.** Comments must have the same indentation as the code.

``` C++
    
    // Good example
    // Set the required name for class Game, replacing the default name.
    Game game = new Game("Mind Scape");

    // Bad example
    // Set the required name for class Game, replacing the default name.
        Game game = new Game("Mind Scape");

```

**3.1.2.** Comments must be written in English.

``` C++
    
    // Good example
    // Create an component and add it to game class.
    game.addComponent(Component one);


    // Bad example
    // Cria um componente e adiciona a classe jogo.
    game.addComponent(Component one);

```

**3.1.3.** Use `//` for single line comments and `/*` ... `*/` for multi-line comments. Besides that, comments **must end with a period** and **must always start with a capital letter**.

``` C++

    // Good example
    // File: Game.cpp
    // Purpose: Contains methods to game class' management.
    
    /* This is a very, very, very, very, very, { ... }, 
        long comment. 
    */

    // Bad example
    /**
    *  File: Game.cpp
    *  Purpose: Contains methods to game class' management
    */
```
 
### 3.2 Classes
**3.2.1.** There must be described the used approach, its limitations and application examples.

``` C++
    // Good example
    /** 
     * @brief A Hitbox class.
     * 
     * A more elaborate class description.
     * @warning Limitations: "", "".
     */
    class Game {

    }
  
    // Bad example
    class Game {

    }
    
```


**3.2.2.** Do not document implementation details on interface.

``` C++
    // Bad Example
    
    // TODO
    // It's missing everything.
    
```

### 3.3 Routines
**3.3.1.** Must be above the method and close to it. In the first line, there must be a brief of the code explaining what the method does and, in the line below, why it is there.

``` C++

    // Good example
    /**
     * @brief Resumo do código(o que esse método faz no contexto do jogo).  
     * 
     * Porque.
     *  
     * @param player ahgsdjahsd.
     * @param x ahsgdkasjd.
     * @return descrever o retorno (se a função for void descreva como "void") .
     */ 
    int moveX(Player player, int x); 

    // Bad example
    int moveX(Player player, int x); 

```


### 3.4 Variables
**3.4.1.** If a piece of the code is extremely complicated or there has been an error before, there must be a single-line comment, preceded by a space, clarifying the situation.
```C++
    // Good example
    int insertPos = 0;  /**< Integer. Position to insert element in sorted part of array. */

    // Bad example
    int insertPos = 0; 
````

### 3.5 Paragraphs
**3.5.1.** In case of a block of code, document, with single or double lined comment, its intention.
```C++
    // Good example
    
    // Swap the roots. 
    oldRoot = root[0];
    root[0] = root[1];
    root[1] = oldRoot;

    // Bad example.
    oldRoot = root[0];
    root[0] = root[1];
    root[1] = oldRoot;
```

### 3.6 Control Structures
**3.6.1.** There can be comments that clarify the decision condition and a brief of its results.
```C++
    // Good example
    if (*inputString != END_OF_STRING) {
    /* Read past comma and subsequent blanks to get to the next input field */
        inputString++;
    }
   

    // Bad example
    if (*inputString != END_OF_STRING) {
        inputString++;
    }
    
```

### 3.7 Individual Lines

**3.7.1.**  Comment individual lines.
```C++
    // Good example
    if (*inputString != END_OF_STRING) {
        inputString++; /* Increments size of string*/

        while ((*inputString == ' ') && (*inputString != END_OF_STRING)) {
            inputString++;
        }
    } 

   
    // Bad example
    if (*inputString != END_OF_STRING) {
        inputString++;

        while ((*inputString == ' ') && (*inputString != END_OF_STRING)) {
            inputString++;
        }
    } 
    
```
### 3.8 Files
**3.8.1.** Describe, in the beginning of a file, the license, purpose and the content of the file.

``` C++

    // Good example

    /*************************************
    @file game_object.hpp
    @brief Purpose: Contains the Game Object class declaration.

    GPL v3.0 License
    Copyright (c) 2017 Azo

    Notice: TheAzo, TheAzoTeam
    https://github.com/TecProg2018-2/Azo

    This file implements the main game object component its declaration and state.
    *************************************/

    // Bad example
    // VOID
    
```


**[[Back to top|Style-Sheet]]**

-----
## 4. Best Practices

### 4.1 Constants
- Use const instead of magical numbers or strings.

``` C++
    
    // Good example
    const double INVALID_LATITUDE = 91.0000;
    double latitude = INVALID_LATITUDE;

    // Bad example
    double latitude = 91.0000;
```

### 4.2 Init variables late
- Init variables as late as possible.

``` C++
    
    // Good example
    int lat;
    lat ++;
    
    // Bad example
    int lat;
    runX ++;
    runY ++;
    put_on_player(runX, runY);

    lat = 50;
    
```

### 4.3 Init variables
- All variables except objects must be initialized with 0.

``` C++
    
    // Good example
    int lat = 0;
    float lon = 0;
    
    // Bad example
    int lat;
    float lon;
    
```
### 4.4 Init Objects
- Objects must be initialized with.

- Smart Pointer: Don't need.
- Pointer: nullptr;
- Pure Object: NULL;

``` C++
    
    // Good example
    MyObject* ptr = nullptr; 
    MyObject my_object();
    my_object = NULL;


    // Bad example
    MyObject* ptr;
    MyObject my_object();

    
```
### 4.5 Method
- A method must do only one task.

``` C++
    
    // Good example
    string convertStudentToJson(Student student_to_save) {
        JSONStringer student_json = new JSONStringer();
        try {
            student_json.object()
               .key("id").value(student_to_save.getId())
               .key("name").value(student_to_save.getName())
               .key("institution").value(student_to_save.getInstitution())
               .key("rate").value(student_to_save.getRate())
               .key("group").value(student_to_save.getGroup())
               .key("class").value(student_to_save.getClass())
               .key("photoPath").value(student_to_save.getPhotoPath())
               .end_object();
        } catch (JSONException e) {
            e.printStackTrace();
        }
        return student_json.toString();
    }
```

**[[Back to top|Style-Sheet]]**

-----
## 5. Assertions

**5.1.** Use assertions to document and verify pre and post conditions.
```C++

// Good example
void copy_string_to_object(object* object, char* string) {
    assert(object != NULL);
    assert(object->my_string != NULL);
    assert(string != NULL);
    assert(object->string_lenght >= strlen(string);
    strcpy(object->my_string, string);

}

// Bad example
void copy_string_to_object(object* object, char* string) {
    strcpy(object->my_string, string);

}
```


**5.2.** Avoid including executable code in assertions.
```C++

// Good example
Player* spider
assert(spider != NULL);


// Bad example
assert(spider->jump() != NULL);
```

**[[Back to top|Style-Sheet]]**

## 6. Logging System

### 6.1 Info
- INFO macro prints a message in the screen using the std iostream

```C++
    // Good example
    INFO("message");

    // Bad example

```

### 6.2 Warn
- WARN macro prints a message in the screen using the std iostream

```C++
    // Good example
    WARN("message");

    // Bad example

```

### 6.3 Error
- ERROR macro raises and error and exit the program with faliure status

```C++
    // Good example
    ERROR("message");

    // Bad example

```

### 6.4 Debug
 - DEBUG macro prints a message in the screen using the std error output

```C++
    // Good example
    DEBUG("message");

    // Bad example

```

### 6.5 Assert
- ASSERT macro tests a condition and if it returns false, stops the program and prints a message.

```C++
    // Good example
    ASSERT("message");

    // Bad example

```

**[[Back to top|Style-Sheet]]**

