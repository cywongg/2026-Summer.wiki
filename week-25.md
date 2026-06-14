~~~
Daily Temperatures
Medium
Topics
Company Tags

Hints
You are given an array of integers temperatures where temperatures[i] represents the daily temperatures on the ith day.

Return an array result where result[i] is the number of days after the ith day before a warmer temperature appears on a future day. If there is no day in the future where a warmer temperature will appear for the ith day, set result[i] to 0 instead.

Example 1:

Input: temperatures = [30,38,30,36,35,40,28]

Output: [1,4,1,2,1,0,0]
Example 2:

Input: temperatures = [22,21,20]

Output: [0,0,0]
Constraints:

1 <= temperatures.length <= 1000.
1 <= temperatures[i] <= 100

class Solution:
    def dailyTemperatures(self, temperatures: List[int]) -> List[int]:
        stack = []
        res = [0] * len(temperatures)

        for i in range(len(temperatures)):
            while stack:
                if stack[-1] < temperatures[i]:
                    res[i] = stack[-1] - temperatures[i]
            
            # put temperature in if it's empty
            # otherwise, peek the latest temperatures on stack
                # if < than current index one in temperature
                # populate the result of curr index to be 
                    # curr val - latest temperature on stack


Question 1: Food Delivery App Revisited Again
Add a caching layer to the food delivery app discussed in the previous two weeks. For each of the following types of data (listed below), discuss the following:
Can this data be cached? Should it be cached?
If yes:
What caching strategy should be used? (Cache aside, read through, write though, write back)
What TTL, if applicable?
Redis, CDN, or both? Consider sub-categories of data.
What invalidation strategy? TTL or event based?
If no, why not?

Data types:
Restaurant listings
Menu items
User profile
Driver locations





















Question 2: Diagnose the Problems
For each of the following scenarios, identify the issue and propose at least one solution.

Scenario 1: Users are seeing out of date restaurant menus
Currently, menu items are stored in a cache with a TTL of one hour. Restaurant owners are complaining that even after updating their menu, users don’t see the update quickly.


Scenario 2: Cache hit rate has dropped by half
Your Redis instance has the following stats:
Redis instance: 4GB RAM
Currently storing:
- Restaurant listings: ~2GB
- Menu items: ~1.5GB
- User profiles: ~1GB
- Session tokens: ~500MB
Total: ~5GB

Engineers have noticed the cache hit rate has dropped significantly.


Scenario 3: CDN has problems
Engineers have a CDN running with edge servers located in New York (origin server), London, Tokyo, and Sydney. However, they’re noticing two problems:
The cache hit rate is extremely low and the origin server load is high despite using a CDN; the average load times for international users are also quite slow
Users can see each others’ data

CDN configuration:
TTL: 30 seconds for everything
Assets cached in CDN:
Restaurant images
User profile API responses
Restaurant search results API responses
JavaScript bundle
CSS
