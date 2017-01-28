- We need to remove `Invalidate` and make sure that rendering subsystem doesn't break if there is nowhere to render yet
- Move `CreatePopup` to `TopLevel` (android want a parent view for said popup)
- Remove global variables like keyboard and mouse devices, input manager, etc. They should be tied to particular toplevel group (group may contain 0, 1 or more toplevels).
- Make toplevel somewhat like that:

![toplevels](https://i.imgur.com/ToexCzo.png)