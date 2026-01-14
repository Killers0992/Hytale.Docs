# server/npc/asset/builder/validators/ValidatorTypeRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/ValidatorTypeRegistry.java`

## Types

### class `ValidatorTypeRegistry`

```java
public class ValidatorTypeRegistry
```

#### Fields

- `SubTypeTypeAdapterFactory factory`
- `return gsonBuilder`

#### Methods / Constructors

- **ctor** `of(Validator.class, "Type")`
- **ctor** `registerSubType(StringNotEmptyValidator.class, "StringNotEmpty")`
- **ctor** `registerSubType(StringNullOrNotEmptyValidator.class, "StringNullOrNotEmpty")`
- **ctor** `registerSubType(StringsAtMostOneValidator.class, "StringsAtMostOne")`
- **ctor** `registerSubType(StringsOneSetValidator.class, "StringsOneSet")`
- **ctor** `registerSubType(StringsNotEmptyValidator.class, "NotAllStringsEmpty")`
- **ctor** `registerSubType(IntSingleValidator.class, "Int")`
- **ctor** `registerSubType(IntOrValidator.class, "IntOr")`
- **ctor** `registerSubType(IntRangeValidator.class, "IntRange")`
- **ctor** `registerSubType(DoubleSingleValidator.class, "Double")`
- **ctor** `registerSubType(DoubleOrValidator.class, "DoubleOr")`
- **ctor** `registerSubType(DoubleRangeValidator.class, "DoubleRange")`
- **ctor** `registerSubType(AttributeRelationValidator.class, "NumericRelation")`
- **ctor** `registerSubType(ArrayNotEmptyValidator.class, "ArrayNotEmpty")`
- **ctor** `registerSubType(AnyPresentValidator.class, "AnyPresent")`
- **ctor** `registerSubType(OnePresentValidator.class, "OnePresent")`
- **ctor** `registerSubType(OneOrNonePresentValidator.class, "OneOrNonePresent")`
- **ctor** `registerSubType(AnyBooleanValidator.class, "AnyTrue")`
- **ctor** `registerSubType(StringArrayNotEmptyValidator.class, "StringListNotEmpty")`
- **ctor** `registerSubType(StringArrayNoEmptyStringsValidator.class, "StringListNoEmptyStrings")`
- **ctor** `registerSubType(DoubleSequenceValidator.class, "DoubleSequenceValidator")`
- **ctor** `registerSubType(IntSequenceValidator.class, "IntSequenceValidator")`
- **ctor** `registerSubType(ExistsIfParameterSetValidator.class, "ExistsIfParameterSet")`
- **ctor** `registerSubType(TemporalSequenceValidator.class, "TemporalSequenceValidator")`
- **ctor** `registerSubType(RequiresFeatureIfValidator.class, "RequiresFeatureIf")`
- **ctor** `registerSubType(RequiresOneOfFeaturesValidator.class, "RequiresOneOfFeatures")`
- **ctor** `registerSubType(StateStringValidator.class, "StateString")`
- **ctor** `registerSubType(ValidateIfEnumIsValidator.class, "ValidateIfEnumIs")`
- **ctor** `registerSubType(ValidateAssetIfEnumIsValidator.class, "ValidateAssetIfEnumIs")`
- **ctor** `registerSubType(ComponentOnlyValidator.class, "ComponentOnly")`
- **ctor** `registerSubType(RequiresFeatureIfEnumValidator.class, "RequiresFeatureIfEnum")`
- **ctor** `registerSubType(EnumArrayNoDuplicatesValidator.class, "EnumArrayNoDuplicates")`
- **ctor** `registerSubType(ArraysOneSetValidator.class, "ArraysOneSet")`
- **ctor** `registerSubType(BooleanImplicationValidator.class, "BooleanImplication")`
- **ctor** `registerSubType(InstructionContextValidator.class, "InstructionContext")`
- **ctor** `registerSubType(AtMostOneBooleanValidator.class, "AtMostOneBoolean")`
- **ctor** `registerTypeAdapterFactory(factory)`
- **method** `GsonBuilder registerTypes(@Nonnull GsonBuilder gsonBuilder)`  
  _static_

