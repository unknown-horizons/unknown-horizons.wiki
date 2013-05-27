
Headline Magic
-------------
Some examples of what is possible:
```xml
<TabContainer headline="{instance.name}">
<TabContainer headline="{instance.owner.name}">
<TabContainer headline="{helptext}"> <!-- Use helptext of this tab's button -->
<TabContainer headline="{tab_headline}"> <!-- Define custom property in the tab (see below)! -->
```
The code behind the templating is rather simple:
```py
attrgetter(template[1:-1])(self.current_tab)
```
There is no error checking, so double-check those templates!

To define custom variables used as headlines, use code similar to this:
```py
@property
def tab_headline(self):
	return _('Build {building}').format(building=building)
# Use: <TabContainer headline="{tab_headline}">
```