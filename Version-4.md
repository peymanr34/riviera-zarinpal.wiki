## Configuration
To use the `ZarinPalService` (v4) you need to register it via the `IServiceCollection`.

```csharp
// using Riviera.ZarinPal;

builder.Services.Configure<ZarinPalOptions>(options => builder.Configuration.GetSection("ZarinPal").Bind(options));
builder.Services.AddHttpClient<Riviera.ZarinPal.V4.ZarinPalService>();
```

Then add the following options to your `appsettings.Development.json` file.

```json
"ZarinPal": {
  "MerchantId": "your-merchant-id",
  "IsDevelopment": true
}
```

## Controller Configuration
After registering the service, you need to add it to your controller.

```csharp
public class HomeController : Controller
{
    private readonly Riviera.ZarinPal.V4.ZarinPalService _zarinpal;

    public HomeController(Riviera.ZarinPal.V4.ZarinPalService zarinpal)
    {
        _zarinpal = zarinpal;
    }
}
```

## Requesting a payment
You can request a payment via the `RequestPaymentAsync` method.

- **Amount** is the transaction amount.
- **Description** is a short description about the transaction.
- **CallbackUri** is the url to redirect to after the transaction. 

```csharp
// using Riviera.ZarinPal.V4.Models;

[Route("send")]
public async Task<IActionResult> Send()
{
    var payment = new NewPayment
    {
        Amount = 1000,
        Description = "This is a test payment",
        CallbackUri = new Uri("https://localhost:5001/get"),
        Currency = "IRR",
    };

    var result = await _zarinpal.RequestPaymentAsync(payment);

    if (result?.Data?.PaymentUri != null && result.Data.Code == 100)
    {
        return Redirect(result.Data.PaymentUri.AbsoluteUri);
    }

    return Content($"Failed, Error {result.Error.Code}: {result.Error.Message}");
}
```

## Verifying a payment
You can verify the transaction via the `VerifyPaymentAsync` method.

> This action was our **CallbackUri** in the `RequestPaymentAsync` method.

After the transaction was completed, the payment provider will redirect to this action. 

```csharp
// using Riviera.ZarinPal.V4.Models;

[Route("get")]
public async Task<IActionResult> Get()
{
    // Get Status and Authority and show error if not available.
    if (!Request.Query.TryGetValue("Status", out var status) ||
        !Request.Query.TryGetValue("Authority", out var authority))
    {
        return Content("Bad request.");
    }

    // Check if query string status is valid.
    if (_zarinpal.IsStatusValid(status) == false)
    {
        return Content("Failed.");
    }

    long amount = 1000;
    var result = await _zarinpal.VerifyPaymentAsync(amount, authority);

    // Check if transaction was successful.
    if (result?.Data != null && (result.Data.Code == 100 || result.Data.Code == 101))
    {
        return Content($"Success, RefId: {result.Data.RefId}");
    }

    // Show unsuccessful transaction with code.
    return Content($"Failed, Error {result.Data.Code}: {result.Error.Message}");
}
```

## Pending Payments
You can get the transactions that has not been verified via the `GetPendingPaymentsAsync` method.

```csharp
var result = await _zarinpal.GetPendingPaymentsAsync();
```

## Refund
You can refund a transaction via the `RefundAsync` method.

- **Authority** is the transaction unique id.
- **AccessToken** is a personal access token that can be generated in your user account page.

```csharp
var result = await _zarinpal.RefundAsync("authority", "accessToken");
```

## Sandbox Issues
Since the release of the v4 (in 2020), the service returns a html response if you try to use the "Sandbox" feature.

Because of this bug, we have a check for html responses and you may see the following exception:

```log
An unhandled exception occurred while processing the request.
Exception: Server returned an invalid value (html).
```

To avoid this exception, you may need to remove the `"IsDevelopment": true` option (or set it to `false`) and test with the production endpoint.

> You can also call the customer support and ask them to fix this issue!