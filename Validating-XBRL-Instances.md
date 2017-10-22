In addition to parsing XBRL instances, Gepsio also validates the instance's contents according to the [XBRL specification](http://www.xbrl.org/Specification/XBRL-2.1/REC-2003-12-31/XBRL-2.1-REC-2003-12-31+corrected-errata-2013-02-20.html). Gepsio can report on whether or not the loaded instance is valid according to the specification, and, if the instance is invalid, can offer information about the errors.

The `XbrlDocument` class maintains a Boolean property called `IsValid` which will, [after an XBRL instance is loaded](Loading-XBRL-Instances), describe whether or not the loaded document is valid according to the specification. If the value of `IsValid` is `true`, then the instance is valid. If the value of `IsValid` is `false`, then the instance is invalid.

If the document instance is invalid, then you can examine an `XbrlDocument` property called `ValidationErrors` to get more information about why the loaded instance is invalid. The `ValidationErrors` property is a list of objects of type `JeffFerguson.Gepsio.ValidationError`. The `ValidationError` class maintains a string property called `Message` which describes the validation error.

The following example demonstrates checking for validity in a loaded document instance:

```
using JeffFerguson.Gepsio;
using System;

namespace ValidityChecks
{
    class Program
    {
        static void Main(string[] args)
        {
            var xbrlDoc = new XbrlDocument();
            xbrlDoc.Load(@"..\..\JeffFerguson.Gepsio.Test\XBRL-CONF-2014-12-10\Common\300-instance\301-01-IdScopeValid.xml");
            CheckValidity(xbrlDoc);
        }

        static void CheckValidity(XbrlDocument doc)
        {
            if(doc.IsValid == true)
            {
                Console.WriteLine("Congratulations! This document is valid according to the XBRL specification.");
            }
            else
            {
                Console.WriteLine("This document is invalid according to the XBRL specification.");
                foreach(var validationError in doc.ValidationErrors)
                {
                    Console.WriteLine(validationError.Message);
                }
            }
        }
    }
}
```