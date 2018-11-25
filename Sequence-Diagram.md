![](https://github.com/sowjiashok/ServicePlanPriceChange/blob/master/images/sequence_diagram.png)

The Sequence diagram, explains the UpdatePricingBasedOnCountryService API flow.

* Once the Country Service Pricing table is updated with the new Price change. The Customer Membership table, can be used to notify the Customer's belonging to the requested Country and Service of the new Price change.

* Future improvements: Indexes can be added for faster reads on, customer_id and service_id columns on Customer Membership table, to do faster reads of Customers based on Country.