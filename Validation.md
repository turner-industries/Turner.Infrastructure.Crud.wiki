As of version 1.0.19 of the [Turner.Infrastructure.Mediator](https://www.nuget.org/packages/Turner.Infrastructure.Mediator/) library, a [FluentValidation](https://www.nuget.org/packages/FluentValidation/) `IValidator<TRequest>` is required for all requests.  The Crud library removes this requirement by tagging all `ICrudRequest`s with the Mediator's `[DoNotValidate]` attribute.  In exchange, the library exposes its own validation system, which supports both ["opt-in" and "opt-out"](#validateallrequestsbool) approaches.  Additionally, the Crud library does not have a direct dependency on FluentValidation, but can support it by making use of the [Turner.Infrastructure.Crud.FluentValidation](https://www.nuget.org/packages/Turner.Infrastructure.Crud.FluentValidation/) package.

## Crud Validators
Like many of Crud's user-defined components, **validators** can be written by implementing a simple interface, namely `IRequestValidator<TRequest>`:
```
public interface IRequestValidator<TRequest>
{
    Task<List<ValidationError>> ValidateAsync(TRequest request, CancellationToken token = default(CancellationToken));
}

public class ValidationError
{
    public string PropertyName { get; set; }
    public string ErrorMessage { get; set; }
}
```

When a request is about to be handled that requires validation, the library will locate the class that implements `IRequestValidator` (parameterized on the request) and instantiate it.  The `ValidateAsync` method will be called, and if any `ValidationError`s are returned, the request handler will immediately return the list as Mediator response errors.

## ValidateAllRequests(bool)
As mentioned in this page's introductory text, the Crud library allows for both "opt-in" and "opt-out" validation strategies.  This strategy can be selected with the `ValidateAllRequests` [initialization option](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/initialization#crudinitializer).  A value of `true` will adopt an "opt-out" strategy: _all_ requests will require validation except for those that are tagged with the `[DoNotValidate]` attribute.  Conversely, a value of `false` will adopt an "opt-in" strategy: _no_ request will require validation except for those that are tagged with the `[Validate]` attribute.

## Validation Attributes
Requests may be tagged with the `[Validate]` or `[DoNotValidate]` attributes to enforce or suppress validation on the request.  The `[DoNotValidate]` attribute does exactly what the Mediator's `[DoNotValidate]` attribute does; that is, it suppresses validation for the attributed request.  If the library has been initialized with `ValidateAllRequests(false)`, then this attribute will have no effect whatsoever.  As one could guess, the `[Validate]` attribute has the opposite effect on requests; it will instead _require_ that the request run through a validator.  By default, the type of validator that will be instantiated will be an `IRequestValidator` that is parameterized on the request type.  However, this type may be changed by passing the desired type as an argument to the `[Validate]` attribute:

```
[Validate(typeof(MyValidatorForMyRequest))]
public class MyRequest : ... { ... }
```

## Generic Request Validation
The Crud library comes with [many generic/pre-made requests](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki/requests).  As previously stated, it is up to the user to decide whether or not validation should be required for a request or not, which puts the generic requests in a peculiar situation of requiring validation when [`ValidateAllRequests`](#validateallrequestsbool) is `true` and not requiring validation when it is `false`.  To facillitate this, the following set of 'rules' exist for all of Crud's generic requests:
* If `ValidateAllRequests` is `true` then validation **will be performed** on all generic requests
  * It is up to the user to ensure an `IRequestValidator` can be resolved for the request
  * If [FluentValidation has been enabled](#fluentvalidation), an `IValidator` needs to be created for the request instead
* If `ValidateAllRequests` is `false` then validation will _only be performed_:
  * If an `IRequestValidator` can be resolved for the request
  * If [FluentValidation has been enabled](#fluentvalidation) and an `IValidator` can be resolved for the request

## FluentValidation
Although FluentValidation has been removed as a dependency in Crud, it is still supported through the Turner.Infrastructure.Crud.FluentValidation [add-on package](https://github.com/turner-industries/Turner.Infrastructure.Crud/wiki#supplemental-packages).

When this package is used, it will register a special `IRequestValidator` that will be used by _all Crud requests_ by default.  When invoked, this validator will simply "forward" all validation attempts to the FluentValidation library by resolving and invoking an `IValidator` instance for the request.  However, it is important to take note of the following:
* If `ValidateAllRequests` is `true` then the user will still need to ensure that an `IValidator` (or an `IRequestValidator`) can be resolved for every request
* If an `IRequestValidator` is created for a request by the user, it will be used **instead** of the FluentValidation validator
* The `[Validate]` [attribute](#validation-attributes) _cannot_ be used to modify the FluentValidation `IValidator` type that will be used for a request