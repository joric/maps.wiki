This article is about map engines (Leaflet, etc.). For the game engines see [[Tools]].

### Leaflet

* https://github.com/Leaflet/Leaflet

Setting CRS in Leaflet:

```js
  let d = getMapSize(mapId); // map size in game units

  let m = {
    size: d,
    bounds: [[0,0], [d-1,d-1]],
    center: [d/2, d/2],
    flip_y: false,
  }

  let tileSize = 512; // this is essentially map size in tiles on zoom level 0
  let size = tileSize*tileSize; // default map width in pixels is tileSize squared

  // custom map weighted (scaled) dimensions (usually 0..1)
  let [sw,sh] = [m.size, m.size].map(e => e / size);
  let [sx,sy] = m.center.map(e => e / size);

  // calculate factor and offset for the custom map
  let factor = 1 / tileSize / sw;
  let dx = (.5 - sx / sw) * tileSize;
  let dy = (.5 - sy / sh) * tileSize;

  // correct bounds (still need to flip x and y for leaflet)
  let [w,h] = [m.size, m.size];
  let [x,y] = m.center;

  let [[left,top],[right,bottom]] = m.bounds;
  let bounds = [[top, left], [bottom, right]];
  let center = [(m.flip_y ? -1 : 1) * y, x];

  // crs.transformation represents an affine transformation:
  let crs = L.CRS.Simple;
  // a set of coefficients a, b, c, d for transforming a point of a form (x,y) into (a*x + b, c*y + d)
  crs.transformation = new L.Transformation(factor, dx, (m.flip_y ? -1 : 1) *  factor, dy); // Invert the y-axis
```

### Maptalks

* https://github.com/maptalks/maptalks.js

Setting CRS in Maptalks:

```js
  let w = h = 812900;

  let mapSize = {width: 65536, height: 65536};

  let mapWorldSize = w;
  let scale = mapWorldSize / mapSize.width;

  let mapWorldCenter = { X: w/2, Y: h/2, Z: 0.0 };

  let mapWorldUpperLeft = { X: 0, Y: 0, Z: 0.0 };
  let mapWorldLowerRight = { X: w, Y: h, Z: 0.0 };

  mapCenter = [mapWorldCenter.X, mapWorldCenter.Y];
  mapBounds = [mapWorldUpperLeft.X, mapWorldUpperLeft.Y, mapWorldLowerRight.X, mapWorldLowerRight.Y];

  let [left,top,right,bottom] = mapBounds;

  if (!settings.center) {
    [settings.zoom, settings.pitch, settings.bearing, settings.center] = [startZoom, startPitch, 0, mapCenter];
  }

  let maxZoom = 19;
  let tileSize = 512;

  map = new maptalks.Map('map', {
    spatialReference : {
      projection : 'identity',
      fullExtent : { top: top, left: left, bottom: bottom, right: right }, // mandatory to hide 404
      resolutions: Array.from({length: maxZoom + 1},(_,i) => w / tileSize / (1<<i)), // mandatory zoom levels
    },
 // ...
}
```