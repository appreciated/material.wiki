
![](https://github.com/appreciated/blob/blob/master/material/cards.PNG?raw=true)

Creating a Card with a Label



````
HorizontalLayout layout = new HorizontalLayout();
layout.addStyleName(MaterialTheme.CARD_1);
Label label = new Label("test");
label.setHeight(30, Unit.PIXELS);
label.setWidth(100, Unit.PIXELS);
layout.addComponent(label);
````