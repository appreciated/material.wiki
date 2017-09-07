### Is it possible to have multiple themes f.e. "dark" and "light" and switch between them at runtime?

Yes it is! You can use a Vaadin feature to do this. To make it possible I recommend doing it the following way.

1. (recommend but optional) To prevent code duplication you should first split your existing theme (f.e. "light") into two themes (one f.e. "basetheme" where you can add your customization which are needed in both themes and one theme "light" where you can add the customization for the light theme only and include the "basetheme").

2. Duplicate the "light" theme and name it f.e. "dark" and apply your customizations for the dark theme.

3. Compile your themes

4. Change the theme via `UI::setTheme("dark")` or `UI::setTheme("light")` at runtime.
