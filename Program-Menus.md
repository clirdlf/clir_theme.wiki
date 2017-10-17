
Custom menus have been created for each program in the WordPress interface (**Appearance > Menus**). Select the menu you want to edit and then find the page you want to add and click on the Add to Menu button. Reorder as needed.

These menus are then added to the page with the [listmenu menu="Full Menu Name" container_id="program_menu"] shortcode. For example, the Postdoctoral Fellows would use this menu:

```
[listmenu menu="Mellon Fellows" container_id="program_menu"]
```

This gives content owners the ability to not only include links to the page, but links to external resources (e.g. wiki.diglib.org, etc).