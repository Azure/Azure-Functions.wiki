# Known Issues

* Your plan must be set to at least 2 instances.  If you set it to 1 instance, it may scale out to 2 instances automatically.
* Your plan may scale beyond the specified maximum burst limit. This is more likely to happen if maximum burst is set > 20.
* Your app will not buffer an always warm instance beyond your minimum plan size.