# Sangsad Bhaban in OpenGL

A 2D drawing of the National Parliament House of Bangladesh (Jatiya Sangsad Bhaban, designed by Louis Kahn), made with C++, OpenGL and GLUT. It was my Graphics Lab project at MIST in 2021. Clouds and birds drift across the sky, and the D and N keys switch between a day scene and a night scene.

It is a small, readable example for anyone learning 2D drawing with classic OpenGL: polygons, lines, triangle fans, per vertex colours and a GLUT timer.

Project page: https://rafsunsheikh.github.io/openGL_project/

## Screenshots

Day scene:

![Day scene: the parliament building in flat brown shapes with black triangle openings, a Bangladesh flag, red brick steps, green grass, clouds and birds on a light blue sky](Parliament_Bhaban/screenshots/parliament_day.png)

Night scene:

![Night scene: black sky with stars and a crescent moon, grey clouds, and the building lit orange from below](Parliament_Bhaban/screenshots/parliament_night.png)

These are the original screenshots from 2021, taken on Ubuntu.

## How to run

You need a C++ compiler and GLUT.

- macOS: OpenGL and GLUT come with the system (install the Xcode command line tools if you have no compiler).
- Ubuntu or Debian: `sudo apt install build-essential freeglut3-dev`

Then:

```sh
git clone https://github.com/rafsunsheikh/openGL_project
cd openGL_project/Parliament_Bhaban
make run
```

You can also open `Parliament_Bhaban/Parliament_Bhaban.cbp` in Code::Blocks, which is how the project was first built (on Ubuntu, with freeglut). On Windows you may need to adjust the include and library settings for your GLUT install.

Keys:

- `d`: day
- `n`: night (the moon and stars appear, the birds are hidden, the building glows orange)

## How it works

Everything is in `Parliament_Bhaban/main.cpp`. Each part of the scene is one function (`fullsky`, `grass`, `stairs`, `mainbuilding`, `flags`, `moon`, `stars`, `sky1`, `sky2`, `bird`), and `display()` draws them back to front. A GLUT timer moves the clouds and birds a little every 100 ms and wraps them back to the left edge. The keyboard handler changes the colour variables and redraws.

## Limits

- A fixed 2D scene for an 840 by 640 window. Resizing the window stretches it.
- Only the lowercase `d` and `n` keys work.
- `fullsky()` uses `skyCol1, skyCol3, skyCol3` instead of `skyCol1, skyCol2, skyCol3`, so the day sky is light cyan instead of the blue the values suggest. It is left as it was, so the scene matches the original screenshots.

## Credits

- The building: Jatiya Sangsad Bhaban in Dhaka, designed by Louis Kahn ([Wikipedia](https://en.wikipedia.org/wiki/Jatiya_Sangsad_Bhaban)).
- The project page uses a photograph by Tanvir Rahat ([Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Front_View_of_Jatiya_Sangsad_Bhaban_from_South_Plaza.jpg), CC BY-SA 4.0) and the Jost typeface (SIL Open Font Licence).

## Licence

Copyright © 2021, [Rafsun Sheikh](https://github.com/rafsunsheikh).
Released under the [Apache 2.0 License](LICENSE).
