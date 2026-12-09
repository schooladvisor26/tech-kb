# Window snapping in LXQt (with mac Keyboard)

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