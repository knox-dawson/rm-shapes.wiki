[Home](home) &#x21D2; [Experiments](Experiments) &#x21D2; [Experiments Drawj2d Fill](Experiments-Drawj2d-Fill)

<details>
<summary>Usage Tips ...</summary>

<p>

> * To use, upload the `.rmdoc` files to your [reMarkable](https://remarkable.com/) tablet.
> * Click the links to download the files.
> * Upload the `.rmdoc` files using the [reMarkable Web UI](https://support.remarkable.com/s/article/importing-and-exporting-files) (See "How to enable USB transfer on your reMarkable").

</details>

## Pens and Colors

```
    public static void main(String[] args) throws FileNotFoundException, IOException {
        FileOutputStream file = new FileOutputStream("testRemarkablePageColour.rm");
        ReMarkablePage page = new ReMarkablePage(file);

        rmLine line;

        float yPix = 100;
        for (int c = 0; c <= 13; c++) { // show the available colours
            line = page.addLine();
            line.brush_type = rmPen.FINELINER_2;  // good
            //line.brush_type = rmPen.PAINT_BRUSH_1;  // good
            //line.brush_type = rmPen.MECHANICAL_PENCIL_1;  // good
            //line.brush_type = rmPen.PENCIL_2;  // good
            //line.brush_type = rmPen.BALLPOINT_PEN_2;  // can't tell from fineliner
            //line.brush_type = rmPen.MARKER_2;  // good
            //line.brush_type = rmPen.HIGHLIGHTER_2;  // good
            //line.brush_type = rmPen.SHADER;
            line.color = c;
            (line.addPoint( 200, yPix)).width = 50f;
            (line.addPoint( 300, yPix)).width = 50f;
            yPix += 80;
        }

        page.export();
        file.close();
    }
```

<details>
<summary>Download</summary>

* [Ballpoint-Pen.rmdoc](https://github.com/knox-dawson/rm-shapes/raw/refs/heads/main/rmdoc/Ballpoint-Pen.rmdoc)
* [Fineliner.rmdoc](https://github.com/knox-dawson/rm-shapes/raw/refs/heads/main/rmdoc/Fineliner.rmdoc)
* [Highlighter.rmdoc](https://github.com/knox-dawson/rm-shapes/raw/refs/heads/main/rmdoc/Highlighter.rmdoc)
* [Pencil.rmdoc](https://github.com/knox-dawson/rm-shapes/raw/refs/heads/main/rmdoc/Pencil.rmdoc)
* [Mechanical-Pencil.rmdoc](https://github.com/knox-dawson/rm-shapes/raw/refs/heads/main/rmdoc/Mechanical-Pencil.rmdoc)
* [Marker.rmdoc](https://github.com/knox-dawson/rm-shapes/raw/refs/heads/main/rmdoc/Marker.rmdoc)
* [Shader.rmdoc](https://github.com/knox-dawson/rm-shapes/raw/refs/heads/main/rmdoc/Shader.rmdoc)
* [Paintbrush.rmdoc](https://github.com/knox-dawson/rm-shapes/raw/refs/heads/main/rmdoc/Paintbrush.rmdoc)

</details>

[![Ballpoint Pen](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/Ballpoint-Pen.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/Ballpoint-Pen.png)
[![Fineliner](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/Fineliner.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/Fineliner.png)
[![Highlighter](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/Highlighter.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/Highlighter.png)
[![Pencil](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/Pencil.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/Pencil.png)
[![Mechanical Pencil](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/Mechanical-Pencil.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/Mechanical-Pencil.png)
[![Marker](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/Marker.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/Marker.png)
[![Shader](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/Shader.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/Shader.png)
[![Paintbrush](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/Paintbrush.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/Paintbrush.png)

## Backgrounds

```
   public static void main(String[] args) throws FileNotFoundException, IOException {
        FileOutputStream file = new FileOutputStream("testRemarkablePageColour.rm");
        ReMarkablePage page = new ReMarkablePage(file);

        rmLine line;

        line = page.addLine();
        line.brush_type = rmPen.HIGHLIGHTER_2;
        line.color = 1;
        (line.addPoint( 700, 10)).width = 1597f;
        (line.addPoint( 700, 2150)).width = 1597f;

        page.export();
        file.close();
    }
```

<details>
<summary>Download</summary>

* [rmpro-background-gray.rmdoc](https://github.com/knox-dawson/rm-shapes/raw/refs/heads/main/rmdoc/rmpro-background-gray.rmdoc)

</details>

[![RMPro Background Gray](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/thumb/rmpro-background-gray.png)](https://raw.githubusercontent.com/knox-dawson/rm-shapes/refs/heads/main/png/rmpro-background-gray.png)

