Class Diagram:

This represents the class diagram, representing the Objects of the Netflix Subscription System.

![](https://github.com/sowjiashok/ServicePlanPriceChange/blob/master/Screen%20Shot%202018-11-25%20at%2012.23.30%20AM.png)

1. The Customer object, contains data about the Customer and the Country code shows which country the customer belongs to.
2. The Service Plan, contains details on Service ID and Service Plan.
3. Each Customer contains one membership, which is represented by the Customer Membership Details object.
4. The Currency object contains attributes such as currency code and currency name. This has one to many Country Code Pricing's. Similarly Country class has one to many Currency Code's and it's respective conversion rate.
