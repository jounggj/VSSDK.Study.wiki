# S01FirstMenuCommand

* S01FirstMenuCommandPackage.vsct
  * `<Commands>` tag
    * `<Groups>`, `<Group>`: define a group in which new commands are related to.
      * `<Parent>`: IDM_VS_MENU_TOOLS specifies Visual Studio main menu's Tools menu
    * `<Buttons>`, `<Button>`: define button menu item(s)
      * `<Parent>`: specifies a menu group defined above, so that this button is related to.
      * `<Strings>`, `<ButtonText>`: menu items' string value

* S01FirstMenuCommandPackage.cs
  * 