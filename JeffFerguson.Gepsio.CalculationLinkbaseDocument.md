# CalculationLinkbaseDocument

Namespace: JeffFerguson.Gepsio

Represents a calculation linkbase document.

```csharp
public class CalculationLinkbaseDocument : LinkbaseDocument
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [LinkbaseDocument](./jeffferguson.gepsio.linkbasedocument) → [CalculationLinkbaseDocument](./jeffferguson.gepsio.calculationlinkbasedocument)

## Properties

### **CalculationLinks**

A collection of [CalculationLink](./jeffferguson.gepsio.calculationlink) objects defined by the linkbase document.

```csharp
public List<CalculationLink> CalculationLinks { get; private set; }
```

#### Property Value

[List&lt;CalculationLink&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **LoadPath**

The path to the loaded linkbase document.

```csharp
public string LoadPath { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **GetCalculationLink(RoleType)**

Finds the [CalculationLink](./jeffferguson.gepsio.calculationlink) object having the given role.

```csharp
public CalculationLink GetCalculationLink(RoleType CalculationLinkRole)
```

#### Parameters

`CalculationLinkRole` [RoleType](./jeffferguson.gepsio.roletype)<br>
The role type to find.

#### Returns

[CalculationLink](./jeffferguson.gepsio.calculationlink)<br>
The [CalculationLink](./jeffferguson.gepsio.calculationlink) object having the given role, or
 null if no object can be found.

### **GetCalculationArc(Locator)**

Gets the calculation arc whose "to" reference matches the supplied locator.

```csharp
public CalculationArc GetCalculationArc(Locator toLocator)
```

#### Parameters

`toLocator` [Locator](./jeffferguson.gepsio.locator)<br>
The "to" locator to match.

#### Returns

[CalculationArc](./jeffferguson.gepsio.calculationarc)<br>
The calculation arc whose "to" reference matches the supplied locator.
 If there is no match, then null is returned.