Now that the project has basically come to an end, I can say that I had underestimated the complexity of this project. I have uploaded the code that I have written because I want to work out what the most complex parts of this project was. 
The highlights of the Javascript Coffee Shop
## Multiple login types
* We have the browser who does not need to login
* We have admin accounts who manage products
* We have customer accounts who receive coupons

## Coupon feature
Our admin can create coupons that will take a certain percentage off from their final cart. Unfortunately I was not able to work on the cart functionality. The idea behind the coupon is that the admin can view a list of customers and coupons in 2 separate drop downs and choose which coupon should be applied to which customer. 
Once a coupon is assigned to a customer we first check if the customer already has this coupon in their account. If so, the assignment will not go through. 
![View of customers and coupon](https://github.com/soodLahiri/coffeeshop/blob/main/AddCoupon.png?raw=true)

### Implementing coupon database
Adding coupons to a customer was done by using a third database called COUPON_CUSTOMER. I had to do a lot of trial and error to get it to work and this is the final SQL query that was working for me. This select statement populates the table of my list of customers with an active coupon on their account. 

I want to spend more time working on these databases to understand how to make things more efficient. I tried to use JOIN but was unable to get all the results to show. I am still confused between an inner join, outer join, etc.
```
        $q = "SELECT CONCAT(CUSTOMER.first_name, ' ', CUSTOMER.last_name) AS full_name, COUPON.code AS coup_code, COUPON.discount AS coup_discount, COUPON_CUSTOMER.status AS coup_status 
        FROM COUPON, COUPON_CUSTOMER, CUSTOMER
        WHERE COUPON.id = COUPON_CUSTOMER.coupon_id
        AND CUSTOMER.customer_id = COUPON_CUSTOMER.customer_id
        ORDER BY full_name ASC;";
```