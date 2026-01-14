# server/core/asset/util/ColorParseUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/util/ColorParseUtil.java`

## Types

### class `ColorParseUtil`

```java
public class ColorParseUtil
```

#### Fields

- `byte alpha`
- `byte alpha`
- `byte alpha`
- `byte alpha`
- `int alpha`
- `int argb`
- `int argb`
- `byte blue`
- `byte blue`
- `byte blue`
- `byte blue`
- `int channelLength`
- `int channelLength`
- `int channelLength`
- `String[] channels`
- `3 channels`
- `String[] channels`
- `4 channels`
- `String[] channels`
- `byte green`
- `byte green`
- `byte green`
- `byte green`
- `Pattern HEX_ALPHA_COLOR_PATTERN`  
  _final_
- `Pattern HEX_COLOR_PATTERN`  
  _final_
- `String hexString`
- `String hexString`
- `return i`
- `return i`
- `return i`
- `return null`
- `return null`
- `byte red`
- `byte red`
- `byte red`
- `byte red`
- `int rgb`
- `int rgb`
- `Pattern RGB_COLOR_PATTERN`  
  _final_
- `int rgba`
- `int rgba`
- `int rgba`
- `int rgba`
- `int rgba`
- `Pattern RGBA_COLOR_PATTERN`  
  _final_
- `Pattern RGBA_HEX_COLOR_PATTERN`  
  _final_
- `int size`
- `long val`
- `long val`
- `int value`
- `return value`

#### Methods / Constructors

- **method** `new Color(red, green, blue)`
- **method** `new Color(red, green, blue)`
- **method** `new ColorAlpha(alpha, red, green, blue)`
- **method** `new ColorAlpha(alpha, red, green, blue)`
- **method** `String colorLightToHexString(@Nonnull ColorLight colorLight)`  
  _static_
- **method** `int colorToARGBInt(@Nullable Color color)`  
  _static_
- **method** `String colorToHex(@Nullable Color color)`  
  _static_
- **method** `String colorToHexAlpha(@Nullable Color color)`  
  _static_
- **method** `String colorToHexAlphaString(@Nullable ColorAlpha color)`  
  _static_
- **method** `String colorToHexString(@Nullable Color color)`  
  _static_
- **ctor** `compile("^\\s*#([0-9a-fA-F]{3})`
- **ctor** `compile("^\\s*#([0-9a-fA-F]{4})`
- **ctor** `compile("^\\s*rgb\\((\\s*[0-9]{1,3}\\s*,)`
- **ctor** `compile("^\\s*rgba\\((\\s*[0-9]{1,3}\\s*,)`
- **ctor** `compile("^\\s*rgba\\(\\s*#([0-9a-fA-F]{3})`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `expect('#')`
- **ctor** `expect("rgb(", 0)`
- **ctor** `expect(',')`
- **ctor** `expect(',')`
- **ctor** `expect("rgba(", 0)`
- **ctor** `expect("rgba(", 0)`
- **ctor** `expect(',')`
- **ctor** `expect(',')`
- **ctor** `expect(',')`
- **ctor** `expect("rgba(", 0)`
- **ctor** `expect(',')`
- **ctor** `getMarkDistance()`
- **ctor** `getRGB()`
- **ctor** `getRGB()`
- **ctor** `hexAlphaStringToRGBAInt(color)`
- **ctor** `hexAlphaStringToRGBAInt(color)`
- **method** `int hexAlphaStringToRGBAInt(String color)`  
  _static_
- **method** `return hexStringToColor(stringValue)`
- **method** `Color hexStringToColor(String color)`  
  _static_
- **method** `return hexStringToColorAlpha(stringValue)`
- **method** `ColorAlpha hexStringToColorAlpha(String color)`  
  _static_
- **method** `void hexStringToColorLightDirect(@Nonnull ColorLight colorLight, @Nonnull String color)`  
  _static_
- **method** `int hexStringToRGBInt(String color)`  
  _static_
