# Basic Elements of C# (Section B.2)

This section examines the basic elements of C# through the [Blazor CRUD sample application](https://github.com/thbst16/dotnet-blazor-crud). Examples taken from the application are linked to their source files. Any code marked **extra example** was written to explain a language feature and is not part of the application.

## 1. Names and Bindings (Lecture 6)

A **name** identifies something in a program, such as a variable or method. A **binding** connects that name to an attribute, such as its type or value. Lecture 6 describes a variable through six attributes: name, address, value, type, lifetime, and scope. **Scope** is where the name can be used in the code; **lifetime** is how long its storage remains available. They are related, but they are not the same thing (Faculty of Information Science and Technology [FIST], n.d.-b).

### Evidence from the sample application

The Create Person page shows these bindings in practice. It stores the form's state in fields and receives a service through Blazor's dependency injection ([`Blazorcrud.Client/Pages/Person/Add.razor`, lines 4 and 15–33](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Pages/Person/Add.razor#L4-L33)):

```razor
@inject IPersonService PersonService

@code {
    bool loading = false;
    Person person = new Person { /* initial values omitted */ };

    async Task CreatePerson()
    {
        loading = true;
        await PersonService.AddPerson(person);
    }
}
```

This shortened excerpt leaves out some initial values and later statements. The linked file contains the full code.

C# uses **static (lexical) scope**: the location of a declaration in the source code determines where its name is visible. This does not mean every value is fixed before execution. For example, the compiler knows that `loading` is a `bool`, but `CreatePerson()` changes its value while the application runs. Likewise, the compiler knows the type `IPersonService`, while Blazor supplies a service object at runtime. This is the lecture's distinction between a binding made before execution and one made during execution.

C# names are case-sensitive. In the sample, `Person` names the class and `person` names the component field; these are different identifiers. Clear naming matters because a small change in capitalization can refer to a different entity or cause a compilation error. The binding time explains when each association is established; the storage category explains how long a variable or object is available (FIST, n.d.-b; Mogensen, 2026).

Lecture 6 identifies six binding times. They describe stages in a language implementation, so a .NET application does not always follow the same separate link and load steps as a traditional native executable.

| Binding time | Meaning and C# example |
| --- | --- |
| Language design time | The language defines what an operator means, such as `*` for multiplication. |
| Language implementation time | A C#/.NET implementation chooses how to realize language features, such as object layout and garbage collection. |
| Compile time | The compiler binds `pageSize` to `int` and infers that `var skip` is also `int`. |
| Link time | In the lecture's general compiled-language model, separately compiled code and library references are connected. .NET may resolve assemblies at build, load, or run time instead. |
| Load time | The runtime loads the required program code and assemblies into memory. |
| Run time | Each call gives `pageSize` a value; `new Person` creates an object; Blazor supplies the injected service. |

These are different kinds of binding. The local `pageSize` is **stack-dynamic** in the lecture's storage classification: a method call creates a fresh local lifetime, even if the .NET runtime keeps the value in a register. The object created by `new Person` is **explicit heap-dynamic**: the code explicitly requests it with `new`, and garbage collection later manages its memory. A declaration such as `var skip = (page - 1) * pageSize;` still has **static typing**: the compiler infers `int` at compile time, and `skip` cannot later become a `string`. These classifications do not mean that the reference field `person` itself is a local stack variable.

| Name | Scope and lifetime | Binding time |
| --- | --- | --- |
| `loading` | This field is available to the page's markup and methods. It keeps its value while the page component exists, including across renders. | C# fixes its `bool` type at compile time. It starts as `false` when the component is created and changes to `true` when `CreatePerson` runs. |
| `person` | This field belongs to the same component. Both the form and `CreatePerson` use it while that component exists. | C# fixes its `Person` type at compile time. The component creates and assigns a `Person` object at runtime. |
| `PersonService` | This member is available throughout the component. It refers to a service supplied by Blazor. | Its `IPersonService` type is known at compile time. At runtime, Blazor uses the [service registration](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Program.cs#L10) to provide a `PersonService` object. |

The component holds a reference to `PersonService`, but the service's own lifetime depends on how it is registered. In this Blazor WebAssembly application, a `Scoped` service is shared for the lifetime of the client application ([Microsoft Learn: Blazor dependency injection](https://learn.microsoft.com/en-us/aspnet/core/blazor/fundamentals/dependency-injection?view=aspnetcore-8.0)).

The local `pageSize` in `GetPeople()` gives a clear example of why scope and lifetime differ. Its name is visible only inside `GetPeople()`. When that method calls `GetPaged(page, pageSize)`, the local remains alive during the call, but `GetPaged()` cannot refer to the name `pageSize` from its caller; it receives the value through its own parameter. This follows C#'s static scope rules.

### C# alternatives and when to use them

| Alternative | Short example | Appropriate use |
| --- | --- | --- |
| Local variable | `int pageSize = 5;` in [`PersonRepository.GetPeople`](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Server/Models/PersonRepository.cs#L53-L55). | Use a local variable for a value needed only inside one method call. A new `pageSize` is created each time the method runs. |
| Instance field | `bool loading = false;` in `Add.razor`. | Use an instance field when a component's markup and methods need to share a value across renders. Each component instance has its own value. |
| Static field (**extra example**) | `private static int createdCount;` | Use a static field only when all instances of the class should share one value in the same application runtime. It would not suit a form's individual loading state. |

Lecture 6 also distinguishes two kinds of named constants in C#. A `const` value must be known at compile time, so **extra example** `const int PageSize = 5;` would work for a fixed page size. A `readonly` field can receive its value at runtime, typically in a constructor, and then cannot be reassigned. Use `readonly` when a value should stay fixed after setup but is not known during compilation. These examples explain C# alternatives; the sample actually uses the local variable `int pageSize = 5;`. A `static` field, static scope, and static binding describe different concepts and should not be confused.

### Evaluation using the four criteria

| Criterion | Evaluation |
| --- | --- |
| Readability | Names such as `loading` and `person` make their purposes clear. The local `pageSize` is declared close to the code that uses it. |
| Writability | Fields and local variables are easy to declare. With `@inject`, the page can request a service without creating it manually. |
| Reliability | C# catches unknown names and type mismatches during compilation. Its static scope makes it possible to see from the source code which declaration a name refers to. Separate instance fields also prevent one form's state from unintentionally changing another's. |
| Cost | Local variables use storage during a method call, while each component instance stores its own fields. Early type checking adds work during compilation but avoids some runtime errors. Dependency injection adds some setup, but the registered service can be reused. |

### Pitfall: a local variable hides a field

The following **extra example** shows a mistake that could be made when changing the sample code:

```csharp
async Task CreatePerson()
{
    bool loading = true; // Hides the component field.
    await PersonService.AddPerson(person);
}
```

This code compiles, but the new local variable hides the component's `loading` field. The form still reads the field, which remains `false`, so its loading indicator does not show the correct state. The sample avoids this problem by assigning `loading = true;` to the existing field ([`Add.razor`, line 30](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Pages/Person/Add.razor#L30)).

**Coverage-map entry:** `Blazorcrud.Client/Pages/Person/Add.razor` contains the `loading` and `person` fields, the injected `PersonService`, and the `CreatePerson()` method (lines 4, 15–17, 28–33). The local-variable example is in `Blazorcrud.Server/Models/PersonRepository.cs`, `GetPeople()` (line 55).

## 2. Expressions and Assignment (Lecture 7)

An **expression** combines values and operations to produce a result. An **assignment** stores that result in a variable or property. Lecture 7 asks us to consider operator precedence, evaluation order, type conversion, and the effect an expression may have on program state (FIST, n.d.-a).

### Evidence from the sample application

The application's pagination method calculates how many pages are needed and how many records to skip ([`Blazorcrud.Shared/Data/PagedResultExtension.cs`, `GetPaged()`, lines 7–16](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Shared/Data/PagedResultExtension.cs#L7-L16)):

```csharp
result.RowCount = query.Count();
var pageCount = (double)result.RowCount / pageSize;
result.PageCount = (int)Math.Ceiling(pageCount);

var skip = (page - 1) * pageSize;
result.Results = query.Skip(skip).Take(pageSize).ToList();
```

The parentheses in `(page - 1)` make the subtraction happen before multiplication. For page 3 with five records per page, `skip` is `(3 - 1) * 5`, or 10. The result is assigned to `skip`, whose `int` type is inferred from the expression at compile time. **Associativity** settles equal-precedence operations: subtraction groups from left to right, so `10 - 3 - 2` means `(10 - 3) - 2`, which is 5. Parentheses can change that grouping (FIST, n.d.-a; Mogensen, 2026).

Both `RowCount` and `pageSize` are integers. The explicit `(double)` cast converts `RowCount` before division, so 11 records divided by five gives `2.2` rather than `2`. A cast is a unary operation and has higher precedence than `/`, so `(double)result.RowCount / pageSize` converts **before** division. `Math.Ceiling` rounds the result up to `3.0`, and the final `(int)` cast converts it to the integer stored in `PageCount`. Converting only after integer division would be too late.

The repository also uses a Boolean expression to search two names ([`PersonRepository.cs`, `GetPeople()`, lines 57–64](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Server/Models/PersonRepository.cs#L57-L64)):

```csharp
p.FirstName.Contains(name, StringComparison.CurrentCultureIgnoreCase) ||
p.LastName.Contains(name, StringComparison.CurrentCultureIgnoreCase)
```

The `||` operator means that either name may match. In an ordinary C# Boolean expression, the second check runs only if the first is false. This is called **short-circuit evaluation**. Here the expression is part of an Entity Framework query, so the provider determines how the filter is executed. **Evaluation order** is a separate rule from precedence and associativity: in ordinary C# code, `Left() + Right()` calls `Left()` before `Right()` (**extra example**). This matters when calls have side effects. The query example should not be used to predict the order in which a database evaluates its filter (FIST, n.d.-a).

### C# alternatives and when to use them

| Alternative | Short example | Appropriate use |
| --- | --- | --- |
| Ordinary assignment | `result.RowCount = query.Count();` | Use `=` when setting or replacing a value. The sample uses this form to store the number of records. |
| Compound assignment (**extra example**) | `page += 1;` | Use `+=` when updating an existing value. It is a shorter way to write `page = page + 1`. |
| Explicit conversion | `(double)result.RowCount / pageSize` | Use a cast when the calculation must use a different numeric type. The sample uses it to preserve the fractional part of the division. |
| Implicit widening / coercion (**extra example**) | `double rows = result.RowCount;` | The compiler implicitly converts the `int` to `double`; this is **coercion** and a widening conversion. Dividing `rows / pageSize` also avoids integer division. |
| Explicit narrowing (**extra example**) | `int whole = (int)2.5; // 2` | A cast permits conversion from `double` to `int`, but discards the fractional part. `int x = 2.5;` does not compile because C# will not make this narrowing conversion implicitly. |
| Short-circuit OR | `firstMatch \|\| lastMatch` | Use `\|\|` when the second Boolean expression need not run after the first is true. This is the form used by the sample's search query. |
| Non-short-circuit OR (**extra example**) | `firstMatch \| lastMatch` | For Boolean values, `\|` evaluates both sides. Use it only when both expressions must be evaluated; separate statements are usually clearer if they have side effects. |

### Evaluation using the four criteria

| Criterion | Evaluation |
| --- | --- |
| Readability | Parentheses make the page-offset calculation clear. The two casts also show where numeric conversion takes place, although they require the reader to understand the types involved. |
| Writability | C# offers concise expressions, inferred local types, and shorthand assignment. These features reduce repeated code, but a very long expression can become hard to follow. |
| Reliability | The `(double)` cast prevents an incorrect page count caused by integer division. Type checking catches many invalid assignments, and `\|\|` can avoid an unnecessary second evaluation. The method still relies on `pageSize` being greater than zero. |
| Cost | The casts and arithmetic have little cost compared with counting and retrieving database results. Short-circuit evaluation can save a second check when the expression runs as ordinary C# code. Clear expressions also reduce the time needed to find calculation errors. |

### Pitfall: integer division loses the fraction

The following **extra example** moves the cast until after integer division:

```csharp
result.PageCount = (int)Math.Ceiling((double)(result.RowCount / pageSize));
```

If there are 11 records and `pageSize` is 5, the parentheses force integer division first: `11 / 5` gives `2`. Casting that result to `double` gives `2.0`, and `Math.Ceiling(2.0)` still gives `2.0`. The final `PageCount` is therefore 2, so the last page would be missing. The sample instead uses `(double)result.RowCount / pageSize`, producing `2.2` before rounding up to 3. Removing the cast entirely and calling `Math.Ceiling(result.RowCount / pageSize)` is a different mistake: it **does not compile** (CS0121), because an `int` argument matches both the `double` and `decimal` overloads of `Math.Ceiling`.

**Coverage-map entry:** The pagination expression, assignments, precedence, and explicit casts are in `Blazorcrud.Shared/Data/PagedResultExtension.cs`, `GetPaged()` (lines 10–16). The short-circuit `||` expression is in `Blazorcrud.Server/Models/PersonRepository.cs`, `GetPeople()` (lines 57–64).

## 3. Control Structures (Lecture 8)

A **control structure** decides which statements run or how often they run. Lecture 8 groups them into **selection**, which chooses a path, and **iteration**, which repeats a task. The project guideline also requires an error-handling block, so this section includes `try/catch` from the sample application (Faculty of Information Science and Technology [FIST], n.d.-c).

### Evidence from the sample application

**Selection.** After a person is created, the page checks whether there is a previous page to return to ([`Blazorcrud.Client/Pages/Person/Add.razor`, `CreatePerson()`, lines 35–40](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Pages/Person/Add.razor#L35-L40)):

```csharp
if (PageHistoryState.CanGoBack())
{
    navManager.NavigateTo(PageHistoryState.GetGoBackPage());
}
else
{
    navManager.NavigateTo("/person/1");
}
```

The condition must produce a `bool` in C#. If it is true, the app returns to the previous page; otherwise, it opens the people list. The braces show clearly which statement belongs to each branch.

**Iteration.** When a person is updated, the repository visits each existing address and removes an address that is no longer present in the submitted data ([`Blazorcrud.Server/Models/PersonRepository.cs`, `UpdatePerson()`, lines 84–89](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Server/Models/PersonRepository.cs#L84-L89)):

```csharp
foreach (var existingAddress in result.Addresses.ToList())
{
    if (!person.Addresses.Any(o => o.AddressId == existingAddress.AddressId))
        _appDbContext.Addresses.Remove(existingAddress);
}
```

`foreach` runs once for each address in the list. The `if` inside the loop decides whether that address should be removed. The code uses `ToList()` to iterate over a snapshot of the addresses.

**Error handling.** The Create Person page places the save operation inside `try` and shows an error if it fails ([`Add.razor`, `CreatePerson()`, lines 31–47](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Pages/Person/Add.razor#L31-L47)):

```csharp
try
{
    await PersonService.AddPerson(person);
    AlertService.Success("Person added successfully", keepAfterRouteChange: true);
}
catch (Exception ex)
{
    AlertService.Error(ex.Message);
    loading = false;
    StateHasChanged();
}
```

This excerpt leaves out the navigation statements inside `try`. If saving throws an exception, execution moves to `catch`, where the page displays the error and clears the loading state. The server has another example: [`ErrorHandlerMiddleware.Invoke()`](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Server/Helpers/ErrorHandlerMiddleware.cs#L14-L42) uses `try/catch` and a `switch` to choose an HTTP response for different error types. Its cases end with `break`. C# does not allow implicit fall-through from a nonempty case into the next case; an explicit jump such as `goto case` is needed to run another case. Empty case labels may still share one body (FIST, n.d.-c; Mogensen, 2026).

### C# alternatives and when to use them

| Alternative | Short example | Appropriate use |
| --- | --- | --- |
| `if/else` | `if (canGoBack) GoBack(); else ShowList();` (**extra example**) | Use it when a Boolean condition chooses between two paths. The sample uses this form for navigation. |
| `switch` | `switch (error) { case KeyNotFoundException: ... }` (**shortened sample pattern**) | Use it when one value or pattern has several distinct cases. The error middleware uses `switch` for error types. |
| `foreach` | `foreach (var address in addresses) { Process(address); }` (**extra example**) | Use it when every item in a collection should be visited. The sample uses `foreach` for addresses. |
| `for` | `for (int i = 0; i < count; i++) { Process(i); }` (**extra example**) | Use it when the position or a fixed number of iterations matters. |
| `while` | `while (hasMore) { ReadNext(); }` (**extra example**) | Use it when repetition depends on a condition and the number of iterations is not known in advance. The condition is checked before the body. |
| `do…while` (**extra example**) | `int attempts = 0; do { attempts++; } while (attempts < 3);` | Use a posttest loop when the body must run at least once; the condition is checked after each iteration. |

C# also provides `break` to leave a loop and `continue` to skip to the next iteration. These are useful when a decision occurs inside the loop, but a simple `foreach` is easier to read when every item needs the same processing.

### Evaluation using the four criteria

| Criterion | Evaluation |
| --- | --- |
| Readability | The braces make the two navigation paths clear. `foreach` directly expresses that the repository visits each address. The nested `if` shows why an address is removed. |
| Writability | `if/else`, `foreach`, and `try/catch` let the programmer express common tasks with little code. `switch` keeps several error cases together instead of repeating many separate tests. |
| Reliability | C# requires a Boolean condition in `if` and checks loop syntax at compile time. `try/catch` gives the user feedback when saving fails. Clear braces reduce mistakes in nested selections. |
| Cost | A `foreach` loop checks each address, so work grows with the list size. `ToList()` makes a copy before the loop and uses extra memory. This is acceptable for a small address list, but larger collections need more care. |

### Pitfall: changing a collection during `foreach`

The following **extra example** shows what can go wrong if an item is removed from the same list being enumerated:

```csharp
foreach (var address in person.Addresses)
{
    person.Addresses.Remove(address);
}
```

With a `List<Address>`, this usually throws `InvalidOperationException` when the loop tries to move to the next item. The collection has changed while its enumerator is active. The repository avoids this problem when checking existing addresses by looping over `result.Addresses.ToList()`, a separate snapshot. The example does not claim that every address should be deleted; it only demonstrates the loop error.

**Coverage-map entry:** Selection appears in `Blazorcrud.Client/Pages/Person/Add.razor`, `CreatePerson()` (lines 35–40), and in the `switch` inside `Blazorcrud.Server/Helpers/ErrorHandlerMiddleware.cs`, `Invoke()` (lines 23–38). Iteration appears in `Blazorcrud.Server/Models/PersonRepository.cs`, `UpdatePerson()` (lines 84–89). Error handling appears in `Blazorcrud.Client/Pages/Person/Add.razor`, `CreatePerson()` (lines 31–47), and `ErrorHandlerMiddleware.Invoke()` (lines 14–42). The `do…while` example is additional C# code, not from the sample.

## 4. Subprograms (Lecture 9)

A **subprogram** is a named unit of code that can be called to perform a task. In C#, a method with a return value is a function in the terminology of Lecture 9; a method without a result is used like a procedure. A method's **formal parameters** are the names in its definition. The **actual arguments** are the values supplied when it is called (Faculty of Information Science and Technology [FIST], n.d.-d).

### Evidence from the sample application

The repository's `AddPerson` method receives a `Person`, saves it, and returns the saved entity ([`Blazorcrud.Server/Models/PersonRepository.cs`, lines 16–21](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Server/Models/PersonRepository.cs#L16-L21)):

```csharp
public async Task<Person> AddPerson(Person person)
{
    var result = await _appDbContext.People.AddAsync(person);
    await _appDbContext.SaveChangesAsync();
    return result.Entity;
}
```

The **header**, `public async Task<Person> AddPerson(Person person)`, gives the method name, formal parameter, and return type. Its **parameter profile** is one `Person` parameter; its **protocol** adds the return type `Task<Person>` to that profile. The `Task` represents an asynchronous operation; when awaited, it produces a `Person` (FIST, n.d.-d; Mogensen, 2026). The controller calls this method with its own `person` argument ([`PersonController.cs`, `AddPerson()`, lines 43–47](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Server/Controllers/PersonController.cs#L43-L47)):

```csharp
return Ok(await _personRepository.AddPerson(person));
```

At the call, the argument is matched to the formal parameter by position. C# passes it **by value** by default. Because `Person` is a class, the copied value is a reference to the same object. The method can work with that object, but assigning a different object to its local parameter would not replace the caller's variable. The method returns its result explicitly with `return`.

The sample also has a [generic method, `GetPaged<T>()`](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Shared/Data/PagedResultExtension.cs#L5-L18). Its type parameter `T` lets one pagination method work with different entity classes, while `page` and `pageSize` are ordinary integer parameters. This illustrates C#'s support for reusable subprograms.

### C# alternatives and when to use them

The sample uses ordinary value parameters. The other parameter modes below are **extra examples** that show alternatives offered by C#. In Lecture 9's terms, by-value input is **in** mode, `ref` supports **inout** mode, and `out` supports **out** mode. C# `in` is an input passed **by read-only reference**; it is not the same implementation as an ordinary copied by-value argument (FIST, n.d.-d; Mogensen, 2026).

| Parameter form | Short example | Appropriate use |
| --- | --- | --- |
| By value (sample) | `AddPerson(Person person)` | Use the default for most calls. The method receives a copy of the argument's value; for a class, that value is an object reference. |
| `ref` (**extra example**, inout mode) | `void SetPage(ref int page) { page = 2; }` | Use when the method must read and replace the caller's initialized variable. Both the declaration and call must say `ref`. |
| `out` (**extra example**, out mode) | `bool TryPage(string text, out int page) => int.TryParse(text, out page);` | Use when a method must assign an output value before returning. The caller need not initialize that variable first. |
| `in` (**extra example**, read-only in mode) | `void ShowPage(in int page) { Console.WriteLine(page); }` | Use for a value passed by read-only reference that the method must not reassign. It is most useful for large value types; a small `int` normally needs no such optimization. |

The sample also shows **named (keyword) arguments and defaults**. [`AlertService.Success(string message, bool keepAfterRouteChange = false, bool autoClose = true)`](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Shared/AlertService.cs#L19-L28) defines two optional parameters. The Create Person page calls `AlertService.Success("Person added successfully", keepAfterRouteChange: true)`, naming the second argument and omitting `autoClose`, which then uses its default `true` ([`Add.razor`, line 34](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Pages/Person/Add.razor#L34)).

**Overloading** gives methods the same name but different parameter profiles. The following is an **extra example**, not a method in the application:

```csharp
static int NextPage(int page) => page + 1;
static int NextPage(int page, int step) => page + step;
// NextPage(2) calls the first overload; NextPage(2, 3) calls the second.
```

C# chooses an overload from the supplied arguments. A return type alone cannot distinguish two overloads with the same parameter profile. The sample also makes an **indirect delegate call**: [`Pager.razor` declares `Action<int> PageChanged` and calls `PageChanged?.Invoke(page)`](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Shared/Pager.razor#L32-L49). The `?.` means it calls the delegate only when one is assigned. This lets a parent page supply the action to run when a pager button is clicked (FIST, n.d.-d; Mogensen, 2026).

Methods also return different kinds of results according to their purpose. The sample's repository method returns `Task<Person>`, while [`PersonService.AddPerson()`](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Services/PersonService.cs#L32-L35) returns `Task` because it performs a request without returning a `Person` to its caller. Use a result when the caller needs data; otherwise, a no-result method keeps the interface simpler.

### Evaluation using the four criteria

| Criterion | Evaluation |
| --- | --- |
| Readability | The name `AddPerson` states the method's purpose, and `Task<Person>` shows that the caller will receive a `Person` asynchronously. Separate controller and repository methods make their roles clear. |
| Writability | The method can be called from different places without repeating database code. `async` and `await` make the asynchronous steps easier to write and follow. Generic methods such as `GetPaged<T>()` reduce repeated pagination code. |
| Reliability | C# checks parameter and return types at compile time. The default value-passing rule prevents a method from replacing the caller's variable by accident. `ref` and `out` make an intended change to the caller's variable explicit. |
| Cost | Passing a class argument copies its reference rather than the whole object, which is inexpensive. Saving to the database and awaiting it cost more than the method call. Generics can reduce duplicated code, although complex method signatures take more time to understand. |

### Pitfall: changing a parameter does not replace the caller's object

The following **extra example** uses the sample's `Person` class but is not part of the application:

```csharp
static void ReplacePerson(Person person)
{
    person = new Person();
}

Person current = new Person();
ReplacePerson(current);
// current still refers to the original Person object.
```

The call copies the reference held in `current` into the parameter `person`. The assignment inside `ReplacePerson` changes only that local copy, so `current` still points to the original object. If replacement is intended, return the new `Person` and assign it in the caller, or use `ref Person` explicitly. This differs from changing a property such as `person.FirstName`, which can affect the shared object.

**Coverage-map entry:** `Blazorcrud.Server/Models/PersonRepository.cs`, `AddPerson(Person person)` (lines 16–21), has a parameter and returns `Task<Person>`. `Blazorcrud.Server/Controllers/PersonController.cs`, `AddPerson(Person person)` (lines 43–47), supplies the argument and awaits the result. `Blazorcrud.Shared/Data/PagedResultExtension.cs`, `GetPaged<T>()` (lines 5–18), is a generic method. `Blazorcrud.Client/Shared/AlertService.cs`, `Success()` (lines 19–28), defines optional parameters, and `Blazorcrud.Client/Pages/Person/Add.razor` (line 34) supplies a named argument. `Blazorcrud.Client/Shared/Pager.razor` (lines 32–49) declares and invokes a delegate. The overload example is additional C# code.

## Source-code coverage map

The table below identifies where the selected sample application demonstrates each item required by the project guideline.

| Element | Required evidence in the sample | File and location |
| --- | --- | --- |
| Names and Bindings | Component fields with scope and lifetime; a runtime-injected service; a method-local variable. | [`Add.razor`, fields and `CreatePerson()` (lines 4, 15–33)](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Pages/Person/Add.razor#L4-L33); [`PersonRepository.GetPeople()` (lines 53–55)](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Server/Models/PersonRepository.cs#L53-L55). |
| Expressions and Assignment | Pagination expression with precedence, explicit type conversion, and assignments. | [`PagedResultExtension.GetPaged()` (lines 10–16)](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Shared/Data/PagedResultExtension.cs#L10-L16). |
| Control Structures | An `if/else` selection, a `foreach` loop, and a `try/catch` error-handling block. | [`Add.razor`, `CreatePerson()` (lines 31–47)](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Pages/Person/Add.razor#L31-L47); [`PersonRepository.UpdatePerson()` (lines 84–89)](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Server/Models/PersonRepository.cs#L84-L89). |
| Subprograms | A method with a parameter and return value, plus a call showing how the argument is passed; named and default arguments; an indirect delegate call. | [`PersonRepository.AddPerson(Person person)` (lines 16–21)](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Server/Models/PersonRepository.cs#L16-L21); [`PersonController.AddPerson(Person person)` (lines 43–47)](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Server/Controllers/PersonController.cs#L43-L47); [`AlertService.Success()`](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Shared/AlertService.cs#L19-L28); [`Pager.razor`](https://github.com/thbst16/dotnet-blazor-crud/blob/master/Blazorcrud.Client/Shared/Pager.razor#L32-L49). |
