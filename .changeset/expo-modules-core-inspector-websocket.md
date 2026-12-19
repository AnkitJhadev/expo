---
"expo-modules-core": patch
---

[iOS] Fix native `URLSession` WebSockets failing with `NSURLErrorDomain -1005` after the HTTP 101 upgrade while the network inspector is enabled. The inspector now leaves WebSocket upgrades to the original session and still captures other HTTP requests.
