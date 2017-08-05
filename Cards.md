To create cards you can use any Vaadin Layout and one of the listed styles add the bottom. Make sure it has enough padding to present the shadow of the elevation. 

Adding the style "ripple" will result in having the typical material "dripping" effect when clicking on the card.

![](https://github.com/appreciated/blob/blob/master/material/cards.PNG?raw=true)

### Creating a Card

````
HorizontalLayout layout = new HorizontalLayout();
layout.addStyleName(MaterialTheme.CARD_1);
layout.addComponent(new Label("I contain text"));
````