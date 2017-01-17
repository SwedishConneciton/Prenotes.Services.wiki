Validation is a set of rules that objects must fulfill before being handed off to the underlying service.  Validation rules are added as decorators (see [Design Patterns](https://github.com/SwedishConneciton/Prenotes.Services/wiki/A.-Home) in Prenotes).

#Boilerplate#
The decorator for validation was the first decorator written.  We are going through the boilerplate for decorators in general here.  This section looks at validation for caretakers but the ideas can be copied to any actions.

The `CaretakerDecorator` lives in the **Actions** directory alongside the caretaker interface (`ICaretakerService`).  It is an abstract class that has virtual implementations of the `ICaretakerService` contract.  A [virtual](https://msdn.microsoft.com/en-us/library/9fkccyh4.aspx) marked method in C# means that the concrete class for `CaretakerDecorator` should override the method's implementation.  All of the concrete decorators (e.g. `CaretakerValidator`) can override the methods marked as virtual but this is not mandatory.  The `CaretakerValidator` in the **Validation** map is just one type of caretaker decorator.  There can be an unlimited number of caretaker decorators.

What is the point of the abstract `CaretakerDecorator`?  The important thing is the constructor (note: yes abstract classes can have constructors) which requires a `ICaretakerService` as a parameter.  The abstract decorator has to keep around either the underlying service or another decorator that implements the service's contract.  This allows us to stack an infinite number of decorators on a service.

If we look at the `CaretakerValidator` it extends the `CaretakerDecorator` and has just one constructor which calls the parent's constructor (using the [base](https://msdn.microsoft.com/en-us/library/hfw7t1ce.aspx) keyword):

     public CaretakerValidator(ICaretakerService srv): base(srv) {
     }

Effectively, any instance of the `CaretakerValidator` when created like:

     ICaretakerService toy = new CaretakerValidator(new CaretakerService(...))

will have the service (or whatever implements the `ICaretakerService`) stuffed in it's internal state (i.e. the `this.srv` property).  The variable **toy** is a decorator but is used as a `ICaretakerService`.  In other words, **toy** acts just like any instance of `CaretakerService`.

The `CaretakerValidator` doesn't have to override the methods of the `CaretakerDecorator` but it will for most of them.  The _virtual_ methods of the base (parent) class just call the corresponding method of the `this.srv` internal state:

     public virtual Caretaker Confirm(Caretaker obj, string code) {
          return srv.Confirm(obj, code);
     }

However, we want to perform validation of the parameters to the **Confirm** method.  The `CaretakerValidator` overrides the method:

     public override Caretaker Confirm(Caretaker obj, string code) {
          // Do validation here!

          return base.Confirm(obj, code);    
     }

#Fluent validation#
Rather than build our own validation toolkit we borrow a library from the net.  [Fluent Validation](https://github.com/JeremySkinner/FluentValidation/wiki) is linked in as a dependency into our **csproj** file.  With Fluent we can chain together rules for validation:

     public override Caretaker Confirm(Caretaker obj, string code) {
          CaretakerRules
              .Validate(obj)
              .MaybeExplode();
          CodeRules
              .Validate(code)
              .MaybeExplode();

          return base.Confirm(obj, code);    
      }

The `CaretakerRules` and `CodeRules` are our classes that extend Fluent's `AbstractValidator<T>`.  Inside the constructor for these classes we define rules:

     public CaretakerRules() {
          RuleFor(x => x.email)
              .NotEmpty()
              .EmailAddress();

          // More rules ..
     }

The **RuleFor** method (inherited from `AbstractValidator`) wants what is usually called a selector function.  Even though C# is an object oriented language it has nice support for treating [functions](https://msdn.microsoft.com/en-us/library/bb549151(v=vs.110).aspx) like objects.  The `x => x.email` is just shorthand for:

     (Caretaker c) => { return c.email; }

The `CaretakerRules` extends the `AbstractValidator` by specificering what concrete type validation acts on:

     public class CaretakerRules : AbstractValidator<Caretaker> {...}

Notice the **Caretaker** type between the **<** and **>** brackets?  `AbstractValidator` is defined to deal with any type (thanks to [generics](https://msdn.microsoft.com/en-us/library/sz6zd40f.aspx)) but excepts that a concrete extension (i.e. `CaretakerRules`) must use a specific type (i.e. `Caretaker`).  Why?  The reason is that then the **RuleFor** knows that the selection function passed operates on `Caretaker`.

The **RuleFor** method picks a property from the type of objects we want to validate.  It passes that property on to other helper methods like **NotEmpty** which makes sure that the value of the property is not null or blank.  Should the value of property not fulfill the expectations of these helper methods then deviations are logged in the `ValidationResults` generated from calling the `Validate` method on an object:

     public override Caretaker Confirm(Caretaker obj, string code) {
          CaretakerRules
              .Validate(obj)  // HERE!  A ValidationResults is returned
              .MaybeExplode();

          // More Rules

          return base.Confirm(obj, code);    
      }

The code snippet above is from the `CaretakerValidator`.  Instances of the `CaretakerValidator` have in their internal state a **CaretakerRules** property that was made automatically in the property definition.  We pass the incoming `Caretaker`object (i.e. **obj**) to the **Validate** method in the `CaretakerRules` class.  The result is a `ValidationResult` from Fluent.  It tells us if validation was successful and if not what when wrong.  But where does **MaybeExplode** come from?  It is tacked on after **Validate**.  This kind of chaining in C# is normal.  When you read the code snippet the `CaretakerRules.Validate(obj)` stands for a `ValidationResult` object since that is the result:

     CaretakerRules.Validate(obj) === ValidationResult

We have defined an [extension](https://msdn.microsoft.com/en-us//library/bb383977.aspx) method on `ValidationResult` called **MaybeExplode** in the `Utils.cs` static class.  The **MaybeExplode** doesn't do anything if the object in question is valid.  But if validation hasn't succeeded then we cast our own `ValidationException` with the first problem identified:

     public static void MaybeExplode (this ValidationResult results) {
         if (!results.IsValid) {
             throw new ValidationException(results.Errors.First().ErrorMessage);
         }
     }

The sole purpose of the extension method **MaybeExplode** is to make the validation code more readable.  Plus exploding (i.e. throwing a custom exception) is code that will be common for any validation failure from Fluent.  The **MaybeExplode** is located in the `Utils` class since it is a common resource.  Extension methods are always declared static.  They are associated with the parameter prefixed with **this** keyword.  By convention that parameter is the first parameter.