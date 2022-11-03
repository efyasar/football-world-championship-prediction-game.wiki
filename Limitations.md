### Limitations

- Maximum end-users (game users) limit 60,000 per teams' environment. It is possible to create multiple admin team and deploy the app solution to multiple teams environment.
- Top 1000 users are listed in Leaderboard screen.
- By default, the security group size limit is 10,000 members.
- [Power Apps Microsoft Translator Connector](https://learn.microsoft.com/en-us/connectors/translatorv2/) is used for multilingual support.  Please review the [link](https://www.microsoft.com/en-us/translator/languages/) for supported languages. This feature available for All [Power Apps regions](https://learn.microsoft.com/en-us/powerapps/administrator/regions-overview#what-regions-are-available) except the following:
> - US Government (GCC High)
> - China Cloud operated by 21Vianet
> - US Department of Defense (DoD)
- To create a connection, select the "Microsoft Translator V2" source and specify your subscription key for Microsoft Translator Text API into the Subscription Key field, or leave it blank to use an internal shared key. If no subscription key is provided, the shared API key will be used, which comes with built-in throttling limits based on the number of characters that are being translated, specifically 55,000 characters per day and 100 requests per minute. You can add multiple supported languages to the app but one supported language per minute is allowed to add.