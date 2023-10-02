# Overview
## Linear and Exponential Functions

`AutoEase` is a [Pseudo Effect](https://aescripts.com/learn/how-to-create-after-effects-pseudo-effects/) which extends the functionality of After Effect's _keyframe-less_ [interpolation methods](https://ae-expressions.docsforadobe.dev/interpolation.html?)

<img alt="AutoEase" src="https://github.com/billybuehl792/Expand-After-Effects-Presets/assets/44345479/a751ed32-4bde-423b-8bd3-bb1cb603612e">

<img alt="AutoEaseTimeline" src="https://github.com/billybuehl792/Expand-After-Effects-Presets/assets/44345479/a3dfbbd3-1d0a-4a57-b24d-baacfec2853c">


### `Progress On`
`Progress On` interpolates from `0` to `100` as `time` progresses from the layer's `inPoint + Offset Time On` to `inPoint + Offset Time On + Duration On`
```
function ease(t, t0, t1, p0, p1, easing="inout", n=4) {
  x = clamp((t - t0) / (t1 - t0), 0, 1);
  if (easing == "out") {
    return p0 + (p1 - p0) * (x**n);
  } else if (easing == "in") {
    return p0 + (p1 - p0) * (1 - (1 - x)**n);
  } else {
    if (x < .5) {
      return p0 + (p1 - p0) * (x * 2)**n / 2;
    } else {
      return p1 - (p1 - p0) * ((1 - x) * 2)**n / 2;
    }
  }
}

eff = thisProperty.propertyGroup(1);
dur = eff("Duration On");
offsetDur = eff("Offset Time On");
easingOn = ["inout", "in", "out"][eff("Easing On")-1];
	
eff("Animate On") == 0 ? 100 : ease(time, inPoint+offsetDur, inPoint+offsetDur+dur, 0, 100, easingOn, eff("Ease On"));
```

### `Progress Off`
`Progress Off` interpolates from `100` to `0` as `time` progresses from the layer's `outPoint - Offset Time Off - Duration Off` to `outPoint - Offset Time Off`
```
function ease(t, t0, t1, p0, p1, easing="inout", n=4) {
  x = clamp((t - t0) / (t1 - t0), 0, 1);
  if (easing == "out") {
    return p0 + (p1 - p0) * (x**n);
  } else if (easing == "in") {
    return p0 + (p1 - p0) * (1 - (1 - x)**n);
  } else {
    if (x < .5) {
      return p0 + (p1 - p0) * (x * 2)**n / 2;
    } else {
      return p1 - (p1 - p0) * ((1 - x) * 2)**n / 2;
    }
  }
}

eff = thisProperty.propertyGroup(1);
dur = eff("Duration Off");
offsetDur = eff("Offset Time Off");
easingOff = ["inout", "in", "out"][eff("Easing Off")-1];
	
eff("Animate Off") == 0 ? 100 : ease(time, outPoint-offsetDur-dur, outPoint-offsetDur, 100, 0, easingOff, eff("Ease Off"));
```

### `Progress`
`Progress` is a product of `Progress On` and `Progress Off`
```
eff = thisProperty.propertyGroup(1);
(eff("Progress On")/100) * (eff("Progress Off")/100) * 100;
```

### `RectTime`
`RectTime` is a utility parameter used to calculate a layer's 'intermediary' time. This is when `AutoEase` has completed its `Progress On` and has not yet begun its `Progress Off`. It is often used with the After Effects method, `sourceRectAtTime()`.
```
inPoint - startTime + thisProperty.propertyGroup(1)("Duration On") + thisProperty.propertyGroup(1)("Offset Time On");
```

### `Offset Time On/Off`
`Offset Time On/Off` allows a layer's `inPoint` and `outPoint` to be artificially adjusted. This is specifically useful when creating Essential Graphics which enable the control of `Animate On` and `Animate Off`.
 
<img alt="AutoEaseOffsetTime" src="https://github.com/billybuehl792/Expand-After-Effects-Presets/assets/44345479/9479c2f7-e603-4ce3-899f-f8822848cc14">

```
dur = thisLayer.outPoint - thisLayer.inPoint;
durOn = thisProperty.propertyGroup(1)("Duration On");
durOff = thisProperty.propertyGroup(1)("Duration Off");
offsetOff = thisProperty.propertyGroup(1)("Offset Time Off");

clamp(value, 0, clamp(dur - durOn - durOff - offsetOff, 0, 5));
```