### Styles

You can choose from a the following button styles 

Info 
 - A "*" indicates that a button styled with this combination looks the same as another button style combination. 
 - The color of the "custom" style can be manipulated with the scss variable $mat-custom-color

![](https://github.com/appreciated/blob/blob/master/material/light-buttons.PNG)

### Creation
Create the Button as follows

#### Code Example Vaadin 8 only
````
Button button = new Button("Click Me!");
// Take the constants from below
button.addStyleNames(JAVA_CONSTANT1, JAVA_CONSTANT2); 
// Now you can add the Button to your View
````

#### Code Example Vaadin 7 & 8
````
Button button = new Button("Click Me!");
// Take the constants from below
button.addStyleName(JAVA_CONSTANT1 + " " + JAVA_CONSTANT2); // Make sure to add a " " in between every Constant
// Now you can add the Button to your View
````

### Raised buttons styles

|Description|Java Constant|Stylename|
|---|---|---|
|Default| - | - |
|Borderless|BUTTON_BORDERLESS|"borderless"
|Round|BUTTON_ROUND|"round"|
|Floating Action|BUTTON_FLOATING_ACTION|"floating-action"|
|Border|BUTTON_BORDER|"flat"+"border"|
|Round Border|BUTTON_ROUND + BUTTON_BORDER|"flat"+"round"+"border"|
|Custom|BUTTON_CUSTOM|"flat" + "custom"|

### Flat buttons styles

|Description|Java Constant|Stylename|
|---|---|---|
|Default|BUTTON_FLAT|"flat"|
|Round|BUTTON_FLAT + BUTTON_ROUND|"flat"+"round"|
|Floating Action|BUTTON_FLAT + BUTTON_FLOATING_ACTION|"flat"+"floating-action"|
|Border|BUTTON_FLAT + BUTTON_BORDER|"flat"+"border"|
|Round Border|BUTTON_FLAT + BUTTON_ROUND + BUTTON_BORDER|"flat"+"round"+"border"|
|Custom|BUTTON_FLAT + BUTTON_CUSTOM|"flat" + "custom"|
