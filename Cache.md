Model caching is handled by [CacheTrait](https://github.com/priondevelopment/api/blob/master/src/Traits/CacheTrait.php). If caching is turned on in the config, models can be cached. When creating or updating tokens/credentials/permissions, the cache is automatically updated.

We can also run a job to clear the cache for expired credentials and tokens.