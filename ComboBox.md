

### Styles

You can choose from a the following ComboBox styles 

![](https://github.com/appreciated/blob/blob/master/material/combobox.PNG)

### Creation
Create the ComboBox as follows

#### Code Example Vaadin 8 only
````
ComboBox<String> combobox = new ComboBox<>("Click Me!");
// Take one of the constants from below
combobox.addStyleNames(JAVA_CONSTANT1, JAVA_CONSTANT2); 
// Now you can add the Button to your View
````

#### Code Example Vaadin 7 & 8
````
ComboBox<String> combobox = new ComboBox<>("Click Me!");
// Take one of the constants from below
combobox.addStyleNames(JAVA_CONSTANT1, JAVA_CONSTANT2); 
// Now you can add the Button to your View
````

### ComboBox styles

|Description|Java Constant|Stylename|
|---|---|---|
|Default| - | - |
|Borderless|BUTTON_BORDERLESS|"borderless"
|Round|BUTTON_ROUND|"round"|
|Floating Action|BUTTON_FLOATING_ACTION|"floating-action"|
|Border|BUTTON_BORDER|"flat"+"border"|
|Round Border|BUTTON_ROUND + BUTTON_BORDER|"flat"+"round"+"border"|
|Custom|BUTTON_CUSTOM|"flat" + "custom"|