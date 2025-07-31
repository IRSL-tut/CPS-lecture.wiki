# Robot Assembler

## Screen Configuration and Basic Operation

### Screen Configuration
![画面構成](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/screen_structure.png)

- __ToolBar(ツールバー)__
Located buttons, etc. to perform operations

- __ItemTree(アイテムツリー)__
Displays a list of placed items in 3D view

- __AssemblerTree(アセンブラツリー)__
Tree view of the configuration of the selected robot in the item tree 
(can select for connection, parts, links, actuators)

- __PartsPanel(パーツパネル)__
Select parts to be used

- __InformationPanel(情報パネル)__
Displays information on the selected part

- __3DView(3Dビュー)__
Provides a 3D view of the robot in construction

### Basic Operation of 3DView
- __Rotation of viewpoint__ Mouse dragging with left-button
- __Translation of viewpoint__ Mouse wheel (middle button) drag OR spacebar + mouse move
- __Zoom__ Mouse wheel scroll OR Control + Mouse dragging with middle button (up/down)

## Building a robot
By selecting and placing desired parts and determining connections, a configuration of a robot can be created

Here is an example of attaching a frame to a servo motor

![Robot configuration with 3 parts](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/model_example.png "Robot configuration with 3 parts")

### Placing Parts

Press the button for each part in the list on the right (__PartsPanel__) to make the part appear in the __3DView__.

Let's place "Dynamixel XL-430" in "Servo Parts" tab

![Selecting Parts1](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/select_parts1.png)

Then, let's place "Hinge Short (Plug)" in "Servo Parts" tab

![Selecting Parts2](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/select_parts2.png)

### Moving parts

- __Translation of Parts__ Moving the mouse cursor while holding down the ALT key translates the part the mouse cursor is pointing at
- __Rotation of Parts__ Moving the mouse cursor while holding down the ALT and Shift keys will rotate the part the mouse cursor is pointing at.
- __Set coordinates of Parts__ Entering initial_coords in the __InformationPanel__ (translation and rotation)

### Attach parts

Connecting parts together is called “Attach”. When attached, they become one robot and move simultaneously.

On the other hand, "Align" is simply to align the parts in a position where they can be connected, but they are not attached.

Purple axis indicate a connecting points where possible connections to other parts.

![Purple axis on parts(connecting point)](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/connnecting_point.png)

Select the connecting point on the servo motor horn by left-clicking on it.

The selected connecting point will be red, and the corresponding possible connecting point will be shown in light blue.

![Attaching parts1](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_parts1.png)

Left-click on the light-blue axis, and both will turn green. It indicates that they are ready to be attached.

The light green color is the connecting point clicked the first time, and the dark green color is the connecting point clicked the second time.

![Attaching parts2](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_parts2.png)

Click on the arrow (Align button) in the __ToolBar__ to 
see the actual orientation that can be fixed.

![Align parts1](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/change_align1.png)

Multiple clicks the arrow will change the direction of fixation.

*Note*
In this condition, the part is not yet attached. (Not fixed).

![Align parts2](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/change_align2.png)

After confirming that the attaching orientation is OK,
 click the “Attach” button to fix the part in place.

![Attach button](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_button.png)

Attaching replaces two parts(robots) into a new robot

![Attach parts3](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_parts3.png)


### Decide the order of attachments

When two parts are attached, one becomes the parent part and the other the child part.

The position and orientation of the parent part will not change after attachment, while the position and orientation of the child part will change to align with the parent.

The parent and child parts change depending on the settings.

![Attach Ordered off](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_orderd1.png)
![Attach Ordered on](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/attach_orderd2.png)

### Remove attached parts

Parts can be removed after attachment by right-clicking on the part and selecting "Detach Parts".

![Detach parts](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/detach_parts.png)

### Delete parts

You can delete a placed part by right-clicking on it and selecting "Delete Robot".

OR, you can delete an item by selecting it on the __ItemTree__ and pressing the delete key

![Delete parts](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/delete_parts.png)

### Change link names and colors of parts

Select the robot from the __ItemTree__, select ``Link`` in the __AssemblerTree__,
and select the part whose name or color you want to change.

Change the name and color values in the __InformationPanel__. Colors must be entered in the order ````[red, green, blue]`` and the value must be between 0 and 1.

![Edit parameters](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/edit_params1.png)

### Change angle of actuators

Select the robot from the __ItemTree__, select ``Actuator`` in the __AssemblerTree__,
and select the actuator where you want to change the angle.

Enter a value in radians in the ``current-angle`` in the __InformationPanel__ and press Enter to change the angle.

![Edit parameters](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/edit_params2.png)

### Save the configured robot

A configured robot with this plug-in are managed in a file with a “.roboasm” extension.

Click the “Save History” icon on the __ToolBar__ to save the model.

Or By right-clicking on the robot and selecting "Save History".

The file should be saved in the “userdir” folder in the root directory.

![Save model](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/save_model.png)

### Load a saved configuration

To load a saved history (of configuration), click the “Load History” icon on the __ToolBar__ .

![Load model](https://github.com/IRSL-tut/CPS-lecture/blob/main/docs/images/assembler/load_model.png)