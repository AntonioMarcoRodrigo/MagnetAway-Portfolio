# Fitting a portrait board into Unity's safe area

Magnet Away! uses an orthographic camera for its 3D puzzle board. The layout reserves room for the HUD and controls inside the device safe area, then fits the board into the remaining space. The same calculation works on narrow phones and wider tablets.

## Selected implementation

These two methods are excerpts from the layout code. They use UnityEngine types and can be placed in a static C# class. The caller supplies positive screen dimensions and aspect ratio, valid bounds and margins that leave a positive viewport area.

```csharp
public static Rect AvailableArea(Vector2Int screen, Rect safe, float margin, float top, float bottom)
{
    var full = new Rect(Vector2.zero, screen);
    if (safe.width <= 0 || safe.height <= 0)
        safe = full;

    return Rect.MinMaxRect(
        (safe.xMin + safe.width * margin) / screen.x,
        (safe.yMin + safe.height * bottom) / screen.y,
        (safe.xMax - safe.width * margin) / screen.x,
        (safe.yMax - safe.height * top) / screen.y);
}

public static (float Size, Vector2 Center) Fit(Rect bounds, Rect available, float aspect)
{
    float height = Mathf.Max(bounds.height / available.height,
        bounds.width / (available.width * aspect));
    var viewport = new Vector2(height * aspect, height);
    var center = bounds.center - Vector2.Scale(available.center - Vector2.one * 0.5f, viewport);
    return (height * 0.5f, center);
}
```

`AvailableArea` converts the safe area from screen pixels to normalized viewport coordinates. `Fit` picks the larger of the width and height requirements and offsets the camera in its right/up plane so the board lands at the center of the available area. Unity's orthographic size is half the camera's visible height.

### Worked example

With a 100 × 200 screen, a full-screen safe area, 10% side margins, 10% reserved at the top and 20% at the bottom, the available viewport runs from (0.1, 0.2) to (0.9, 0.9). A centered 4 × 4 board at aspect ratio 0.5 needs an orthographic size of 5. The camera center shifts vertically to −0.5, placing the board center at viewport Y = 0.55.
