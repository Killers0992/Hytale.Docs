# codec/schema/metadata/ui/UIEditor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/schema/metadata/ui/UIEditor.java`

## Types

### class `UIEditor`

```java
public class UIEditor implements Metadata
```

#### Fields

- `CodecMapCodec<EditorComponent> CODEC`  
  _final_
- `BuilderCodec<Timeline> CODEC`  
  _final_
- `BuilderCodec<Icon> CODEC`  
  _final_
- `BuilderCodec<WeightedTimeline> CODEC`  
  _final_
- `BuilderCodec<FormattedNumber> CODEC`  
  _final_
- `BuilderCodec<Dropdown> CODEC`  
  _final_
- `BuilderCodec<TextField> CODEC`  
  _final_
- `BuilderCodec<MultilineTextField> CODEC`  
  _final_
- `BuilderCodec<LocalizationKeyField> CODEC`  
  _final_
- `EditorComponent component`  
  _final_
- `String dataSet`  
  _private_
- `String dataSet`  
  _private_
- `String defaultPathTemplate`  
  _private_
- `boolean generateDefaultKey`  
  _private_
- `int height`  
  _private_
- `String keyTemplate`  
  _private_
- `Integer maxDecimalPlaces`  
  _private_
- `Double step`  
  _private_
- `String suffix`  
  _private_
- `return this`
- `return this`
- `return this`
- `Timeline TIMELINE`  
  _final_
- `WeightedTimeline WEIGHTED_TIMELINE`  
  _final_
- `int width`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `new CodecMapCodec("component")`
- **method** `public Dropdown(String dataSet)`
- **method** `protected Dropdown()`
- **method** `public FormattedNumber(Double step, String suffix, Integer maxDecimalPlaces)`
- **method** `public FormattedNumber()`
- **method** `public Icon(String defaultPathTemplate, int width, int height)`
- **method** `public Icon()`
- **method** `void init()`  
  _static_
- **method** `public LocalizationKeyField(String keyTemplate)`
- **method** `public LocalizationKeyField(String keyTemplate, boolean generateDefaultKey)`
- **method** `public LocalizationKeyField()`
- **method** `void modify(@Nonnull Schema schema)`  
  _public_
- **method** `FormattedNumber setMaxDecimalPlaces(Integer maxDecimalPlaces)`  
  _public_
- **method** `FormattedNumber setStep(Double step)`  
  _public_
- **method** `FormattedNumber setSuffix(String suffix)`  
  _public_
- **ctor** `setUiEditorComponent(this.component)`
- **method** `public TextField(String dataSet)`
- **method** `protected TextField()`
- **ctor** `this(keyTemplate, false)`
- **method** `new Timeline()`
- **method** `public UIEditor(EditorComponent component)`
- **method** `new WeightedTimeline()`

### class `Timeline`

```java
static class Timeline implements EditorComponent /* */
```

#### Fields

- `BuilderCodec<Timeline> CODEC`  
  _final_

#### Methods / Constructors

- **ctor** `build()`

### class `Icon`

```java
static class Icon implements EditorComponent /* */
```

#### Fields

- `BuilderCodec<Icon> CODEC`  
  _final_
- `String defaultPathTemplate`  
  _private_
- `int height`  
  _private_
- `int width`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public Icon(String defaultPathTemplate, int width, int height)`
- **method** `public Icon()`

### class `WeightedTimeline`

```java
static class WeightedTimeline implements EditorComponent
```

#### Fields

- `BuilderCodec<WeightedTimeline> CODEC`  
  _final_

#### Methods / Constructors

- **ctor** `build()`

### class `FormattedNumber`

```java
static class FormattedNumber implements EditorComponent /* */
```

#### Fields

- `BuilderCodec<FormattedNumber> CODEC`  
  _final_
- `Integer maxDecimalPlaces`  
  _private_
- `Double step`  
  _private_
- `String suffix`  
  _private_
- `return this`
- `return this`
- `return this`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public FormattedNumber(Double step, String suffix, Integer maxDecimalPlaces)`
- **method** `public FormattedNumber()`
- **method** `FormattedNumber setMaxDecimalPlaces(Integer maxDecimalPlaces)`  
  _public_
- **method** `FormattedNumber setStep(Double step)`  
  _public_
- **method** `FormattedNumber setSuffix(String suffix)`  
  _public_

### class `Dropdown`

```java
static class Dropdown implements EditorComponent /* */
```

#### Fields

- `BuilderCodec<Dropdown> CODEC`  
  _final_
- `String dataSet`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public Dropdown(String dataSet)`
- **method** `protected Dropdown()`

### class `TextField`

```java
static class TextField implements EditorComponent /* */
```

#### Fields

- `BuilderCodec<TextField> CODEC`  
  _final_
- `String dataSet`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public TextField(String dataSet)`
- **method** `protected TextField()`

### class `MultilineTextField`

```java
static class MultilineTextField implements EditorComponent
```

#### Fields

- `BuilderCodec<MultilineTextField> CODEC`  
  _final_

#### Methods / Constructors

- **ctor** `build()`

### class `LocalizationKeyField`

```java
static class LocalizationKeyField implements EditorComponent /* */
```

#### Fields

- `BuilderCodec<LocalizationKeyField> CODEC`  
  _final_
- `boolean generateDefaultKey`  
  _private_
- `String keyTemplate`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public LocalizationKeyField(String keyTemplate)`
- **method** `public LocalizationKeyField(String keyTemplate, boolean generateDefaultKey)`
- **method** `public LocalizationKeyField()`
- **ctor** `this(keyTemplate, false)`

### interface `EditorComponent`

```java
static interface EditorComponent
```

