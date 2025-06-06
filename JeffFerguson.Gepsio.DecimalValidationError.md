# DecimalValidationError

Namespace: JeffFerguson.Gepsio

The class for all validation errors discovered in the decimal type of a loaded document.

```csharp
public class DecimalValidationError : ValidationError
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValidationError](./jeffferguson.gepsio.validationerror) → [DecimalValidationError](./jeffferguson.gepsio.decimalvalidationerror)

## Properties

### **Decimal**

The decimal containing the error being reported.

```csharp
public decimal Decimal { get; private set; }
```

#### Property Value

[Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal)<br>

### **Message**

A message describing the error.

```csharp
public string Message { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Exception**

If this validation error was caused by an exception thrown by the runtime, then a reference
 to the exception will be available here. This property will be null if the validation
 error was not caused by an exception thrown by the runtime.

```csharp
public Exception Exception { get; }
```

#### Property Value

[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception)<br>