## MZN::Mobile

For Mozambican mobile payments please use:

{% capture data-raw %}
```javascript
"details": {
  "first_name": "First",
  "last_name": "Last",
  "phone_number": "+258841234567", // 84 prefix infers M-Pesa
  "transfer_reason": "personal_account"
}
```
{% endcapture %}

{% include language-tabbar.html prefix="mzn-mobile-details" raw=data-raw %}

Provide a valid nine-digit Mozambican local `phone_number`, with or without the `+258` or `258` country code. For the prefixes below, you can omit `mobile_provider`, pass `null`, or leave it blank. AZA infers the wallet from the first two digits of the local number.

| Local prefix | Wallet | `mobile_provider` |
| --- | --- | --- |
| `84`, `85` | M-Pesa | `mpesa` |
| `86`, `87` | e-Mola | `emola` |
| `82`, `83` | M-Kesh | `mkesh` |

If supplied, a supported `mobile_provider` takes precedence over the original number prefix to support ported numbers. When omitted, AZA infers the provider from recognized prefixes. Other prefixes require an explicit supported provider; no default is assigned. The phone number must still be valid for Mozambique.

The supported `mobile_provider` values are:

{% capture data-raw %}
```
mpesa
emola
mkesh
```
{% endcapture %}

{% include language-tabbar.html prefix="mzn-mobile-providers" raw=data-raw %}

{% include corridors/transfer_reasons.md %}
