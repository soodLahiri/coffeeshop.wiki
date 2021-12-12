Now that the project has basically come to an end, I can say that I had underestimated the complexity of this project. I have uploaded the code that I have written because I want to work out what the most complex parts of this project was. 
The highlights of the Javascript Coffee Shop
## Multiple login types
1. The non-logged in user
2. Admin accounts who have full backend access
3. Customer accounts who have access to coupons
### Customer account
The point of having coupons can only be understood if a customer logged in. I created a user login for customer. When a new customer is registered we send them an email. I was trying to figure out how to trigger a program to automatically check on new customers and assign a coupon to them. I will not be able to complete that functionality on time. 
To make sure we could manage 2 separate sessions for admin and customer I setup a separate $_SESSION for customer with customer_id field and login_type. Once the session is set I use the header() function to redirect to the customer page automatically. 
```
        if (password_verify($pword, $cust_pass)) {
            // allow them in
            echo "You guessed it! Password matched.";
            session_start();
            $_SESSION['customer_id'] = $cust_id;
            $_SESSION['login_type'] = "Customer";
            echo "<p>set the sessions variables.</p>";
            header("Location:customerpage.php");
```
The header functionality is actually a little tricky because it has some rules that it needs to used before any html is written to a page. I'm not sure about the details but it is on my list of things to learn more about. 
![customer page after login](https://github.com/soodLahiri/coffeeshop/blob/main/customerPage.png)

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

## Final thoughts
This has been a great experience for many reasons. Working in a group has been good because I was able to focus on the PHP and Database part of the functionality. It was a challenge to keep everyone organized and the project moving forward consistently. 

I have a lot to learn and I wish there was a PHP part 2 class where we could improve with more complex projects. While working on this project we ran into an early hurdle of how can we implement an add to cart functionality. 

This was my first programming class and it's given me enough of the tools to start exploring resources. I'm going to keep focused on PHP for now but I'm interested in learning more about Javascript. That will make my applications much more useful. 