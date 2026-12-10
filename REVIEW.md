# Review of Sam's pull request: discount codes at checkout

Format: `File:line` **Issue** | **Why it matters** | **Minimum fix**

## Blockers

- DiscountsController.cs:29-30 **Issue:** SQL injection. The query joins `request.Code` straight into the SQL text. | **Why:** a code like `' OR '1'='1` matches any discount, and crafted input can read or change other data. | **Fix:** use a Dapper parameter: `"SELECT Code, Percent, ExpiresAt FROM Discounts WHERE Code = @Code", new { request.Code }`.
- DiscountsController.cs:7,37 **Issue:** the total comes from the browser (`request.Total`) and is saved as the cart total on line 40. | **Why:** anyone can post `total: 0.01` and pay that. The client can never be trusted with prices. | **Fix:** remove `Total` from `ApplyDiscountRequest` and load the cart total on the server, for example `var total = await _carts.GetTotalAsync(request.CartId);`.
- DiscountsController.cs:38 **Issue:** `discount.Percent / 100` is integer division. | **Why:** it is 0 for every percent below 100, so the feature never applies a discount. | **Fix:** `total * discount.Percent / 100m`, rounded with `Math.Round(newTotal, 2, MidpointRounding.AwayFromZero)`.
- DiscountsController.cs:40 **Issue:** nothing checks that the cart belongs to the caller (no `[Authorize]`, no owner check). | **Why:** anyone who knows or guesses a `CartId` can change another customer's cart. | **Fix:** add `[Authorize]` and check that the cart's owner is `User`. Return `NotFound()` if it is not.
- DiscountsController.cs:34,42 **Issue:** the API returns HTML (`<b>...</b>`), and line 34 echoes the raw user input into it. | **Why:** the client renders this as HTML, so a code containing `<img src=x onerror=...>` runs script on the checkout page (XSS). | **Fix:** return plain data, for example `BadRequest(new { error = "invalid_code" })` and `Ok(new { code = discount.Code, total = newTotal })`, and let the UI build the text.
- ApplyDiscount.jsx:34 **Issue:** `dangerouslySetInnerHTML` renders a server message that contains user input. | **Why:** this is the client half of the XSS above: injected script can read the session or change the checkout. | **Fix:** `<p>{message}</p>`, and do any bold styling in JSX.
- ApplyDiscount.jsx:22-24 **Issue:** nothing checks `res.ok` and nothing catches errors. | **Why:** on a 400, `data.total` is `undefined` and `onTotalChange(undefined)` breaks the shown total. A network failure or a body that is not JSON becomes an unhandled promise rejection with no feedback for the user. | **Fix:** wrap the call in `try/catch`. If `!res.ok`, show an error message and return. Call `onTotalChange(data.total)` only on success.
- ApplyDiscount.jsx:10-14 **Issue:** `useEffect` has no dependency list. | **Why:** it runs after every render, `setSuggested` triggers a new render, and so the component fetches without end. | **Fix:** add `[cartId]` as the dependency list. Also add `if (!res.ok)` handling and a `.catch`, and use an `AbortController` cleanup so late responses are ignored.

## Suggestions

- DiscountsController.cs:38-40 **Issue:** the discount can be applied again and again. | **Why:** each call lowers the stored total further, so one code repeated, or several codes stacked, reach almost zero. | **Fix:** store the applied code on the cart and always compute the total from the original subtotal, with at most one discount.
- DiscountsController.cs:27-29 **Issue:** the input is not validated. | **Why:** a null or empty `Code` or `CartId` reaches the database or fails as a 500 instead of a clear 400. | **Fix:** add `[Required]` to the record fields (`[ApiController]` then returns 400 automatically) and normalise the code with `request.Code.Trim()`.
- DiscountsController.cs:30 **Issue:** `QuerySingleOrDefaultAsync` throws when more than one row matches. | **Why:** a duplicate code in the table turns every request for that code into a 500. | **Fix:** add a unique constraint on `Discounts.Code`.
- DiscountsController.cs:26 **Issue:** the endpoint has no rate limit. | **Why:** someone can brute-force valid codes. | **Fix:** add `[EnableRateLimiting("discounts")]` with a fixed-window policy per user or IP.
- DiscountsController.cs:9,32 **Issue:** `Percent` is never checked to be between 1 and 100, and `ExpiresAt` is not confirmed to be UTC. | **Why:** bad data could give a negative total, and the expiry check could be off by the server's time zone. | **Fix:** reject codes where `Percent is < 1 or > 100`, and store and compare `ExpiresAt` in UTC (or use `DateTimeOffset`).
- DiscountsController.cs:40 **Issue:** a failure in `SetTotalAsync` or in the database is neither caught nor logged. | **Why:** the client gets a generic 500 and the team has nothing to debug from. | **Fix:** inject `ILogger<DiscountsController>` and log the cart id and code. Rely on the global exception handler to return a 500 that does not leak details.
- ApplyDiscount.jsx:11 **Issue:** `cartId` goes into the URL without encoding. | **Why:** characters such as `&` or `#` would break the query string or change it. | **Fix:** `` `...?cartId=${encodeURIComponent(cartId)}` ``.
- ApplyDiscount.jsx:16-30 **Issue:** there is no loading state, and an empty code can be sent. | **Why:** double clicks send duplicate requests, and an empty code makes a pointless request. | **Fix:** add a `loading` state and `disabled={loading || !code.trim()}` on the Apply button.

## Nits

- DiscountsController.cs:27 **Issue:** there is no `CancellationToken`. | **Why:** when the client gives up, the database query keeps running. | **Fix:** add a `CancellationToken ct` parameter and pass it through with `new CommandDefinition(sql, args, cancellationToken: ct)`.
- ApplyDiscount.jsx:29 **Issue:** the input has no label. | **Why:** screen readers cannot name the field. | **Fix:** add `aria-label="Discount code"` or a `<label>`.
- ApplyDiscount.jsx:30,32 **Issue:** the buttons have no `type`. | **Why:** inside a checkout `<form>` they would submit it. | **Fix:** add `type="button"`.
