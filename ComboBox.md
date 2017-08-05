

### Styles

You can choose from the following ComboBox styles 

![](https://github.com/appreciated/blob/blob/master/material/combobox.PNG)

### Creation
Create the ComboBox as follows

#### Code Example Vaadin 8 only
````
ComboBox<String> combobox = new ComboBox<>();
// Take one of the constants from below
combobox.addStyleNames(JAVA_CONSTANT1, JAVA_CONSTANT2); 
// Now you can add the Button to your View
````

#### Code Example Vaadin 7
````
ComboBox combo = new ComboBox();
// Take one of the constants from below
combobox.addStyleNames(JAVA_CONSTANT1, JAVA_CONSTANT2); 
// Now you can add the Button to your View
````

### ComboBox styles

|Description|Java Constant|Stylename|
|---|---|---|
|Default| - | - |
|Borderless|COMBOBOX_BORDERLESS|"borderless"
|Custom Colored|COMBOBOX_CUSTOM |"custom"|
|Floating / Elevated|COMBOBOX_FLOATING |"floating"|