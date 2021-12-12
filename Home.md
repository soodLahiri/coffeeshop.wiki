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