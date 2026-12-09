# Window snapping in LXQt (with mac Keyboard)

- `2026-12-09 04:56`

## WARNING: Use at own risk. If the following code is not used carefully, your LXQt desktop environment may break.

- **I wasn't careful at first with making sure to NOT edit the original rc.xml file on my Lubuntu computer, couldn't just download a new one because I wasn't connected to the net and just ended up reinstalling Lubuntu Linux.**

- `cp ~/.config/openbox/rc.xml ~/.config/openbox/lxqt-rc.xml`


- `nano ~/.config/openbox/lxqt-rc.xml`

```
<!-- Snap Left: Cmd + Left Arrow -->
<keybind key="W-Left">
  <action name="Unmaximize"/>
  <action name="MoveResizeTo">
    <x>0</x>
    <y>0</y>
    <width>50%</width>
    <height>100%</height>
  </action>
</keybind>

<!-- Snap Right: Cmd + Right Arrow -->
<keybind key="W-Right">
  <action name="Unmaximize"/>
  <action name="MoveResizeTo">
    <x>50%</x>
    <y>0</y>
    <width>50%</width>
    <height>100%</height>
  </action>
</keybind>
```

- `openbox --reconfigure`

--- 
*Code "borrowed" from Google Gemini AI.*
