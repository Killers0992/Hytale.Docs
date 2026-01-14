# builtin/adventure/objectives/transaction/TransactionRecord.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/transaction/TransactionRecord.java`

## Types

### class `TransactionRecord`

```java
abstract class TransactionRecord
```

#### Fields

- `BuilderCodec<TransactionRecord> BASE_CODEC`  
  _final_
- `CodecMapCodec<TransactionRecord> CODEC`  
  _final_
- `String reason`  
  _private_
- `TransactionStatus status`  
  _protected_
- `return this`

#### Methods / Constructors

- **method** `TransactionRecord[] appendFailedTransaction(TransactionRecord[] transactions, @Nonnull T transaction, String reason)`
- **method** `TransactionRecord[] appendTransaction(@Nullable TransactionRecord[] transactions, @Nonnull T transaction)`
- **ctor** `build()`
- **method** `new CodecMapCodec("Type")`
- **method** `void complete()`  
  _abstract_
- **method** `TransactionRecord fail(String reason)`  
  _public_
- **method** `TransactionStatus getStatus()`  
  _public_
- **method** `void revert()`  
  _abstract_
- **method** `boolean shouldBeSerialized()`  
  _abstract_
- **method** `String toString()`  
  _public_
- **method** `void unload()`  
  _abstract_

### Record `fail`

```java
Record fail
```

#### Fields

- `return this`

