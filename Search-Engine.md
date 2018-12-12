1. Improve search engine to stop null results coming back(Check that hashtags and categories are being searched properly)
2. Investigate why the search engine fails from time to time.(it now restarts after a failure)
3. Implement caching / redundancy / load balancing to stop the search engine going down. (see RPC proxy API as it can currently recover from failures)
4. Implement Moderation tool to only return approved stores in the search results and censor banned stores.(Also allow for updates to the search engine database, and ensure the tool is behind a vpn potentially split into read and write versions)
5. Implement Web interface to allow people to ban or approve stores. 
6. Implement Moderation tool automation and ML(Bayesian Filter).
7. Implement Improved Search Engine Caching to remove listings if they have not been crawled in over a week.

