### Is it possible to change the theme f.e. from dark to light on runtime?

Yes it is! You can use a feature of Vaadin to do this. I recommend doing it the following way.


1. (Optional) To prevent code duplication you should first split your existing theme ("light") into two themes (one "basetheme" where you can add your customization which are need in both themes and one theme "light" where you can set the customization for the light theme only and include the "basetheme").

2. Then duplicate the "light" theme and name it "dark" and apply your customizations for the dark theme.

3. Compile your themes

4. You should then be able to change the theme via `UI::setTheme("dark")` or `UI::setTheme("light")` on runtime.
