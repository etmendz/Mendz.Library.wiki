# IGenericMapper&lt;TInput, TOutput&gt;
Defines a mapper.
## Constructors
None.
## Properties
None.
## Methods
Name | Description
---- | -----------
TInput Map(TOutput, Func&lt;TOutput&gt;) | Maps the input to the output.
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
```
Which can be tested as follows:
```C#
    string personCSV = "1,Mendz";
    PersonCSVToPerson personCSVToPerson = new PersonCSVToPerson();
    Person person = personCSVToPerson.Map(personCSV, () => new Person());
    Assert.AreEqual(1, person.ID);
    Assert.AreEqual("Mendz", person.Name);
```