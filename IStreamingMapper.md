# IStreamingMapper&lt;TInput, TOutput&gt;
Defines a streaming mapper.
## Properties
None.
## Methods
Name | Description
---- | -----------
IEnumerable&lt;TOutput&gt; Map(IEnumerable&lt;TInput&gt;, Func&lt;TOutput&gt;) | Maps a stream of inputs and streams the outputs.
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

    public class PersonCSVsToPersons : IStreamingMapper<string, Person>
    {
        public IEnumerable<Person> Map(IEnumerable<string> input, Func<Person> instance)
        {
            PersonCSVToPerson personCSVToPerson = new PersonCSVToPerson();
            foreach (var item in input)
            {
                yield return personCSVToPerson.Map(item, instance);
            }
        }
    }
}
```
Which can be tested as follows:
```C#
    string[] persons = new string[] { "1,Mendz", "2,AsI", "3,SeeTech" };
    int counter = 0;
    PersonCSVsToPersons personCSVsToPersons = new PersonCSVsToPersons();
    //foreach (var person in personCSVsToPersons.Map(persons)) // using the extension
    foreach (var person in personCSVsToPersons.Map(persons, () => new Person()))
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
You might find the above example better implemented using [StreamingGenericMapperBase](https://github.com/etmendz/Mendz.Library/wiki/StreamingGenericMapperBase).