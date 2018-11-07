# urls.yaml

| Property | Required | Type | Description | Example Value |
| ------------- | :-----------: | :-----------: | :-----------: | :-----------: |
| `url`  | :heavy_check_mark:  | string | Full URL of entry | http://fake-mycrypto.com/giveaway.php
| `scheme`  | :x:  | string | Regex of url range that should be blocked | *
| `coin`  | :x:  | string | Coin related to entry | ETH
| `category`  | :x:  | string | Category of entry | Phishing
| `subcategory`  | :x:  | string | Subcategory of entry | MyCrypto
| `severity`  | :x:  | number | Severity of scam, 0-1| 1
| `description`  | :x:  | string | Description of scam | Fake MyCrypto phishing for keys
| `reporter`  | :heavy_check_mark:  | string | Instance that reported the entry | MyCrypto