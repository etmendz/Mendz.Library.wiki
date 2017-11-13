# GenericStreamingMapper&lt;TInput, TOutput&gt;
Represents a streaming mapper with generic mapper dependency injection.
## Constructors
Name | Description
---- | -----------
GenericStreamingMapper() | Creates a generic streaming mapper.
GenericStreamingMapper(IGenericMapper&lt;TInput, TOutput&gt;) | Creates a generic streaming mapper with the given generic mapper.
## Properties
Name | Description
---- | -----------
GenericMapper | Gets or sets the generic mapper.
## Methods
Name | Description
---- | -----------
IEnumerable&lt;TOutput&gt; Map(IEnumerable&lt;TInput&gt;, Func&lt;TOutput&gt;) | Maps a stream of inputs and streams the outputs.
## Static Methods
Name | Description
---- | -----------
IEnumerable&lt;TOutput&gt; Map(IEnumerable&lt;TInput&gt;, Func&lt;TOutput&gt;, IGenericMapper&lt;TInput, TOutput&gt;) | Starts stream mapping inputs to outputs using the provided generic mapper.
## Extension Methods
Name | Description
---- | -----------
IEnumerable&lt;TOutput&gt; Map(IEnumerable&lt;TInput&gt;) | Maps a stream of inputs and streams the outputs. It is assumed that the IStreamingMapper implementation can internally create TOutput without relying on the Func&lt;TOutput&gt; instance, which is passed as null.
## Example
```C#
using Mendz.Library;

namespace Example
{
    public class Person
    {
        public int ID { get; set; }
        public string Name { get; set; }
    }

    public class PersonCSVToPerson : IGenericMapper<string, Person>
    {
        public Person Map(string input, Func<Person> instance)
        {
            string[] p = input.Split(',');
            Person person;
            if (instance == null)
            {
                person = new Person();
            }
            else
            {
                person = instance();
            }
            person.ID = Convert.ToInt32(p[0]);
            person.Name = p[1];
            return person;
        }
    }
}
...
    string[] persons = new string[] { "1,Mendz", "2,AsI", "3,SeeTech" };
    int counter = 0;
    foreach (var person in GenericStreamingMapper.Map(new PersonToCVSPerson(), persons, () => new Person()))
    {
        counter++;
        switch (counter)
        {
            case 1:
                Assert.AreEqual(1, person.ID);
                Assert.AreEqual("Mendz", person.Name);
                break;
            case 2:
                Assert.AreEqual(2, person.ID);
                Assert.AreEqual("AsI", person.Name);
                break;
            case 3:
                Assert.AreEqual(3, person.ID);
                Assert.AreEqual("SeeTech", person.Name);
                break;
            default:
                break;
        }
    }
```