- **ctor** `if(readStart)`
- **ctor** `if(readStart)`
- **method** `new IllegalArgumentException("Invalid hex color size: " + size)`
- **method** `new IllegalArgumentException("Hex color must start with '#'")`
- **method** `new IllegalArgumentException("Invalid hex color format: '" + color + "'")`
- **ctor** `mark()`
- **method** `Color parseColor(@Nonnull String stringValue)`  
  _static_
- **method** `ColorAlpha parseColorAlpha(@Nonnull String stringValue)`  
  _static_
- **ctor** `parseLong(color, 16)`
- **ctor** `readByteValue()`
- **ctor** `readByteValue()`
- **ctor** `readByteValue()`
- **ctor** `readByteValue()`
- **ctor** `readByteValue()`
- **ctor** `readByteValue()`
- **method** `Color readColor(@Nonnull RawJsonReader reader)`  
  _static_
- **method** `ColorAlpha readColorAlpha(@Nonnull RawJsonReader reader)`  
  _static_
- **ctor** `readHexAlphaStringToRGBAInt(reader)`
- **ctor** `readHexAlphaStringToRGBAInt(reader)`
- **method** `int readHexAlphaStringToRGBAInt(@Nonnull RawJsonReader reader)`  
  _static_
- **ctor** `readHexAlphaStringToRGBAInt(reader)`
- **method** `Color readHexStringToColor(@Nonnull RawJsonReader reader)`  
  _static_
- **method** `ColorAlpha readHexStringToColorAlpha(@Nonnull RawJsonReader reader)`  
  _static_
- **method** `int readHexStringToRGBInt(@Nonnull RawJsonReader reader)`  
  _static_
- **ctor** `readIntValue(16)`
- **method** `return readRgbaDecimalStringToColor(reader, false)`
- **method** `ColorAlpha readRgbaDecimalStringToColor(@Nonnull RawJsonReader reader)`  
  _static_
- **method** `return readRgbaDecimalStringToColor(reader, true)`
- **method** `ColorAlpha readRgbaDecimalStringToColor(@Nonnull RawJsonReader reader, boolean readStart)`  
  _static_
- **method** `return readRgbaHexStringToColor(reader, false)`
- **method** `ColorAlpha readRgbaHexStringToColor(@Nonnull RawJsonReader reader)`  
  _static_
- **method** `return readRgbaHexStringToColor(reader, true)`
- **method** `ColorAlpha readRgbaHexStringToColor(@Nonnull RawJsonReader reader, boolean readStart)`  
  _static_
- **method** `ColorAlpha readRgbaStringToColorAlpha(@Nonnull RawJsonReader reader)`  
  _static_
- **method** `Color readRgbStringToColor(@Nonnull RawJsonReader reader)`  
  _static_
- **ctor** `requireNonNull(color, "Color must not be null")`
- **ctor** `requireNonNull(color, "Color must not be null")`
- **ctor** `requireNonNull(color, "Color must not be null")`
- **ctor** `requireNonNull(color, "Color must not be null")`
- **method** `return rgbaDecimalStringToColor(stringValue)`
- **method** `ColorAlpha rgbaDecimalStringToColor(String color)`  
  _static_
- **method** `return rgbaHexStringToColor(stringValue)`
- **method** `ColorAlpha rgbaHexStringToColor(String color)`  
  _static_
- **method** `return rgbStringToColor(stringValue)`
- **method** `Color rgbStringToColor(String color)`  
  _static_
- **ctor** `split(",")`
- **ctor** `split(",")`
- **ctor** `split(",")`
- **ctor** `substring(1)`
- **ctor** `switch(size)`
- **ctor** `toHexAlphaString(color.red, color.green, color.blue, color.alpha)`
- **method** `return toHexAlphaString(rgba)`
- **method** `String toHexAlphaString(byte red, byte green, byte blue, byte alpha)`  
  _static_
- **method** `String toHexAlphaString(int rgba)`  
  _static_
- **ctor** `toHexString(color.red, color.green, color.blue)`
- **method** `return toHexString(rgb)`
- **method** `String toHexString(byte red, byte green, byte blue)`  
  _static_
- **method** `String toHexString(int rgb)`  
  _static_
- **ctor** `toHexString(rgb)`
- **ctor** `toHexString(rgba)`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `unmark()`

