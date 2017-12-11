### Is it possible to have multiple themes f.e. "dark" and "light" and switch between them at runtime?

Yes it is! You can use a Vaadin feature to do this. To make it possible I recommend doing it the following way.

1. (recommend but optional) To prevent code duplication you should first split your existing theme (f.e. "light") into two themes (one f.e. "basetheme" where you can add your customization which are needed in both themes and one theme "light" where you can add the customization for the light theme only and include the "basetheme").

2. Duplicate the "light" theme and name it f.e. "dark" and apply your customizations for the dark theme.

3. Compile your themes

4. Change the theme via `UI::setTheme("dark")` or `UI::setTheme("light")` at runtime.

### Is it possible to remove component specific stylings? 
Yes it is but this will cause some extra code and might not work in some special scenarios. To try it out add this code to your theme:

<details>
<summary>Code</summary>

```
@import "../material/variables.scss";
@import "../valo/valo.scss";

$v-included-components: remove($v-included-components, button);
$v-included-components: remove($v-included-components, panel);

@import "../material/functions.scss";
@import "../material/materialize/globals.scss";
@import "../material/components/v-window.scss";
@import "../material/components/v-panel.scss";
@import "../material/ripple/ripple.scss";
@import "../material/components/v-button.scss";
@import "../material/components/v-textfield.scss";
@import "../material/components/v-filterselect.scss";
@import "../material/components/v-progressbar.scss";
@import "../material/components/v-accordion.scss";
@import "../material/components/v-menubar.scss";
@import "../material/components/v-datefield.scss";
@import "../material/components/v-label.scss";
@import "../material/components/v-textarea.scss";
@import "../material/components/v-csslayout.scss";
@import "../material/components/v-table.scss";
@import "../material/components/v-grid.scss";
@import "../material/components/v-select-twincol.scss";
@import "../material/components/v-checkbox.scss";
@import "../material/components/v-radiobutton.scss";
@import "../material/components/v-splitpanel.scss";
@import "../material/components/v-tabsheet.scss";
@import "../material/components/v-window.scss";
@import "../material/components/v-loading.scss";
@import "../material/components/v-notification.scss";
@import "../material/components/v-upload.scss";
@import "../material/components/v-tooltip.scss";
@import "../material/components/v-colorpicker.scss";
@import "../material/components/v-menu.scss";
@import "../material/components/v-app-loading.scss";
@import "../material/scrollbar.scss";

@import "../material/cards.scss";
@mixin mytheme {
  @include valo;
  @include functions;
  @include globals;
  @include cards;
  @include ripple;
  @include v-button;
  @include v-textfield;
  @include v-filterselect;
  @include v-progressbar;
  @include v-accordion;
  @include v-menubar;
  @include v-datefield;
  @include v-label;
  @include v-textarea;
  @include v-table;
  @include v-grid;
  @include v-select-twincol;
  @include v-checkbox;
  @include v-radiobutton;
  @include v-splitpanel;
  @include v-tabsheet;
  @include v-window;
  @include v-csslayout;
  @include v-loading;
  @include v-notification;
  @include v-upload;
  @include v-tooltip;
  @include v-colorpicker;
  @include v-menu;
  @include v-app-loading;

  @include valo-panel($include-additional-styles: true);
}
```
</details>  
<br>

and remove the `@import` and `@include` of the component(s) you want to style yourself. 