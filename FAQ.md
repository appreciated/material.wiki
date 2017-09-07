### Is it possible to change the theme f.e. from dark to light on runtime?

Yes it is! You can use a feature of Vaadin to do this.

1. Create two custom themes with different names (by default there is always a theme folder called "mytheme", simply duplicate it with the name f.e. "mytheme2") and change the variable values.

2. You should then be able to change the theme via UI::setTheme("mytheme2") in runtime.