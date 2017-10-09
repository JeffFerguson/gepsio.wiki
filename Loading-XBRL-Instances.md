The first step in working with Gepsio is to load an existing XBRL instance. To do this, simply create a new `XbrlDocument` object and call its `Load()` method, supplying the path to the XBRL instance as a parameter:

```
using JeffFerguson.Gepsio;

namespace Load
{
    class Program
    {
        static void Main(string[] args)
        {
            var xbrlDoc = new XbrlDocument();
            xbrlDoc.Load(@"..\..\JeffFerguson.Gepsio.Test\XBRL-CONF-2014-12-10\Common\300-instance\301-01-IdScopeValid.xml");
        }
    }
}
```

Gepsio also accepts URLs to document instances:

```
using JeffFerguson.Gepsio;

namespace Load
{
    class Program
    {
        static void Main(string[] args)
        {
            var xbrlDoc = new XbrlDocument();
            xbrlDoc.Load("http://xbrlsite.com/US-GAAP/BasicExample/2010-09-30/abc-20101231.xml");
        }
    }
}
```

The only file that you need to specify in the call to `Load()` is the name of the XBRL document. Gepsio will automatically discover and load all of the related documents, such as schemas and linkbase documents. Your code does not have to specify the location of any of those ancillary documents, since Gepsio will find and load them automatically for you.