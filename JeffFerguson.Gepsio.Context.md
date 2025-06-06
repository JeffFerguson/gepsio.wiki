# Context

Namespace: JeffFerguson.Gepsio

An encapsulation of the XBRL element "context" as defined in the http://www.xbrl.org/2003/instance namespace.

```csharp
public class Context
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Context](./jeffferguson.gepsio.context)

## Properties

### **Id**

The ID of this context.

```csharp
public string Id { get; private set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **InstantPeriod**

Describes whether or not this context uses an instant period. Returns true if this context uses an instant
 period. Returns false is this context does not use an instant period.

```csharp
public bool InstantPeriod { get; private set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **DurationPeriod**

Describes whether or not this context uses a duration period. Returns true if this context uses a duration
 period. Returns false is this context does not use a duration period.

```csharp
public bool DurationPeriod { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **ForeverPeriod**

Describes whether or not this context uses a forever period. Returns true if this context uses a forever
 period. Returns false is this context does not use a forever period.

```csharp
public bool ForeverPeriod { get; private set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Identifier**

The identifier for this context.

```csharp
public string Identifier { get; private set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **IdentifierScheme**

The identifier scheme for this context.

```csharp
public string IdentifierScheme { get; private set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Segment**

The segment node defined for this context. If this context was not marked up with a segment node, then
 this property will return null.

```csharp
public INode Segment { get; private set; }
```

#### Property Value

[INode](./jeffferguson.gepsio.xml.interfaces.inode)<br>

### **Fragment**

A reference to the [XbrlFragment](./jeffferguson.gepsio.xbrlfragment) in which this context is found.

```csharp
public XbrlFragment Fragment { get; private set; }
```

#### Property Value

[XbrlFragment](./jeffferguson.gepsio.xbrlfragment)<br>

### **PeriodStartDate**

The start date of the period of this context.

```csharp
public DateTime PeriodStartDate { get; private set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

**Remarks:**

This value of this property should be considered valid only if this context uses a duration period.
 This can be checked using the context's [Context.DurationPeriod](./jeffferguson.gepsio.context#durationperiod) property:

```csharp
var myDoc = new XbrlDocument();
myDoc.Load("MyXbrlDoc.xml");
foreach(var currentFragment in myDoc.Fragments)
{
    foreach(var currentContext in currentFragment.Contexts)
    {
        if(currentContext.DurationPeriod == true)
        {
            // value of currentContext.PeriodStartDate is valid
        }
        else
        {
            // value of currentContext.PeriodStartDate is undefined
        }
    }
}
```

### **PeriodEndDate**

The end date of the period of this context.

```csharp
public DateTime PeriodEndDate { get; private set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

**Remarks:**

This value of this property should be considered valid only if this context uses a duration period.
 This can be checked using the context's [Context.DurationPeriod](./jeffferguson.gepsio.context#durationperiod) property:

```csharp
var myDoc = new XbrlDocument();
myDoc.Load("MyXbrlDoc.xml");
foreach(var currentFragment in myDoc.Fragments)
{
    foreach(var currentContext in currentFragment.Contexts)
    {
        if(currentContext.DurationPeriod == true)
        {
            // value of currentContext.PeriodEndDate is valid
        }
        else
        {
            // value of currentContext.PeriodEndDate is undefined
        }
    }
}
```

### **InstantDate**

The date of the instant of this context.

```csharp
public DateTime InstantDate { get; private set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

**Remarks:**

This value of this property should be considered valid only if this context uses an instant period.
 This can be checked using the context's [Context.InstantPeriod](./jeffferguson.gepsio.context#instantperiod) property:

```csharp
var myDoc = new XbrlDocument();
myDoc.Load("MyXbrlDoc.xml");
foreach(var currentFragment in myDoc.Fragments)
{
    foreach(var currentContext in currentFragment.Contexts)
    {
        if(currentContext.InstantPeriod == true)
        {
            // value of currentContext.InstantDate is valid
        }
        else
        {
            // value of currentContext.InstantDate is undefined
        }
    }
}
```