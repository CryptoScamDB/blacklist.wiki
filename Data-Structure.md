# urls.yaml

## Structure
| Property | Required | Type | Description | Example Value |
| ------------- | :-----------: | :-----------: | :-----------: | :-----------: |
| `url`  | :heavy_check_mark:  | string | Full URL of entry | http://fake-mycrypto.com
| `scheme`  | :x:  | string | Regex of url range that should be blocked | *
| `coin`  | :x:  | string | Coin related to entry | ETH
| `category`  | :x:  | string | Category of entry | Phishing
| `subcategory`  | :x:  | string | Subcategory of entry | MyCrypto
| `severity`  | :x:  | number | Severity of scam, 0-1| 1
| `description`  | :x:  | string | Description of scam | Fake MyCrypto phishing for keys
| `addresses`  | :x:  | array | Addresses related to entry | `['0xD0cC2B24980CBCCA47EF755Da88B220a82291407']`
| `reporter`  | :heavy_check_mark:  | string | Instance that reported the entry | MyCrypto

## Example
```
-
    url: 'http://fake-mycrypto.com'
    scheme: *
    coin: ETH
    category: Phishing
    subcategory: MyCrypto
    severity: 1
    description: Fake MyCrypto phishing for keys
    addresses:
        - '0xD0cC2B24980CBCCA47EF755Da88B220a82291407'
    reporter: MyCrypto
```