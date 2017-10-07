# SingletonBase&lt;T&gt;
A base class to define a singleton.
## Constructors
None.
## Properties
Name | Description
---- | -----------
T Instance | Gets the instance of the class T.
## Methods
None.
## Remarks
The class of type T must have a parameterless non-public constructor.
## Example
```C#
using Mendz.Library;

namespace Test
{
    public class TestSingleton : SingletonBase<TestSingleton>
    {
        private DateTime _created;

        public string Info
        {
            get => Instance.ToString() + " as of " + _created.ToString();
        }

        private TestSingleton() => _created = DateTime.Now;
    }
}
```