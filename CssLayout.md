

### Styles

You can choose from the following v-component-group styles (additionally to the default valo one)

![](https://github.com/appreciated/blob/blob/master/material/v-component-group.PNG)

### Creation
Create the Label as follows

#### Code Example Vaadin 8
````
CssLayout group = new CssLayout();
// Take one of the constants from below
group.addStyleName(JAVA_CONSTANT1);
// Then add your components to the component group
group.addComponents(...);
````

#### Code Example Vaadin 7 and 8
````
CssLayout group = new CssLayout();
// Take one of the constants from below
group.addStyleName(JAVA_CONSTANT1);
// Then add your components to the component group
group.addComponent(...);
group.addComponent(...);
group.addComponent(...);
````

### Label styles

|Description|Java Constant|Stylename|
|---|---|---|
|Default|LAYOUT_COMPONENT_GROUP|"v-component-group"|
|Default|LAYOUT_COMPONENT_GROUP_FLAT|"v-component-group flat"|
|Default|LAYOUT_COMPONENT_GROUP_MATERIAL|"v-component-group material"|