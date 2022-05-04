## Configuration
To use the `ZarinPalService` (v4) you need to register it in the `IServiceCollection`.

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
// using Riviera.ZarinPal;

public class HomeController : Controller
{
    private readonly Riviera.ZarinPal.V4.ZarinPalService _zarinpal;

    public HomeController(Riviera.ZarinPal.V4.ZarinPalService zarinpal)
    {
        _zarinPal = zarinPal;
    }
}
```

## Requesting a payment
You can request a payment via `RequestPaymentAsync` method.

- **Amount** is the transaction amount.
- **Description** is a short description about the transaction.
- **Callback Url** is the url to redirect to after the transaction. 

```csharp
[Route("send")]
public async Task<IActionResult> Send()
{
    var newPayment = new NewPayment
    {
        Amount = 1000,
        Description = "This is a test payment",
        CallbackUri = new Uri("https://localhost:5001/get"),
        Currency = "IRR",
    };

    var result = await _zarinpal.RequestPaymentAsync(newPayment);

    if (result?.Data?.PaymentUri != null && result.Data.Code == 100)
    {
        return Redirect(result.Data.PaymentUri.AbsoluteUri);
    }

    return Content($"Failed, Error {result.Error.Code}: {result.Error.Message}");
}
```

## Verifying a payment
You can verify the transaction via `VerifyPaymentAsync` method.

> This action was our **Callback Url** in the `RequestPaymentAsync` method.

After the transaction was completed, the payment provider will redirect to this action. 

```csharp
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