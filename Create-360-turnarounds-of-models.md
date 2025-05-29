Here's instructions on how I create 360 turnarounds of pony models like this
![Crystal Derpy](https://github.com/user-attachments/assets/72581038-55d1-4235-b922-1acac29d3c82)

These instructions will assume you have already installed the extension, and you are already a little familiar with the terminal a bit. You will also need [ffmpeg](https://ffmpeg.org/).

1. Open blender and delete the default cube and sun.
2. Import the model you want. You can find model filenames in `gameobjectdata.xml`. You can import by dragging and dropping the `.rk` file into blender, or through the **File > Import > Import RK File** option.
3. For the shader method, choose "Unlit"

    ![image](https://github.com/user-attachments/assets/dc78bee4-4fd4-4c62-a0d7-1db6780a1cc2)

    You can then change the viewport shading (in the top right corner) to one of the last two options to view the textures

    ![image](https://github.com/user-attachments/assets/dd0158ce-b4f1-4988-892a-b78e623ae5d1)

4. Make sure the pony object is selected. It should be selected by default after importing the model.

    ![image](https://github.com/user-attachments/assets/06ab6b84-bef2-4465-bc09-b1f2d0a2b9a1)

5. In the **Object** menu, set the XYZ scale to 0.1

    ![image](https://github.com/user-attachments/assets/8ac35282-750e-4e60-b5e5-6fcc1d1b6c49)

6. Paste this into the Z rotation input
    ```
    #frame * (-radians(360) / 100)
    ```
    This will make the pony spin (press space to start and stop the animation)

    Note that after you enter this in, the `#` will disappear when you click into it again. This means that if you're going to paste it in again, remove the `#` at the beginning, otherwise it will not do anything.

7. In the **Scene Collection**, expand the pony object and click on the eye and camera on the objects named "eyes_frown", "eyes_happy", and "eyes_shut" (unless you want to render with a different eye expression). Tip: the eye makes the mesh visible in the workspace, but the camera makes it visible in the render.

    ![image](https://github.com/user-attachments/assets/97f9f04d-3152-4b78-9d22-41ce22476c26)

    If you're using a model that has multiple outfits, you may have to do this for all the other outfit objects as well.

8. Go to the **Output** tab and change the resolution to 720x540

    ![image](https://github.com/user-attachments/assets/0486154f-4623-456f-bb53-f3ac80db0ce5)

9. In the **Frame Rate** dropdown, select **Custom** and then set the new **FPS** option to 10

     ![image](https://github.com/user-attachments/assets/78b9f086-e624-4d6a-a88f-d81f6526b764)

10. Set the end frame to 100 in the **Frame Range** section

    ![image](https://github.com/user-attachments/assets/c5af7a82-24b7-498a-81aa-095ee1919a25)

11. In the **Output** section, choose an output folder, and also set the filename to "###.png"

    ![image](https://github.com/user-attachments/assets/acd1aae8-dba5-44d0-8852-80d56a03ba63)

12. Go to the **Renderer** tab and make sure the **Render Engine** is set to EEVEE

    ![image](https://github.com/user-attachments/assets/865a5bad-e090-4a63-878c-8ec72623d0f8)

13. In the **Film** section, make sure to enable the **Transparent** option

    ![image](https://github.com/user-attachments/assets/b8c767af-f973-441b-a545-1689a625f6f7)

14. In the **Color Management** section, set the **View Transform** to **Standard**

    ![image](https://github.com/user-attachments/assets/c19b22e6-b9fd-4b87-97c8-8cd75bdc1356)

15. Now to set up the camera placement. Press Numpad 0 to view the camera. You can also enter this view by selecting **View > Cameras > Active Camera**

    ![image](https://github.com/user-attachments/assets/8e14b956-0a59-4bf4-811c-087fe8e7ed0e)
    ![image](https://github.com/user-attachments/assets/f6c4b4b5-9e02-45ed-b4e6-a8ff0ab518a3)

16. Click on the camera view outline to select it, then go into the **Object** tab to reposition it.
17. Set the camera rotation to (90, 0, 0)

    ![image](https://github.com/user-attachments/assets/2b864849-9f65-4a5c-be00-6712ac37898f)

18. Set the X location to 0, and set the Y and Z locations to something similar to this

    ![image](https://github.com/user-attachments/assets/811e8cc3-8bff-411d-9bd1-a99e6d6746c9)

19. Adjust the Y and Z values to make the model fit in the frame. the Y value has to be negative, and the Z value has to be positive. The Y value changes the zoom, and the Z value changes the vertical position. Tip: you can click and drag left or right to easily change the values.

   ![image](https://github.com/user-attachments/assets/d902c47b-b0dc-4d25-94e6-f6b6a6177785)

20. Press **Ctrl+F12** or **Render > Render Animation** to render the animation. You will see a new window pop up with the render result

    ![image](https://github.com/user-attachments/assets/ee39ae73-ddd5-4e48-89a7-d77d3998b501)

   We're now done with blender. You can save the blender file so you can come back to it to render more models without having to configure every setting every single time.

21. Open a terminal in the folder you saved the files to, and run the command(s) to generate the animated image in whatever format you want. You have two options for animated images, gif and webp. Webp supports variable transparency, whereas gif only supports transparent or not (no in-between). Webp is also higher quality with the same file size (so it's better).

  - webp
    ```
    ffmpeg -y -r 10 -i %03d.png -vcodec libwebp_anim -loop 0 -q:v 100 -preset picture "Pony.webp"
    ```
  - gif
    ```
    ffmpeg -y -i %03d.png -vf palettegen=reserve_transparent=1 palette.png
    ffmpeg -y -framerate 10 -i %03d.png -i palette.png -lavfi paletteuse=alpha_threshold=128 -gifflags -offsetting "Pony.gif"
    ```
22. Now you have your beautiful spinning pony model that you can share with other people.

## Other information

Here's some more information on how this works and some more customization you can do.

The text you enter to make the pony spin is a python expression that does a calculation every frame. Here's the same thing again but with some values replaced to explain what they are.

```
#frame * (-radians(360) / frame_count) - radians(start_direction)
```

You can change this to customize things even more.

Note that after you enter this in, the `#` will disappear when you click into it again. This means that if you're going to paste it in again, remove the `#` at the beginning, otherwise it will not do anything.

