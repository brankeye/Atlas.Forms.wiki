### Adding items
Add an item via a key or the typename.
```csharp
var parametersService = new ParametersService();
var jim = new Person("Jim");
parametersService.TryAdd("Person", jim); // "Person" -> jim
parametersService.TryAdd<Person>(jim);   // "Person" -> jim
```

### Getting items
Retrieve an item via a key or the typename.
```csharp
parametersService.TryGet("Person");  // gets "Person"
parametersService.TryGet<Person>();  // gets "Person"
parametersService.TryGet<IPerson>(); // gets "IPerson"
```

### Removing items
Remove an item via a key or the typename.
```csharp
parametersService.TryRemove("Person");  // removes "Person"
parametersService.TryRemove<Person>();  // removes "Person"
parametersService.TryRemove<IPerson>(); // removes "IPerson"
```