# Implementation Guide for OTP-Based Second Factor Validation in .NET WebAPI

This document outlines the implementation of a second-factor authentication functionality in a .NET WebAPI endpoint using One-Time Passwords (OTP). This approach utilizes the `SecondFactorValidatorOperations` class, extending from `SecondFactorValidateProfile`, to process requests and validate OTPs.

## 1. Creating the `SecondFactorValidatorOperations` Class
### Class Definition and Method Setup
Define the `SecondFactorValidatorOperations` class, extending `SecondFactorValidateProfile`. Inside this class, add a method `ProcessMultilanguageOperationWithOTPAssignMessage` to handle OTP-based requests. This method will:

* Deserialize the request payload.
* Invoke an internal processing method, passing in necessary parameters such as the request object, authorization ID, and a dictionary of values for message composition.
```csharp
using Newtonsoft.Json;
using System.Collections.Generic;

public class SecondFactorValidatorOperations : SecondFactorValidateProfile
{
    public SecondFactorValidatorOperations()
    {
        // Associate the controller method with its respective processing method.
        base.AddOperation(
            nameof(APITestesMarketplaceController.MultilanguageOperationWithOTPAssignMessage), 
            ProcessMultilanguageOperationWithOTPAssignMessage
        );
    }

    public SecondFactorDTO ProcessMultilanguageOperationWithOTPAssignMessage(string requestPayload)
    {
        // Deserialize the incoming request payload.
        var executeRequest = JsonConvert.DeserializeObject<MultilanguageOperationWithOTPRequest>(requestPayload);

        // Define the authorization operation ID for OTP processing.
        string authorizationRequestOperationId = OTP_AUTH_OPERATIONS.COMPOSITE_MESSAGE;

        // Compose the values dictionary to include necessary values for the message.
        Dictionary<string, string> valuesDictionary = new Dictionary<string, string>()
        {
            { "VALUE_ONE", executeRequest.ValueOne },
            { "VALUE_TWO", executeRequest.ValueTwo }
        };

        // Process the request with OTP, including the option to sign the message for later validation.
        return InternalProcess(
            executeRequest, 
            authorizationRequestOperationId, 
            valuesDictionary, 
            shouldSignMessage: true
        );
    }
}
```
### Method Explanation
* **Deserialize Request**: Converts the incoming request payload JSON into a `MultilanguageOperationWithOTPRequest` object.
* **Authorization ID**: Sets `authorizationRequestOperationId` to identify the operation type.
* **Values Dictionary**: Creates a dictionary with values to populate the OTP message.
* **Internal Processing**: Calls `InternalProcess`, passing the deserialized request, operation ID, dictionary values, and a flag `shouldSignMessage` to sign the OTP message for future validation.

## 2. Configuring the Controller Method
Add a controller method for handling the OTP request. Annotate this method with `[ServiceFilter<SecondFactorVerificationFilter>]` to ensure the second-factor validation filter is applied.

```csharp
using Microsoft.AspNetCore.Mvc;

public class APITestesMarketplaceController : ControllerBase
{
    [ServiceFilter(typeof(SecondFactorVerificationFilter))]
    public IActionResult MultilanguageOperationWithOTPAssignMessage([FromBody] string requestPayload)
    {
        // Controller logic here, possibly calling SecondFactorValidatorOperations if necessary.
        // ...
        return Ok(); // Return appropriate response.
    }
}
```
### Explanation
* Service Filter: Decorate the method with `[ServiceFilter(typeof(SecondFactorVerificationFilter))]` to trigger OTP verification.
* Action Logic: The controller method processes requests that involve OTP verification, leveraging the `SecondFactorValidatorOperations` methods if needed.
## 3. Registering `SecondFactorValidatorOperations` in Program.cs
In `Program.cs`, register `SecondFactorValidatorOperations` with dependency injection using `AddSecondFactorValidation`.

```csharp
public class Program
{
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // Register SecondFactorValidatorOperations for OTP processing.
        builder.Services.AddSecondFactorValidation<SecondFactorValidatorOperations>();

        var app = builder.Build();
        app.Run();
    }
}
```
## 4. Message Setup in `AuthorizationRequestOperation`
Define the message associated with `AuthorizationRequestOperation` for OTP-based operations. Ensure the operation ID corresponds to `authorizationRequestOperationId` (OTP_AUTH_OPERATIONS.COMPOSITE_MESSAGE). Add translations in `i18nSoftPaymentsMessage`, using the `authorizationRequestOperationId` as the key in `MessageKey`.

Example Entry in `i18nSoftPaymentsMessage`
`MessageKey`: OTP_AUTH_OPERATIONS.COMPOSITE_MESSAGE
## Summary
* `SecondFactorValidatorOperations` handles OTP requests, extending `SecondFactorValidateProfile`.
* **Deserialization & Internal Process**: `ProcessMultilanguageOperationWithOTPAssignMessage` deserializes the request, processes it with internal logic, and optionally signs the OTP message.
* **Controller Configuration**: Controller methods for OTP use `ServiceFilter<SecondFactorVerificationFilter>`.
* **Program Setup**: Register `SecondFactorValidatorOperations` in Program.cs.
* Messages: Configure translations in `i18nSoftPaymentsMessage` for the relevant authorization ID.
By following this guide, your WebAPI endpoint will securely process OTP requests with customizable messaging and multi-language support.

