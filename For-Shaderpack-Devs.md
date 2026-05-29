**The following is everything this mod expects from a shaderpack.**

(Photon modded)
[![hdrpic_(1).png](https://i.postimg.cc/fRMXjbQb/hdrpic_(1).png)](https://postimg.cc/xcFc9nCr)

***

## 0a. 16-bit Float
- Your final color texture must be upgraded from 8-bit unorm (aka RGBA8) to 16-bit float (aka. RGBA16F).
   - 8bpc UNORM simply cannot contain values > 1, and R11F_G11F_B10F/RGB9E5 cannot store negative values (we use negative values to express WCG colors) 

***

## 0b. SDR / HDR Branching
```
#if defined(HDR_MOD_INSTALLED) && defined(HDR_ENABLED)
   //HDR code
#else
   //SDR code
#endif 
```
- (`HDR_MOD_INSTALLED` is probably not needed.)

***

## 1. Getting Brightness Values
### uniforms
- `HdrGamePeakBrightness` 
  - Game/Scene Peak Brightness (nits): What the monitor is capable of outputting.
- `HdrGamePaperWhiteBrightness` 
  - Game/Scene Paper White Brightness (nits): Think of it as the "1" value from SDR, but now in nits for HDR. All above is HDR, and lots of math revolves around this.
- `HdrGameMinimumBrightness`
  - Game/Scene Minimum Brightness (nits): The lowest the monitor can output. 
  - (Probably won't be used.)
- `HdrUIBrightness` 
  - UI Brightness (nits): The peak of UI. 
  - (See [UI Scaling & Expected Output](https://github.com/rrtt217/Minecraft-HDR-Mod/wiki/For-Shaderpack-Devs#4-ui-scaling--expected-output))

```glsl
#if defined(HDR_MOD_INSTALLED) && defined(HDR_ENABLED)
  uniform float HdrGamePeakBrightness;
  uniform float HdrGamePaperWhiteBrightness;
  uniform float HdrGameMinimumBrightness; 
  uniform float HdrUIBrightness;
#endif
```

***

## 2. HDR Tone Mapping
- Instead of SDR tone mapping down to 1, you have to do HDR tone mapping down to Peak Brightness.
### Ex: Per-Channel [Reinhard Piecewise Extended](https://github.com/clshortfuse/renodx/blob/main/src/shaders/tonemap/reinhard.hlsl)
```glsl
//UTILS:
vec3 Reinhard(vec3 x, float peak) {
  return x / (x / peak + 1.);
}
vec3 ReinhardExtended(vec3 x, float white_max, float peak) {
  return Reinhard(x, peak) * (1. + (peak * x) / (white_max * white_max));
}
float ComputeReinhardExtendableScale(float w, float p, float m, float x, float y) {
  return p * (w * w * y - (p * x * x)) / (w * w * x * (p - y));
}
vec3 ReinhardPiecewiseExtended(vec3 x, float white_max, float x_max, float shoulder)
{
   const float x_min = 0.f; //(perhaps HdrGameMinimumBrightness can go here, but whatever...)
   float exposure = ComputeReinhardExtendableScale(white_max, x_max, x_min, shoulder, shoulder);
   vec3 extended = ReinhardExtended(x * exposure, white_max * exposure, x_max);
   extended = min(extended, x_max);
   return mix(x, extended, step(shoulder, x));
}

//ENTRY:
vec3 ToneMap(vec3 color) {
  float peak = HdrGamePeakBrightness / HdrGamePaperWhiteBrightness;
  float shoulder = HDRTONEMAP_SHOULDERSTART / HdrGamePaperWhiteBrightness; //HDRTONEMAP_SHOULDERSTART (nits): When should linear section end, and shoulder start? (default: 36 nits, which is 0.18 midgray @ 203 nits paper)
  float white_clip = HDRTONEMAP_WHITECLIP / HdrGamePaperWhiteBrightness; //HDRTONEMAP_WHITECLIP (nits): The maximum brightness expected from linear color. Reduce = white clip. (default: 10000 nits, but is dependent on your PBR pipeline.)

  //color = Reinhard(color, peak); //simplest variant
  //color = ReinhardExtended(color, white_clip, peak); //white clip variant
  color = ReinhardPiecewiseExtended(color, white_clip, peak, shoulder); //customizable shoulder variant

  return color;
}
```
### Other
- See [ToneMapPass() photon-hdr](https://github.com/XgarhontX/photon-hdr/blob/main/shaders/renodx.glsl)
  - See Gran Turismo 7 and Frostbite for example perceptual tone mappers.
- Be great and write your own!

***

## 3. Effects
- Hopefully, you do most of your effects before tone mapping.
  - e.g. TAA, Color Grading, Vignette, Chromatic Aberration, Motion Blur, etc.
  - (The only one good after is Sharpening.)

- LUTs
  - Hopefully not since HDR Brightness Peak is variable, it's hard to scale color for LUT input/output maintaining Peak.

***

## 4. UI Scaling & Expected Output
### Expected Output
- To match UI, please encode color to the following.
  - Transfer: sRGB Gamma Encode (Safe/Mirrored)
  - Color Space: sRGB Primaries (aka BT709)

- For performance and pipeline complications, you have to handle UI Brightness scaling. (Dead ez.)
  - Do this right before final sRGB gamma encode safe: `color *= HdrGamePaperWhiteBrightness / HdrUIBrightness;`

### Example final.fsh
```glsl
vec3 sRGB_EncodeSafe(vec3 c) {
   //Save sign for Wide Color Gamut
   vec3 s = sign(c);
   c = abs(c);
    
   //sRGB
   bvec3 cutoff = lessThan(c, vec3(0.0031308));
   vec3 higher = vec3(1.055) * pow(c, vec3(1.0 / 2.4)) - vec3(0.055);
   vec3 lower = c * vec3(12.92);
   c = mix(higher, lower, cutoff);

   //Restore Sign
   return c * s;
}

vec3 main() {
   //input
   vec3 color = texture2D(colortex0, texcoord).rgb; //or whatever it is.

   //FX
   color = Sharpening(color, texcoord);
   //and whatever else maintaining Peak Brightness.

   //ExpectedOutput: (If Needed)
   color = WhateverGammaDecode(color); //Gamma decode to linear.
   color = WhateverToBT709(color); //Color space conversion to BT709.

   //ExpectedOutput: (REQUIRED) 
   color *= HdrGamePaperWhiteBrightness / HdrUIBrightness; //UI Scaling (will be inverted by BEFORE_BLIT)
   color = sRGB_EncodeSafe(color); //sRGB Encode Safe (maintains Wide Color Gamut)

   //output
   gl_FragColor.rgb = color;
}
```



