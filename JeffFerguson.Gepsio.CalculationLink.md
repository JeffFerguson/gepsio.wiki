# CalculationLink

Namespace: JeffFerguson.Gepsio

An encapsulation of the XBRL element "calculationLink" as defined in the http://www.xbrl.org/2003/linkbase namespace.

```csharp
public class CalculationLink : JeffFerguson.Gepsio.Xlink.XlinkNode
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [XlinkNode](./jeffferguson.gepsio.xlink.xlinknode) → [CalculationLink](./jeffferguson.gepsio.calculationlink)

## Properties

### **Linkbase**

The linkbase document containing this calculation link.

```csharp
public LinkbaseDocument Linkbase { get; private set; }
```

#### Property Value

[LinkbaseDocument](./jeffferguson.gepsio.linkbasedocument)<br>

### **Locators**

A collection of [Locator](./jeffferguson.gepsio.locator) objects that apply to this calculation link.

```csharp
public List<Locator> Locators { get; private set; }
```

#### Property Value

[List&lt;Locator&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **CalculationArcs**

A collection of [CalculationArc](./jeffferguson.gepsio.calculationarc) objects that apply to this calculation link.

```csharp
public List<CalculationArc> CalculationArcs { get; private set; }
```

#### Property Value

[List&lt;CalculationArc&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **SummationConcepts**

A collection of [SummationConcept](./jeffferguson.gepsio.summationconcept) objects that apply to this calculation link.

```csharp
public List<SummationConcept> SummationConcepts { get; private set; }
```

#### Property Value

[List&lt;SummationConcept&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>

### **RoleUri**

The URI of the role for this calculation link.

```csharp
public Uri RoleUri { get; private set; }
```

#### Property Value

Uri<br>

**Remarks:**

See http://gepsio.wordpress.com/2014/03/12/searching-for-balance-sheet-calculations-with-the-sep-2013-ctp
 for more information regarding the rationale for this property.

### **Type**

The type of Xlink node.

```csharp
public XlinkType Type { get; }
```

#### Property Value

[XlinkType](./jeffferguson.gepsio.xlink.xlinknode.xlinktype)<br>

### **TypeAttributeValue**

The value of the node's "type" attribute.

```csharp
public string TypeAttributeValue { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Href**

The value of the node's "href" attribute. This value is the empty string
 if the attribute was not found on the node.

```csharp
public string Href { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Role**

The value of the node's "role" attribute. This value is the empty string
 if the attribute was not found on the node.

```csharp
public string Role { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **ArcRole**

The value of the node's "arcrole" attribute. This value is the empty string
 if the attribute was not found on the node.

```csharp
public string ArcRole { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Title**

The value of the node's "title" attribute. This value is the empty string
 if the attribute was not found on the node.

```csharp
public string Title { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Show**

The value of the node's "show" attribute. This value is the empty string
 if the attribute was not found on the node.

```csharp
public string Show { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Actuate**

The value of the node's "actuate" attribute. This value is the empty string
 if the attribute was not found on the node.

```csharp
public string Actuate { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Label**

The value of the node's "label" attribute. This value is the empty string
 if the attribute was not found on the node.

```csharp
public string Label { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **From**

The value of the node's "from" attribute. This value is the empty string
 if the attribute was not found on the node.

```csharp
public string From { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **To**

The value of the node's "to" attribute. This value is the empty string
 if the attribute was not found on the node.

```csharp
public string To { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
